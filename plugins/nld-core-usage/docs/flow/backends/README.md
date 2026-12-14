# Flow Backends

A flow's state is persisted through two backend families, both selected
by the flow's `state_backend_connector` and a processing engine:

- **Execution backend** (`core/nld/flow/execution/backend/`) — stores
  the execution header, execution state, execution history, and the
  per-step history.
- **Incremental (state) backend**
  (`core/nld/flow/incremental/impl/<strategy>/backend/`) — stores the
  incremental processing state and post-processing state for the flow's
  incremental type (`by_key`, `by_source_tst`, `no_increment`), and
  the planned-state slot.

This area documents, per connector, which commands each backend
supports. For the same matrix organised by incremental type, see
[`../incremental/`](../incremental/README.md). For the architecture
behind these backends, see
[`../execution-and-incremental-design.md`](../execution-and-incremental-design.md).

## Connectors and engines

A backend is resolved from the connector type plus an engine. The
engine defaults to `pydantic`; `duckdb` is opt-in per side via
`state_backend_connector.<side>.params.engine`:

```yaml
state_backend_connector:
  primary: postgres_metadata          # engine defaults to pydantic
  secondary:
    connector: s3_data_target
    params:
      engine: duckdb                  # opt into the DuckDB engine
```

When no backend is registered for a `(connector, engine)` combination,
the factory raises `Backend '<connector>' with engine '<engine>' is not
available`.

| Connector | Type id | Engines with an execution backend |
|-----------|---------|-----------------------------------|
| [PostgreSQL](./postgresql.md) | `postgresql` | `pydantic` |
| [BigQuery](./bigquery.md) | `bigquery` | `pydantic` |
| [Snowflake](./snowflake.md) | `snowflake` | `pydantic` |
| [DuckDB](./duckdb.md) | `duckdb` | `pydantic` |
| [SQLite](./sqlite.md) | `sqlite` | `pydantic` |
| [Local file](./local.md) | `local` | `pydantic`, `duckdb` |
| [S3 blob storage](./s3-blob-storage.md) | `s3_blob_storage` | `pydantic`, `duckdb` |

## Commands

| Command | Backend family | Method(s) exercised |
|---------|----------------|---------------------|
| `nld flow execute` | Execution + incremental | `retrieve_current_state`, `write_processing_state`, `write_post_processing_state` (+ partial variants); `save_execution_info`, `save_step_info`, `save_execution_state`, `save_execution_history_complete` |
| `nld flow state execution get-state` | Execution | `get_latest_execution_info(with_steps=False)` |
| `nld flow state execution get-history` | Execution | `get_execution_history(limit=…)` |
| `nld flow state execution get-steps` | Execution | `get_execution_history(limit=1)` then reads `info.steps` |
| `nld flow state incremental get-state` | Incremental | `get_processing_state`, `get_post_processing_state` |
| `nld flow state incremental compute` | Incremental | `compute_incremental_state` (in memory, via `retrieve_current_state`); `--persist` adds `save_planned_processing_state` → `write_planned_processing_state` |
| `nld flow state incremental get-planned` | Incremental | `get_planned_processing_states` → `read_planned_processing_states` (lists `PLANNED` state plans for the flow, newest first) |

See the `how-to-get-incremental-info` and `how-to-get-execution-info`
skills for the CLI flags and output shapes.

## Legend

The per-connector and per-strategy tables use:

- **✅** — implemented.
- **❌** — raises `NotImplementedError`.
- **`[]`** — the call succeeds but returns an empty result.
- **—** — not applicable; no backend is registered for that
  combination.

## General availability summary

### Execution backend

The read accessors live on the base `ExecutionBackendStateManager`:
headers come from `retrieve_latest_execution_state`, and steps from the
abstract `_get_steps_for(flow_uid)` hook every backend implements, so
every execution backend supports all three reads:

| Connector / engine | `get-state` | `get-history` | `get-steps` |
|--------------------|:-----------:|:-------------:|:-----------:|
| `postgresql` / `pydantic` | ✅ | ✅ | ✅ |
| `bigquery` / `pydantic` | ✅ | ✅ | ✅ |
| `snowflake` / `pydantic` | ✅ | ✅ | ✅ |
| `duckdb` / `pydantic` | ✅ | ✅ | ✅ |
| `sqlite` / `pydantic` | ✅ | ✅ | ✅ |
| `local` / `pydantic` | ✅ | ✅ | ✅ |
| `local` / `duckdb` | ✅ | ✅ | ✅ |
| `s3_blob_storage` / `pydantic` | ✅ | ✅ | ✅ |
| `s3_blob_storage` / `duckdb` | ✅ | ✅ | ✅ |

The table backends (PostgreSQL, BigQuery, Snowflake, DuckDB, SQLite)
read step rows from `*_execution_step_history` filtered on `flow_uid`.
The file and artifact backends (local, S3) persist steps inline (JSON / a
JSON column) and rehydrate them on read.

### Execution period columns

