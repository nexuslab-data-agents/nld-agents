# Structure Deployment

Structure deployment synchronizes YAML structure definitions with a target
database (PostgreSQL, BigQuery, Snowflake, DuckDB, SQLite). The diff is always
recomputed against the live target: the desired state from the assets (D) is
compared with the actual database schema (A) under the control of the recorded
state (R) held in the metadata backend.

## CLI

```
nld structure deploy [--name <structure>] [--namespace <ns>]
                     [--preview] [--output <path>]
                     [--adopt | --allow-drift | --rebuild]
```

| Option | Effect |
|--------|--------|
| `--name` | Deploy one structure (TABLE only; its own namespace is resolved from the registry) |
| `--namespace` | Deploy one deployment unit — opt-in with `deploy: {unit: true}` — the namespace and its descendants on the same deploy target, widened to its deploy group (see `flow-deployment.md` §4b); with `--name`, it only locates the structure; without it, the whole project |
| `--preview` | Compute and print diff + DDL; execute nothing, record nothing. Exit `2` when changes are pending, `0` when in sync |
| `--output` | With `--preview`, write the change entries as a JSON array to this path (written even when empty) |
| `--adopt` | On drift: record the live schema as a flagged `state_refresh` baseline, then deploy against it. Also permits dependent-view drops |
| `--allow-drift` | On drift: deploy against the live schema without recording a new baseline |
| `--rebuild` | Recreate the in-scope structures from the assets, ignoring recorded and live state (destructive) |

Without `--name`, the scope is every TABLE structure of the deployment unit
(or of the project) that is not an external source and not managed by flow
execution. With a `metadata_backend_connector`, an applied run holds the
deploy lock of its targets and records its scope, exactly as
`nld flow deploy` does (`flow-deployment.md` §4b). Live tables with no
matching asset are never diffed, dropped, or recorded — they are invisible to
structure deploy. Views are deployed by `nld flow deploy` VIEW flows, never by
structure deploy.

**Key files:**

| File | Purpose |
|------|---------|
| `nld/structure/deploy/structure_deploy_executor.py` | Run orchestration: scope resolution, per-structure loop, run record, summary error |
| `nld/structure/deploy/structure_deploy_manager.py` | Per-(connection, schema) deployment logic: drift gate, change-set computation, execution, adoption |
| `nld/structure/deploy/deploy_target_factory.py` | One manager + prefetched snapshot per (connection, schema) target; metadata backend pinning |
| `nld/structure/deploy/deploy_snapshot.py` | Schema-wide prefetch of live structures, state rows, and the view dependency graph; after the prefetch a name it did not return is answered as absent without a query (only a name dropped with `forget_*` is read live again) |
| `nld/structure/deploy/structure_diff_computer.py` | Desired-vs-actual diff (fields, characterisations, order) |
| `nld/structure/deploy/structure_diff_ddl_statement_builder.py` | DDL generation (connector subclasses under `nld/connector/*/service/`) |
| `nld/structure/deploy/structure_drift.py` | A−R drift classification against the intended D−R change |
| `nld/structure/deploy/rename_resolver.py` | Declared rename resolution (in-place ALTER, no-op detection) |
| `nld/structure/deploy/rebuild_strategy_builder.py` | Backup-and-swap REBUILD statement sequence |
| `nld/structure/deploy/structure_metadata_backend_manager.py` | Metadata tables: state, history, deploy-run records |
| `nld/structure/deploy/metadata_recorder.py` | History/state writes, backend identity (`uid`) resolution across renames |
| `nld/structure/deploy/structure_schema_history.py` | Schema snapshot + hash models |
| `nld/deploy/change_file_loader.py` | `.deployments/` change-file loading, ordering, immutability, directive scoping |
| `nld/deploy/change_log_manager.py` | Change-file applied-log (`_nld_deployment_change`, `_nld_deployment_change_directive`) |
| `nld/deploy/namespace_deploy_scope.py` | Deployment units, deploy groups, deploy targets and lock keys of a `--namespace` deploy |
| `nld/deploy/deployment_lock_manager.py` / `deployment_scope_manager.py` | Deploy lock (`_nld_deployment_lock`) and scope record (`_nld_deployment_scope`) |
| `nld/deploy/ensured_backend_tables.py` | `EnsuredBackendTables`: the backend tables and metadata schemas one deploy run already checked |
| `nld/connector/base/deploy_capabilities.py` | `ConnectorDeployCapabilities` base, ANSI type aliases, `normalize_comparable_data_type` / `normalize_comparable_type_size` |

## Diff computation

The expanded desired structure (templates merged via `get_all_fields()`) is
compared against the live schema:

- **FieldDiff** — `ADD` / `DROP` / `MODIFY` per column, detecting data_type,
  length, precision, nullability, and default changes. Types are normalized
  through ANSI aliases plus the connector's `comparable_data_type_aliases`,
  and sizes through the connector's `default_data_type_sizes`, so a bare
  declaration and its engine default compare equal; primary-key columns
  compare as non-nullable; defaults are compared only when the asset declares
  one (a live serial/sequence default never churns). Every type or size diff
  carries the live type and the full live size.
- **CharacterisationDiff** — `ADD` / `DROP` / `MODIFY` for `PRIMARY_KEY`,
  `UNIQUE`, `INDEX`, intersected with the connector's
  `comparable_characterisations`.
- **Order mismatch** — computed only when field order is enforced: the
  structure's `enforce_field_order` (optional boolean) overrides the
  connector's `enforce_field_order_default`. Mismatch when common fields
  disagree on relative order, or a new field is declared before an existing
  one on an engine without positioned ADD COLUMN. Appended fields and drops
  never force a rebuild alone.

Metadata-only changes (descriptions, tags, properties, business_metadata,
non-structural characterisations) generate no DDL; they record a deployment
with `ddl_applied=false` and summary "definition updated (no schema changes)".

## Deploy strategies

| Action | Chosen when | DDL |
|--------|-------------|-----|
| `CREATE` | Table absent | CREATE TABLE + defaults + indexes/unique constraints (PK inline) |
| `ALTER` | Table exists, field/characterisation diffs | Per-diff ALTER statements; declared renames lead the sequence |
| `REBUILD` | Order mismatch; a default change on an engine without `alter_column_set_default`; a type, length, precision or nullability change on an engine without `alter_column_type` (SQLite) | Backup-and-swap (below) |
| `NONE` | Hashes unchanged | — |

The backup-and-swap REBUILD: build `<name>__nld_new` from the desired
definition, `INSERT … SELECT` the intersection of columns in desired order
with casts to the declared types, rename the old table to
`<name>__nld_backup_<ts>` (suffix minted once per run), rename the new copy
into place, and re-add the comparable characterisations. On an engine without
`alter_add_primary_key` (SQLite) the primary key is declared inline in the
rebuilt table instead. The old table is archived, never dropped.