Every execution records the period it serves, `period_key` and
`scheduled_at` (see `guide-scheduling`), in `_nld_execution_history` and
`_nld_execution_state`; `_nld_execution_step_history` has no period. A table
created by an nld-core version without them keeps working: each SQL backend
(`SQLExecutionPeriodColumnsMixin`, `core/nld/flow/execution/table_columns.py`)
reads the columns of both tables once per process and leaves the period
fields a table lacks out of its reads and writes. Such a run records no period
and logs `ExecutionPeriodColumnsMissing` (`EXEC-BACKEND-103`) once, with the
statements for the missing columns. nld-core runs no DDL on these tables at
run time.

The upgrade is optional and can run at any time, before or after the version
change. It adds nullable columns, never recreates a table and creates no index.
A table created by a version with the columns already has them (before
`ts_inserted_at` / `ts_updated_at`; an upgraded table has them after — every
statement names its columns, so the order does not matter). On each of the two
tables:

| Backend | Statements |
|---------|------------|
| PostgreSQL | `ALTER TABLE <schema>.<table> ADD COLUMN IF NOT EXISTS period_key TEXT;` and `ALTER TABLE <schema>.<table> ADD COLUMN IF NOT EXISTS scheduled_at TIMESTAMPTZ;` — a catalog-only change under a short lock, so set a `lock_timeout` |
| DuckDB | `ALTER TABLE <schema>.<table> ADD COLUMN IF NOT EXISTS period_key VARCHAR;` and `... ADD COLUMN IF NOT EXISTS scheduled_at TIMESTAMPTZ;` |
| SQLite | `ALTER TABLE <table> ADD COLUMN period_key TEXT;` and `ALTER TABLE <table> ADD COLUMN scheduled_at TIMESTAMPTZ;`, only for a missing column (no `IF NOT EXISTS`) |
| Snowflake | `ALTER TABLE <schema>.<table> ADD COLUMN IF NOT EXISTS period_key TEXT;` and `... ADD COLUMN IF NOT EXISTS scheduled_at TIMESTAMP_TZ;` |
| BigQuery | `ALTER TABLE <dataset>.<table> ADD COLUMN IF NOT EXISTS period_key STRING;` and `... ADD COLUMN IF NOT EXISTS scheduled_at TIMESTAMP;` |
| local / S3 files | nothing: a file written without the fields reads them as None |

### Incremental backend

`compute` (preview) resolves the next run's processing state in memory
from `retrieve_current_state`, so it is available wherever the flow
runs. `get-state` needs the `read_processing_state` /
`read_post_processing_state` accessors; they are implemented on
PostgreSQL and Snowflake for both `by_key` and `by_source_tst`, on S3
blob storage for `by_key`, and on SQLite for `by_source_tst`.
`compute --persist` needs the planned-state write surface, gated on
both `FlowIncrementalDefinition.supports_planned_state` (strategy
layer; `by_key` and `by_source_tst` opt in) and
`IncrementalBackendStateManager.supports_planned_state` (backend
layer; `PostgreSQLIncrementalBackendMixin`,
`SnowflakeIncrementalBackendMixin`, `SQLiteIncrementalBackendMixin` and
`S3IncrementalBackendMixin` opt in). `get-planned` and
`nld flow execute --planned-state-policy` /
`--state-compute-only` read or write the same slot, so they share the
`compute --persist` column.

| Type | Connector / engine | Flow execution | `get-state` | `compute` | `compute --persist` |
|----------|--------------------|:--------------:|:-----------:|:---------:|:-------------------:|
| `by_key` | `postgresql` / `pydantic` | ✅ | ✅ | ✅ | ✅ |
| `by_key` | `bigquery` / `pydantic` | ✅ | ❌ | ✅ | ❌ |
| `by_key` | `duckdb` / `pydantic` | ✅ | ❌ | ✅ | ❌ |
| `by_key` | `local` / `pydantic` | ✅ | ❌ | ✅ | ❌ |
| `by_key` | `local` / `duckdb` | ✅ | ❌ | ✅ | ❌ |
| `by_key` | `s3_blob_storage` / `pydantic` | ✅ | ✅ | ✅ | ✅ |
| `by_key` | `s3_blob_storage` / `duckdb` | ✅ | ✅ | ✅ | ✅ |
| `by_key` | `snowflake` / `pydantic` | ✅ | ✅ | ✅ | ✅ |
| `by_source_tst` | `postgresql` / `pydantic` | ✅ | ✅ | ✅ | ✅ |
| `by_source_tst` | `bigquery` / `pydantic` | ✅ | ❌ | ✅ | ❌ |
| `by_source_tst` | `snowflake` / `pydantic` | ✅ | ✅ | ✅ | ✅ |
| `by_source_tst` | `duckdb` / `pydantic` | ✅ | ❌ | ✅ | ❌ |
| `by_source_tst` | `local` / `pydantic` | ✅ | ❌ | ✅ | ❌ |
| `by_source_tst` | `sqlite` / `pydantic` | ✅ | ✅ | ✅ | ✅ |
| `no_increment` | any / `pydantic`, `duckdb` | ✅ (no-op) | ❌ | ✅ (empty) | — |

`by_source_tst` has no S3 backend and
no DuckDB-engine backend; `by_key` has no SQLite backend. `no_increment` is a connector-agnostic
pass-through: it persists no state, so `get-state` has nothing to read
and there is no planned-state slot.