On an engine declaring `rebuild_in_transaction` (PostgreSQL) the whole
REBUILD — its statements and the structure's post-deployment hooks — runs
in one transaction. Grants and policies stay on the archived table and only
the post hooks put them on the rebuilt one, so readers go from the old table
to the complete new one, and a failure at any point (a constraint, a hook)
rolls back to the original table with its access rules. The pre-deployment
hooks run before the transaction. Inside it, the row security of the
archived table (row level security enabled or forced, and each policy, read
by the structure reader's `get_row_security`) is compared with the rebuilt
one's: a REBUILD that would lose any of it is refused and rolled back —
declare it in the structure's `post_deployment_sql_hook`, or remove it from
the live table.
Other engines run per statement: a crash between the swap statements can
leave the archived copy as the only table.

A REBUILD is also refused, before anything changes and in `--preview` too,
when objects the deploy cannot recreate are bound to the table or to a view
it drops. PostgreSQL binds a dependent to the object, not to its name, so
after the swap a view of another schema, a materialized view, a policy, a
foreign key, a SQL function, a child table or a publication would keep using
the archived copy with no error. The structure reader's
`get_bound_dependents` lists them (engines that resolve dependents by name
return none), leaving out what belongs to the table and the dependent views
the deploy drops and recreates; the error names them — drop them before the
deploy and create them again after it.

`--rebuild` is the separate destructive path: `DROP TABLE IF EXISTS` (no
CASCADE — a dependent view fails the drop loudly) + CREATE from the asset.

Structure removal is never destructive: a table whose asset disappeared is
left in place; only the metadata row can be soft-deleted (`fl_deleted`).

Pre/post hooks: `pre_deployment_sql_hook` / `post_deployment_sql_hook` on the
structure (the structure's list overrides a template's) run before/after the
DDL, Jinja-rendered with `schema`, `structure_name`, `object_path`, plus
project variables (built-ins cannot be shadowed).

## Drift gate

Drift is the A−R remainder: differences between the actual schema and the
recorded state that the intended change (D−R) does not explain — plus the
old/new names of pending declared renames, which are expected. Unexpected
drift refuses the deploy with a per-column report
(`recorded=… actual=…`), or `table_missing` when the recorded table was
dropped outside nld. Reconciliation is one of `--adopt` (rebaseline),
`--allow-drift` (proceed), `--rebuild` (recreate).

The gate is skipped when: no metadata backend is configured, the structure has
no recorded row (first deploy), a declared rename is pending for it, or
`--allow-drift`/`--adopt` is passed. Characterisation-only differences never
refuse a deploy. Preview applies the same refusals as apply.

## Dependent views

Views are needed for recreation when a change drops or modifies a column, or
rebuilds the table. Dependent views are discovered recursively from a
schema-wide dependency graph (deepest-first drop order). `nld structure
deploy` refuses when views must drop and directs to `nld flow deploy`, which
recreates them by re-executing their VIEW flows; `--adopt` instead drops them
and leaves recreation to the next flow deploy.

## Metadata backend

Tables are auto-created (`track_timestamps=true`); the metadata schema itself
must pre-exist. A deploy run asks the catalog once per backend table and
metadata schema: `EnsuredBackendTables` (`nld/deploy/ensured_backend_tables.py`)
remembers, for that run only, what it already ensured, keyed by connection,
schema and table — the structure executor owns one, and the flow deploy
planner hands its own to the executor through the change set. A table
missing at its first check is created then; an existing one is never
altered. Every metadata read and write raises when the engine rejects it, on
every SQL engine, so a failed read never passes for "nothing recorded yet"
and a failed write never for a stored row. Where the tables live depends on
the configuration and the path:

- Without a `metadata_backend_connector`, each (connection, schema) target
  keeps `_nld_structure_state` / `_nld_structure_history` in its own deploy
  schema on its own connector; there is no run record and change files are
  refused.
- With a `metadata_backend_connector`, the tables are created on that
  connection. The `nld flow deploy` path pins every target's state/history to
  the connection's active schema; the `nld structure deploy` path keeps each
  target's state/history under the target's deploy schema name and writes the
  run record (`_nld_structure_deployment`), the change-file applied-log
  (`_nld_deployment_change`, `_nld_deployment_change_directive`), the scope
  record (`_nld_deployment_scope`) and the deploy lock
  (`_nld_deployment_lock`) to the active schema.

- **`_nld_structure_state`** — one row per structure (PK
  `namespace, structure_name`): `object_path`, `structure_type`,
  `deployment_id`, `uid`, `deployed_at`, `structure_schema_snapshot`,
  `structure_snapshot`, `structure_schema_hash`, `structure_hash`,
  `record_source` (`deployment` | `state_refresh`), `fl_deleted`,
  `ts_deleted_at`. Upserted after every recorded deployment and on adopt.
- **`_nld_structure_history`** — append-only, one row per deployment event
  (PK `deployment_id`): the state columns plus `diff_summary`, `ddl_applied`,
  `ddl_statements`, `previous_deployment_id` (chain). The history alone
  reconstructs what DDL ran and when.
- **`_nld_structure_deployment`** — one row per apply run (PK
  `deployment_id`): `started_at`, `completed_at`, `status`
  (`running` → `success`/`partial`/`failed`), and per-run counters
  (`structures_total`, `structures_in_success`, `structures_in_error`,
  `structures_skipped`). Written only on the `metadata_backend_connector`'s
  active schema.

Hashes: `structure_schema_hash` covers the physical snapshot only (fields with
name/data_type/length/precision/nullable/default_value, structure
characterisations, structure_type, namespace); `structure_hash` covers the
full definition including descriptions and tags. The `uid` is the stable
backend identity of an asset: minted on first record and carried through every
later record, including across declared renames. It exists only in the
backend — asset YAML never carries it.

Metadata is written after successful execution: a failed structure gets no new
state/history row and a rerun recomputes the same change.

## Deployment change files

Declared, reviewable schema directives live in `.deployments/<change_id>.yaml`
at the project entities root. `change_id` matches
`^\d{4}-\d{2}-\d{2}_\d{4}(_[a-z0-9][a-z0-9-]*)?$` and must equal the file
basename; files apply in chronological (change_id) order, exactly once.

Directives are grouped by the asset they target — `changes.structures` keyed
by structure full name, `changes.flows` keyed by flow name. A rename is keyed
by the **pre-rename** name. Each list entry declares one `directive`:

| Group | `directive` | Keys | Effect |
|-------|-------------|------|--------|
| `structures` | `rename_field` | `from`, `to` | In-place column rename |
| `structures` | `rename_structure` | `to` | Table rename (from = group key) |
| `structures` | `backfill_default` | `field`, `value` | One-shot NULL fill |
| `flows` | `rename_flow` | `to` | Flow rename; the target table follows the flow name (from = group key) |
| `flows` | `reload` | `mode` (default `full`) | Planned full refresh, consumed by the next execution |

```yaml
change_id: 2026-07-02_1430_rename-order-status
changes:
  structures:
    sales.refined_order:
      - directive: rename_field
        from: cd_status
        to: cd_order_status
```

Structure-scoped directives resolve before flow-scoped ones, each group in
declaration order with the target injected from its group key.

Change files require a configured `metadata_backend_connector`. The applied
log is the `_nld_deployment_change` table (PK `change_id`, with `applied_at`,
`content_hash`, `deployment_id`, `directive_outcomes`), completed by
`_nld_deployment_change_directive` (PK `change_id, outcome_key`): each
resolved directive is recorded on its own and never runs again, and a file
joins `_nld_deployment_change` once all its directives are recorded —
possibly over several namespace deploys, each applying the directives whose
subject (a rename's new name) belongs to its scope. A file with any applied
directive is immutable — a content-hash mismatch is an error ("declare a
new change file instead"). An unapplied directive older than an applied one
**touching a common asset** (a rename touches its old and new name) is an
out-of-order-gap error, never silently skipped; directives on unrelated
assets are independent, so one namespace's pending directives never block
another namespace.

Rename resolution is idempotent four-way logic: old exists / new absent ⇒
in-place `ALTER … RENAME`; new exists / old absent ⇒ no-op (already
effective); neither ⇒ no-op (CREATE uses the new name); both ⇒ for a
`rename_structure`, an error — but for a `rename_field` the declared rename
wins: the occupant column is dropped (surfaced as a leading DROP in the
preview, its data intentionally replaced) and the rename applied in place,
preserving the renamed column's data. The freed old name is reclaimed by any
new column the target declares. A structure reclaiming a name a pending
rename moves away deploys only after the rename target freed it, as a plain
CREATE with a fresh identity. On engines without in-place rename (BigQuery)
declared renames are refused.

`backfill_default` runs after DDL and hooks as
`UPDATE <schema>.<table> SET <field> = <value> WHERE <field> IS NULL`; it is
refused when the target structure is a VIEW.

## Connector capabilities

`ConnectorDeployCapabilities` parameterizes the engine differences:

| Capability | postgresql | bigquery | snowflake | duckdb | sqlite |
|---|---|---|---|---|---|
| `alter_column_set_default` | yes | yes | no (default change ⇒ REBUILD) | yes | no (default change ⇒ REBUILD) |
| `alter_column_type` | yes | yes | yes | yes | no (type/nullability change ⇒ REBUILD) |
| `alter_add_primary_key` | yes | yes | yes | yes | no (key declared inline on REBUILD) |
| `enforce_field_order_default` | yes | no | yes | no | no |
| `rename_column_in_place` / `rename_table_in_place` | yes | no | yes | yes | yes |
| `rebuild_in_transaction` | yes | no | no | no | no |
| `unique_on_primary_key` | yes | yes | no | yes | yes |
| `comparable_characterisations` | INDEX, PRIMARY_KEY, UNIQUE | PRIMARY_KEY | PRIMARY_KEY, UNIQUE | INDEX, PRIMARY_KEY, UNIQUE | INDEX, PRIMARY_KEY, UNIQUE |
| `default_data_type_sizes` | — | — | CHAR/CHARACTER/NCHAR (1,0), NUMERIC (38,0), TIME and the TIMESTAMP_* family (9,0), VARCHAR (16777216,0) | — | — |
| `unsized_data_types` | — | — | — | VARCHAR | — |
| `masking_policies` | no | no | yes | no | no |

`unique_on_primary_key` says whether the engine accepts a unique constraint
on exactly the primary key's columns. Snowflake refuses one ("Primary Key
with the signature already exists"), so there a field-level `unique` on a
single-column primary key is left out of the DDL, the diff and the schema
snapshot — the primary key already declares that uniqueness. The other
engines deploy it, so their tables carrying both constraints do not drift.

**Masking policies (Snowflake).** The policy statements lead the change set
(`CREATE MASKING POLICY IF NOT EXISTS`, `ALTER MASKING POLICY ... SET BODY`),
then the table statements, with `UNSET` before `SET MASKING POLICY`. `FORCE` is
never used and policies are never dropped. A new table, a replace-mode table and
the `__nld_new` table of a REBUILD carry the policy inline in their `CREATE
TABLE`. A REBUILD copy reads the old table through its live policy, so the
connection role must be entitled by it as well. The structure snapshot carries
`masking_policy` per field, left out of the hash when empty so structures that
do not mask keep their recorded hash. The masking state of a schema is read only
for a structure that declares a policy or whose recorded snapshot carries one.
The refusals (role not in `unmasked_roles`, `role` unset, unsupported type,
foreign policy on a sensitive column, policy owned by another declaration) fail
the structure before any statement runs.

All engines share the ANSI alias set (`CHARACTER VARYING→VARCHAR`,
`DECIMAL→NUMERIC`, `INT→INTEGER`, `TIMESTAMP WITHOUT TIME ZONE→TIMESTAMP`)
plus connector-specific aliases (e.g. Snowflake folds every integer spelling
into NUMERIC, the character family — `TEXT`, `CHAR`, `STRING` — into VARCHAR,
and maps `TIMESTAMP` to `TIMESTAMP_NTZ`; Snowflake's INFORMATION_SCHEMA reads
every character column back as TEXT, so without the alias a VARCHAR asset
would drift permanently against its own live column; SQLite collapses every
spelling onto its storage affinity, so two spellings of the same physical
column never read as drift). Comparable forms only
decide **whether** a type changed — a `FieldDiff` carries the declared
spellings and the live type with its full size, so rendered DDL keeps the
asset's own type spelling.

**Sizes compare the same way.** `default_data_type_sizes` maps a type to the
`(length, precision)` the engine applies to a bare declaration of it, and
`normalize_comparable_type_size` folds a size onto `(0, 0)` when it is that
default. A bare declaration and its explicit default spelling therefore
compare equal in the diff, the schema snapshot and the drift gate, and a bare
declaration keeps the `(0, 0)` size its recorded snapshots were hashed with.
The declared type is looked up before its comparable alias, because an alias
can merge types with distinct defaults — a bare Snowflake `CHAR` is
`VARCHAR(1)`, so it normalizes to `(1, 0)`, while `INTEGER` and `NUMBER(38,0)`
both normalize to `(0, 0)` and `NUMBER(18,2)` stays as declared.

This is what the Snowflake reader needs: it reads
`CHARACTER_MAXIMUM_LENGTH`, `NUMERIC_PRECISION`/`NUMERIC_SCALE` and the
datetime precision per catalog type. Dropping any of them makes every bounded
column read back unsized, and a deploy then plans a size-only ALTER on every
run — rendering the TEXT fallback (`TEXT(18, 2)` on a NUMBER column) or
losing the scale (`NUMBER(20)`). ADD COLUMN is rendered with the declared
length and precision.

`unsized_data_types` lists the comparable types whose declared size the
engine ignores and never reports back: DuckDB reads a declared `VARCHAR(26)`
back as `VARCHAR`, and its `TEXT` is an alias of `VARCHAR`. Their size always
normalizes to `(0, 0)`, so a sized or `TEXT` field redeploys unchanged
instead of reading as a change or as drift (recorded states compare the
same way, since the drift check normalizes both sides).

**Adding a mandatory column.** ADD COLUMN carries the declared nullability
and `default_value` on PostgreSQL, Snowflake and SQLite. A mandatory field
without a default therefore fails on a table that has rows — the engine has
nothing to put in them — and nothing is recorded: declare a `default_value`
to fill them, or add the field as optional, fill it, then make it mandatory.
DuckDB refuses an inline NOT NULL, so it adds the column with its default
(which fills the existing rows), then sets NOT NULL; without a default, a
check run first refuses the column over existing rows and leaves the table
unchanged.

SQLite has a single always-attached namespace: a declared schema resolves to
`main` and a `schema.table` path to `table`, so a structure written for a
PostgreSQL schema deploys unchanged on a database file.

## Bootstrap of an existing database

`--adopt` seeds the backend from a database whose tables predate it: for each
asset-matched structure the live schema is recorded as a `state_refresh`
baseline (no DDL, data untouched), minting a fresh `uid` when the asset has no
prior record. Unmanaged tables are not adopted and stay invisible. Adopt
never overwrites history — it inserts a flagged record and upserts the state
row. An adopt that finds no live table falls through to recreating the
structure from the asset.

## Failure semantics

A failing structure is recorded and the run continues with the independent
rest; structures whose claimed name a failed rename target never freed are
skipped. The run ends `success`, `partial`, or `failed` (recorded with
counters in `_nld_structure_deployment`) and a summary error lists every
failure. Statement execution is sequential without cross-structure rollback;
within a backup REBUILD the new copy is fully built before the swap, so a
pre-swap failure leaves the original table serving and the leftover
`<name>__nld_new` is dropped on the next attempt.
