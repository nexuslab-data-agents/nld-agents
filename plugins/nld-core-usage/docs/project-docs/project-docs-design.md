# Project Documentation UI (`nld docs`)

`nld docs` turns an nld project into a web application: a browsable view of
every namespace, structure, field, flow, template, standard, owner, term and
lineage edge the repository declares, with the schedule nld derives for each
flow, optionally overlaid with the live state of the running system — an
execution cockpit for one project or for a whole platform.

Two properties shape the whole design:

- **The document is built from the repository alone.** No database is
  contacted to build it, so it can be produced in CI, diffed between commits
  and read offline.
- **The live state is a separate, best-effort layer.** Every state section
  degrades to "unavailable" with its reason, so the project view always works
  with no environment at all. Reading the state never writes to the system it
  reads.

Code lives under `core/nld/docs/`; the CLI under `core/nld/cli/docs/`.

## Table of Contents

1. [CLI](#1-cli)
2. [The snapshot](#2-the-snapshot-projectsnapshot)
3. [Where documentation comes from](#3-where-documentation-comes-from)
4. [Coverage and issues](#4-coverage-and-issues)
5. [The generated site and its pages](#5-the-generated-site-and-its-pages)
6. [Schedules, dependency rules and periods](#6-schedules-dependency-rules-and-periods)
7. [The live state](#7-the-live-state)
8. [How the page reaches its state](#8-how-the-page-reaches-its-state)
9. [Platform catalog builds](#9-platform-catalog-builds)
10. [Code map](#10-code-map)

---

## 1. CLI

```
nld docs build   [--target <dir>] [--env <env>] [--base-url <url>]
                 [--state-url <url>] [--state-source none|file|api] [--catalog <dir>]
nld docs deploy  (same options as build)
nld docs serve   [--target <dir>] [--env <env>] [--profile-name <profile>]
                 [--history-runs <n>] [--host <addr>] [--port <n>]
                 [--no-state] [--no-build] [--open]
                 [--sync-interval <minutes>] [--state-store <file>|memory]
nld docs check   [--env <env>] [--min-coverage <ratio>] [--catalog <dir>]
nld docs state build    [--target <dir>] [--env <env>] [--profile-name <profile>]
                        [--history-runs <n>] [--base-url <url>]
                        [--state-url <url>] [--state-source none|file|api]
nld docs catalog build  [--catalog <dir>] [--target <dir>] [--env <env>]
                        [--with-state] [--profile-name <profile>]
                        [--history-runs <n>] [--base-url <url>]
nld docs catalog serve  [--catalog <dir>] [--target <dir>] [--env <env>]
                        [--profile-name <profile>] [--history-runs <n>]
                        [--host <addr>] [--port <n>] [--no-state] [--open]
                        [--sync-interval <minutes>] [--state-store <file>|memory]
```

Every command also takes `--root-folder-path` and `--log`.

| Command | What it does |
|---|---|
| `build` | Generates the static site from the project assets |
| `deploy` | Same, plus a standalone `serve.py` launcher — the self-contained deployable app |
| `serve` | Builds the site and serves it locally, with the live state synchronised into a store and the read-only state API |
| `check` | Reports documentation coverage, cross-references and scheduling findings; **exits 1** on a broken reference or under `--min-coverage` |
| `state build` | Collects the live state once into a `state.json` beside a published site |
| `catalog build` | One site per project of a platform catalog, plus the platform's own site at the root; `--with-state` publishes every project's state with it |
| `catalog serve` | Builds the catalog and serves every project, with the platform cockpit at the root and one synchroniser for all of them |

| Option | Meaning |
|---|---|
| `--target` | Folder the site is written to. Default `output/nld-docs` under the project root (under the root folder for the catalog commands) |
| `--env` | Environment the live state is read for, and the one the site is built for. See [§7](#7-the-live-state) for how it selects the connection profile |
| `--profile-name` | Connection profile the live state is read through. Default: the one the environment declares (`environments.values.<env>.connection_profile`) |
| `--history-runs` | Executions read per flow, newest first. Default `1000`; at least 1 |
| `--host` / `--port` | Bind address and port of the local server. Default `127.0.0.1:8765` |
| `--no-state` | Serve the project documentation only, without the live-state layer: no backend is ever read |
| `--no-build` | Serve an already generated site instead of regenerating it (`serve` only) |
| `--open` | Open the served site in the default browser |
| `--sync-interval` | Sync the live state into the store every this many minutes, `0` to switch the automatic sync off (0 to 10080). Replaces the schedule set on the Admin page; without it the stored schedule applies, off until switched on |
| `--state-store` | DuckDB file the synced live state is kept in, or `memory`. Default `output/nld-docs-state/<env>[-<profile>].duckdb` under the project (`catalog-<env>[-<profile>].duckdb` for `catalog serve`) |
| `--min-coverage` | `check` fails when the documented share of assets is under this ratio (0.0–1.0) |
| `--base-url` | Public URL the site is served from, when it is not the folder root |
| `--state-url` | Where the published page reads its live state from (an API, or a `state.json`) |
| `--state-source` | `none` / `file` / `api` — how the published page reaches its state. Default: `file` when `--state-url` is given, otherwise `none` |
| `--catalog` | Folder holding `nld_project_catalog.yml`. Default: the root folder |
| `--with-state` | `catalog build` only: collect every project's live state and publish it beside its site |

Every `nld docs` command loads **every** entity type: the documentation covers
the whole project, not a slice of it.

`serve` and `catalog serve` warn when `--host` is not a loopback address and
the state layer is on, because that exposes the live-state API — and the Admin
endpoints that start a sync — beyond the machine: use `--no-state` or a
loopback address on a shared network. They serve until `Ctrl+C`, and say in
the terminal where the state is kept and when it is synced.

`build`, `deploy` and `check` list the repository issues, each with its level
(`[error]`, `[warning]`, `[info]`). `check` hides its completion line (and
therefore its start line), so its output stays clean for CI.

---

## 2. The snapshot (`ProjectSnapshot`)

One serialisable document holding the whole project (`nld/docs/models.py`,
built by `nld/docs/snapshot_builder.py`):

| Field | Holds |
|---|---|
| `schema_version` | Snapshot schema version (`1.8`) |
| `meta` | `generated_at`, `generator_version`, `environment`, and `next_runs`: the next expected runs of every scheduled task after the build ([§6](#6-schedules-dependency-rules-and-periods)) |
| `project` | Project-level summary and its documentation: `name`, the optional `display_name` of `nld_project.yml`, environments, properties, variables, the connections the assets name (no credential) |
| `namespaces` | Every namespace, its documentation and its contents |
| `entity_types` | The entity types present, as the UI presents them: display name, category, folder name, search direction, count |
| `structures` | Per structure: type, connector, the `database_name` and `schema_name` its namespace maps it to, fields (nested `fields` included), characterisations, primary key, templates, tags, properties, business metadata, data/technical owners, model links, audit id, SQL hooks, `produced_by` / `consumed_by`, origin and stats |
| `flows` | Per flow: its sources/predecessors, target, strategy, SQL, documentation, and per environment its `schedules` — the declaration, the predecessors the resolver settles on, and what nld derives from them ([§6](#6-schedules-dependency-rules-and-periods)) |
| `entities` | Every other entity type, keyed by type name, each with every attribute under its YAML name, the ones its YAML leaves to their default included |
| `terms` | The business vocabulary |
| `lineage` | The lineage graph (`nld/docs/lineage_builder.py`); a node read under another project's id carries `external_id` |
| `counts` | Per-type counts |
| `documentation_coverage` | `DocsCoverage` — documented / total, and what is missing |
| `issues` | `DocsIssue` list — see [§4](#4-coverage-and-issues) |

`display_name` is what the sidebar, the browser tab, the overview and the
platform index show; `name` stays the identifier commands, schemas and the
catalog use:

```yaml
name: acquisition_orders
display_name: Orders Acquisition
```

Every path the snapshot carries is **relative to the project root**, so the
document does not depend on where the project was checked out.

`content_json()` serialises everything **but** `meta`, sorted — that is the
form to diff two builds with, since `meta` changes on every run. The next runs
depend on the time of the build, which is why they live in `meta`.

---

## 3. Where documentation comes from

Documentation is read from the filesystem, next to the asset it describes.
Nothing has to be declared in the YAML for an asset to become documented
(`nld/docs/documentation.py`, `nld/docs/source_index.py`):

| File | Documents |
|---|---|
| `<entity>.md` next to an asset | That asset |
| `_namespace.md` in a namespace folder | That namespace |
| `README.md` or `PROJECT.md` at the project root | The project |
| `README.md` or `PROJECT.md` in the catalog folder | The platform, on the root site of a catalog build ([§9](#9-platform-catalog-builds)) |

Each resolved file becomes a `DocsDocumentationBlock` (`title`, `content`,
`source_path`).

---

### Sensitive values

The snapshot builder masks the audit of a structure that has `sensitive`
fields (`ProjectSnapshotBuilder._resolve_audit_sensitive_columns`): the values
of those columns read `***` in the payload, the raw YAML (`source_text`) is
dropped when it holds such values, and the frontend shows the lock marker next
to sensitive fields and audited columns. An audit whose structure cannot be
resolved is masked on every column (fail closed). The markdown sidecars are
free text, published as is.

The `masking_policy` governance entities appear among the entity types of the
snapshot (category Governance, folder `governance/masking_policy`) like the
owner entities. They carry role names, no values.

## 4. Coverage and issues

`DocsCoverage` reports `documented` of `total` documentable assets, `ratio`,
and the list of what is `missing`. `nld docs check` prints it and gates on
`--min-coverage`.

`DocsIssue` records one inconsistency found while reading the repository:

| `kind` | Means | Logged as | Fails `check`? |
|---|---|---|---|
| `broken_reference` | An asset points at something that does not exist (a flow source or target, a model-link side) | `[error]` | **Yes** — exit 1 |
| `external_reference` | A reference resolved by *another project of the platform* | `[error]` | No |
| `unused_template` | A template no structure uses | `[info]` | No |
| `scheduling` | A finding of the scheduling validation ([§6](#6-schedules-dependency-rules-and-periods)), on `flow:<id>` or, for an environment-wide one, `scheduling:<environment>` | `[warning]` | No — always a warning, whatever severity the validator gives |
| `project_not_built` | On the root site of a catalog: a product that could not be built | — | No |

The reference check is `EntityReferenceValidator`, the same one
`nld flow validate` runs, so the two gates cannot drift: a reference may be
fully qualified or relative to the namespace declaring it, and it matches a
structure id exactly.

`external_reference` is why `--catalog` matters: naming the catalog lets a
reference into another project be recognised as external rather than broken.
For a refined layer reading its acquisition layer, that is the difference
between a clean report and a page of false alarms. The single-project check
matches ids exactly; the looser joins of a catalog build (a table declared
again, an owner id read under a prefix, [§9](#9-platform-catalog-builds)) are
made only there.

The `scheduling` findings are those of `nld scheduling validate` on each
environment's resolved graph (see `guide-scheduling`): `cron_not_portable`,
`min_satisfied_out_of_bounds`, `previous_period_without_calendar`,
`predecessors_calendar_mismatch`, `cadence_below_declared`,
`frequency_undeclared`, `timezone_unset`. The coverage page marks them as
warnings. `nld docs check` never fails on them, even on the ones
`nld scheduling validate` reports as errors: gate the scheduling with
`nld scheduling validate` itself.

---

## 5. The generated site and its pages

A buildless HTML/CSS/JS template shipped as package data
(`nld/docs/site/assets/`) — no build step, no CDN, no front-end dependency.
`DocsSiteBuilder` writes:

| File | Role |
|---|---|
| `index.html`, `styles.css`, `app.js`, `cockpit.js`, the SVG marks | The template assets; `cockpit.js` draws the cockpit, the Longest runs page and the Linked flows card, for a project's site and a catalog's root alike |
| `snapshot.json` | The machine-readable document the site renders |
| `snapshot.js` | The same document as a script, so the site also opens from `file://` |
| `docs.config.json` / `docs.config.js` | `DocsSiteConfig`: `base_url`, `state_source`, `state_url`, `state_generated_at`, `project_name`, the catalog's `projects` (each with its `state_url`, `state_message` and `predecessors`), `platform_href`, `platform_index_href`, and `platform` on a catalog's root |
| `state.json` | The collected live state, when one was written |
| `serve.py` | Standalone launcher of the static export, written by `nld docs deploy` only |
| `README.md` | How to open or serve the folder |

`nld docs deploy` prints the launcher command (`python <target>/serve.py`). The
launcher serves the static files only; the live state comes from
`nld docs serve`, or from a published `state.json`.

The site's files are served with `Cache-Control: no-cache`, the API with
`no-store`.

### Navigation

- **The sidebar** has an icon per entry: Overview, Cockpit, Longest runs,
  Namespaces, Flows, Lineage, Live state, then one menu per entity category
  in nld-core's display order (Structure, Scheduling, Vocabulary,
  Governance…; a type declared without a `category` lands in "Other"), and
  Admin on a served site. The state pages show only when the site has a state
  source. The sidebar can be reduced to a rail of icons, a choice kept in
  `localStorage`.
- **The namespace scope**, the picker under the search box, narrows every
  page to a namespace and the namespaces under it: lists and counts, search
  (entities declared at the project root stay findable), the lineage graph,
  the cockpit and the live state. It is kept in `localStorage` per project.
  The Admin page is not narrowed: a sync covers the whole project.
- **Identifiers** read `[namespace] name`. List pages carry a filter toolbar:
  a text box over names and descriptions, and a namespace type-ahead.

### Pages

| Page | Address | Shows |
|---|---|---|
| Overview | `#/` | The project, its documentation, a health strip of its flows, and the documentation coverage (opening the coverage report, `#/coverage`) |
| Cockpit | `#/cockpit` | For one environment: the flows failed, interrupted, late and running, the success rate, the rows written and the run time of the last 24 hours; what needs attention, with the recorded error or the reason; the runs per day by outcome over the history; the latest execution of every flow, sortable and filterable, with its health and its recent runs |
| Longest runs | `#/longest-runs` | The flows ranked by their longest run over the history: that run and its start (opening its execution lineage), the typical run (the median of the runs that ended, which one outlier does not move), how many times longer the longest one took, the latest run, the number of runs timed and their total. A run in progress counts with the time it had run when the state was read |
| Flow | `#/flow/<id>` | Definition, then the Schedule card ([§6](#6-schedules-dependency-rules-and-periods)), the Scheduling table (declarations, the effective retry budget and the line that set it, params), the SQL the task runs (the `<flow>.sql` file, or the query rendered from `target_from_sources_mapping`), and its executions: the duration of the latest 90 runs, the runs newest first 50 at a time ("Show 50 more"), a run picker listing the latest 100 |
| Execution lineage | `#/flow/<id>/run/<uid>` | The runs one run read from and the runs that read it, as a graph — see below |
| Structure | `#/structure/<id>` | Definition (its table `database.schema.name` when its namespace is mapped), Governance, characterisations (primary key, business key, then the others), Fields, Linked flows, Latest audit, Model links, Deployment; the YAML folded at the bottom |
| Model / Audit | `#/structure/<id>/model`, `#/structure/<id>/audit` | Opened by **Show Model** and **Show Audit**: the structures its model links join, centred on it (a click re-centres), field to field; the full audit |
| Entity | `#/entity/<type>/<id>` | Every attribute of the entity, defaults included |
| Lineage | `#/lineage`, `#/lineage/<key>` | The lineage graph — see below |
| Live state | `#/state` | Deployments (drift against the repository) and data freshness |
| Admin | `#/admin` | Served sites only: sync now, the store, the automatic sync schedule, the last syncs ([§8](#8-how-the-page-reaches-its-state)) |

**The fields table** of a structure shows the physical table: the declared
fields plus those its structure templates contribute, each with its origin.
It scrolls sideways; its columns can be hidden and reordered (Template and
Origin start hidden), and "Hide template fields (N)" leaves the declared ones
— both kept in `localStorage`. The most frequent values of an audited column
open in a dialog.

**Linked flows**, on a structure page after its fields, lists the flows
writing the structure, then those reading it, with — from the live state —
each flow's health, its last run (opening its execution lineage), how long it
took, the rows written, the last success, the expected frequency and the strip
of its latest runs. Without the live state it lists the flows and their role,
and says why their runs are missing.

### The execution lineage

No run records the run it read, so the page infers it, run by run, from what
each run recorded and the snapshot's lineage:

- **The window it read.** A run that recorded a pull window read the
  delivered runs (succeeded or warning) of each upstream flow that ended
  inside it, `pull_from` excluded, `pull_to` included.
- **Before it started.** Without a window, it read the latest delivered run
  of each upstream flow ending before it started.
- **The last write.** The upstream run whose span (one second of margin on
  each side) holds the `previous_layer_last_updated_at` the run recorded is
  marked as having written the latest data the run read.
- **Views are looked through**: the run behind a view is the one writing what
  it selects.
- **Downstream** is the same rule read the other way.
- **When nothing is found, the page says why**: no run stored, none ended
  inside the window, none ended before the run started, the run delivered
  nothing, nobody read it, the table is written in another project.

It is drawn as a graph: a box per flow with its short name, the status of its
run with its icon, how long ago it started and how long it took (`4m 12s`),
`+N` when the box stands for several runs. Upstream and Downstream choose the
depth (None, 1, 2, 3, All; two each way to start with); Status shows the run
this lineage went through, or the flow's latest run. Links through views are
dashed, the one that wrote the latest data read is emphasised, and a
structure where the lineage stops is a dashed box. Drag to pan, wheel to zoom,
click a box (or Enter on it) for its runs in the panel, double-click to follow
its run, right-click (or the menu key) for its menu: the flow or structure
page, the execution lineage of this run, its place in the lineage graph, its
product's own site (on a platform), only what fed it / what it fed, copy the
id. **Plan a run…** is listed and disabled: the documentation only reads the
state. The choices are kept in `localStorage`.

### The lineage graph

The lineage page draws like the execution lineage, from the same code: a box
per flow or structure with its short name, read whole (a column is as wide as
its longest name, from 216 to 520 px; past that the middle is cut and the name
is drawn whole over the box on hover or focus), and one status line — a flow's
latest run and how long ago it started; a structure's kind (`table`, `view`,
`source`) and when it was last updated, or its drift, or that it is not
deployed (never said of a view, which its flow creates). Flows and structures
are told apart by their icon and the legend.

- **Focused on a node** (`#/lineage/<key>`): its lineage alone, so many hops
  upstream and downstream (two each way to start with), what feeds it on the
  left and what it feeds on the right.
- **The whole graph** (`#/lineage`) keeps the selection, the groups (by
  namespace level, or leaf) and folding a namespace to one box with
  aggregated links. A selection matches names and, once the state is read,
  statuses: `status:failed`, `status:interrupted`, `status:running`,
  `status:late`, `status:ok`, `status:drift`, `status:in-sync`,
  `status:undeployed`.
- **Mouse**: a click shows a box in the panel beside the graph, a
  double-click focuses on its lineage, a right-click opens the menu of the
  execution lineage.
- The page is drawn again when the live state arrives.

Both graphs carry the schedules' dependency rules and cadences ([§6](#6-schedules-dependency-rules-and-periods)).

---

## 6. Schedules, dependency rules and periods

The scheduling layer derives a calendar, a cadence and a dependency rule for
every scheduled flow task, and every run records the period it serves (see
`guide-scheduling`). The docs show all three.

**What the snapshot carries.** Each entry of `flows[].schedules` (one per
environment, `DocsFlowScheduleSummary`) holds:

| Field | Holds |
|---|---|
| `task_id`, `enabled`, `trigger_kind`, `cron`, `frequency`, `params`, `max_attempts`, `max_attempts_origin` | The declaration |
| `predecessors` | The preconditions as declared on the trigger |
| `resolved_predecessors` | What the resolver settles on (derived lineage plus adjustments); each with `external`, its `alignment` and `alignment_text`, and its `calendar` |
| `resolution_error` | Why the environment's scheduling did not resolve |
| `timezone` | The environment's `scheduling.timezone`; None when its crons run in UTC |
| `resolved` | `DocsResolvedSchedule`: the `calendar` (cron, timezone, the `source_task` it is inherited from, description) and `calendar_text`, the `derived_cadence` and `cadence_text`, `cadence_below_declared` and its `cadence_explanation`, a short `cadence_label` for the graphs, and for a flow trigger the `rule`, `min_satisfied`, `predecessor_count` and `rule_text` |

The texts are those of `nld scheduling info` (`describe_calendar`,
`describe_cadence`, `describe_dependency_rule`), so the page and the command
read the same. Each environment's graph is resolved and validated in its own
`scheduling.timezone`, UTC when unset.

**Next runs.** `meta.next_runs` (at build) and the live state's `next_runs`
(at each collection) hold the next 5 expected runs of each enabled task that
has a calendar: the tick, the period key and, for a flow trigger, the
predecessor runs it waits for (task, alignment, period key, tick). Both come
from one pure function over the snapshot's schedule data, `plan_next_runs`,
which mirrors `ExpectedRunPlanner`: the live state needs no registry and no
graph, and plans before any connection, so the next runs are there even when
no backend answers. The page uses the fresher of the two lists, and says when
the runs it holds are past.

**Calendars across products.** A task waiting for another product's task gets
that task's calendar only in a catalog build, which resolves the scheduling
graphs of every project of the catalog before building the snapshots
([§9](#9-platform-catalog-builds)). A single-project build keeps that task
`unknown`, and the page says that only the platform documentation reads that
calendar.

**The Schedule card**, on the flow page right after Definition: one block per
environment, the site's environment first, each giving the state; the
schedule in words, or disabled, on demand, unresolved, or a calendar another
product holds; the timezone (UTC when none is declared); what it waits for
(all, any or at least n of its predecessors, and which run of each); the
derived and the declared cadence, with a "below declared" badge and its
reason; the next runs with their period and the predecessor runs each one
waits for; then the flow's scheduling findings.

**Marks on the graphs.** The lineage graph and the execution lineage draw the
schedules of one environment, named in the legend: the live state's, else the
one the site was built for, else the first one a schedule names.

| Mark | Where | Means |
|---|---|---|
| `ANY`, `≥ n` | Where the links join a flow | It starts after any of, or at least n of, its predecessors. `all`, the default, carries nothing |
| `D-1`, `W-1`, `M-1` (`P-1` for another cadence) | On a link | The predecessor's run of the previous period counts |
| `since last` | On a link | The predecessor's latest run since the task last ran counts. The same period carries nothing |
| `daily · 02:00`, `daily · after 02:00`, `on demand`, `disabled`, `unknown` | On the top border of each local flow box | Its `cadence_label`; "after" marks a flow-triggered task |
| Dotted link | Between products | A link to or from another product |

An external predecessor has no flow id in a snapshot, so its alignment badge is
not drawn; the rule badge is. With structures only, no flow is drawn, so
no mark is either.

The marks are nld-core's reading of each trigger, not a statement about what a
scheduler runs: nld-core ships no scheduler support declaration. A generator
can report what its scheduler cannot express through
`find_unsupported_settings` (see `guide-scheduling`); the docs do not, and the
Kestra scheduling generator declares no support yet, so a rule or alignment it
does not translate still shows its badge.

**The period of each run.** A run of the live state carries the `period_key`
and the `scheduled_at` it recorded. The runs table gains a Period column once
a listed run recorded one (its tooltip gives the scheduled time), and the run
summary and the execution lineage name the period. A run records a period only
when its execution backend can hold it: on a SQL backend whose
`_nld_execution_history` / `_nld_execution_state` lack the `period_key` and
`scheduled_at` columns, runs go on and record none until the two nullable
columns are added (an optional `ADD COLUMN`, run at any time; see
`guide-scheduling`), and the docs reader skips the columns a table does not
have.

---

## 7. The live state

`LiveStateCollector` (`nld/docs/state/collector.py`) reads the running
system into a `DocsLiveState`. Every read is best effort: a section that
cannot be reached reports itself unavailable **with the reason** — a short
category (`connection failed`, `authentication failed`, `table or schema
missing`, `configuration error`, `timed out`, `unexpected metadata format`,
`backend error`), never the driver's message, which can name hosts and users;
the full error goes to the server log — and the UI keeps rendering everything
else.

**Which system is read.** The environment is `--env`, else `NLD__ENVIRONMENT`.
The declared `environments.default` is deliberately not used: it is usually
production, and the database answering on a laptop is usually not. The
connection profile is `--profile-name`, else the environment's
`connection_profile`, else the default one:

```yaml
environments:
  default: prd
  values:
    prd:
      connection_profile: prod
```

- A connection that does not declare the requested profile is reported
  unavailable; it is never read through another profile, which would show one
  environment under the name of another.
- The page names the environment and the profile separately, and the command
  warns when an environment declares no profile (the default one is then
  read). It does not refuse: in a pod the default profile is the right one.
- An environment the project does not declare is refused: the command fails
  rather than read another one (in a catalog build, that project alone has no
  state, with the reason).

**Reading never writes.** No metadata table is created, and on PostgreSQL and
SQLite the session itself refuses writes (`set_session_read_only()`); the
other engines rely on the reader issuing only `SELECT`s. Each collection opens
its own connectors through `StateConnectorPool` — per connection and profile,
a failing connection tried once — and closes them all at the end, so no
connection left open holds locks on the metadata tables between two syncs.

**How executions are read.** `ExecutionBackendReader`
(`nld/flow/execution/reader.py`) reads the executions of every flow of a SQL
backend in a fixed number of `SELECT`s: the history is ranked per flow
(`ROW_NUMBER()`), so a flow that runs often does not push a rare one out of
the read, and bounded by the start of the period shown — the newest run of
each flow is kept whatever its age, so an idle flow shows its latest run.
A missing table means nothing ran; a column the environment does not have is
left out, so an environment on an older nld-core can be read. The SQL text of
the steps is not read. File and object storage backends are read flow by flow
(two downloads per flow on object storage).

**History defaults.** The docs read `DEFAULT_HISTORY_RUNS = 1000` runs per flow
(`--history-runs`) over `DEFAULT_HISTORY_DAYS = 90` days (no option sets the
days). A thousand runs cover a daily flow's 90 days and an hourly flow's 41;
a flow that ran more often than that within the period has
`history_truncated`, and a figure the runs read do not cover is shown as a
lower bound (`≥`). Flows whose backend cannot be read are counted in a notice
above the figures, and rates are rounded down, so 1 999 successes out of
2 000 never read 100%. Each recorded error is cut to 2 000 characters.

| Section | What it holds |
|---|---|
| `backend` | The metadata backend the project declares: connection name, connector type, metadata schema |
| `structure_deployments` | Per structure: whether and when it was deployed, the deployment id, the deployed hash vs the repository hash, and whether it has `drift` |
| `flow_deployments` | The same for flows, on the flow YAML hash |
| `executions` | Per flow that tracks its state: the latest *attempt* (outcome, start/end, duration, error, pull window, source and previous-layer timestamps, rows, steps), `last_success_at` from the execution state, `history` (one `DocsFlowRun` per run: outcome, start/end, duration, rows read/written/in error, error, pull window, `previous_layer_last_updated_at`, `source_extracted_at`, `period_key`, `scheduled_at`), `history_truncated`, and `reached` |
| `sla` | Each flow's declared `frequency` against its last successful run, per environment |
| `freshness` | Each target structure's data age, from its producing flow |
| `next_runs` | The next expected runs of each scheduled task after the collection ([§6](#6-schedules-dependency-rules-and-periods)) |

The state also carries `environment`, `connection_profile`, `history_days`,
`available` / `message`, and the availability of each part as a
`DocsStateSection` (`status`, `message`): the backend's own `section`,
`deployment_section` and `execution_section`.

**The outcome of a run** is `succeeded`, `warning`, `failed`, `running` or
`interrupted`. A run writes its header without a status when it starts, so a
killed pod leaves the same record as a run in progress: without an end, a run
is `running` when it is the latest of its flow and started less than 24 hours
ago (`RUNNING_MAX_AGE`), otherwise `interrupted`.

**SLA classification** (`_sla_status`) — the latest record decides, so a
failed or still-running latest attempt is reported as such rather than as
"never run", and an unreadable backend yields `unknown` instead of a verdict:

| Status | When |
|---|---|
| `paused` | The flow's schedule in that environment is disabled |
| `unknown` | The backend was not reached, or there is no expected interval / age |
| `never_run` | Reached, but no execution recorded |
| `failed` / `running` / `interrupted` | That is the latest attempt's outcome |
| `on_time` | The last success is at most `expected_interval × 1.5` old (`SLA_TOLERANCE_RATIO`) |
| `late` | Older than that |

The expected interval comes from the flow's declared `ExecutionFrequency`
(see `guide-scheduling`); an unparseable value yields no interval, hence
`unknown`.

**The health of a flow**, on the cockpit, adds to the outcome of its latest run
what no run tells. From the most to the least urgent: `failed`,
`interrupted`, `late`, `unreachable` (its state backend could not be read),
`running`, `warning`, `succeeded`, `never_run`, `paused` (every schedule
disabled).

**Freshness** dates a structure's data from its producing flow's
`source_last_updated_at`, else its `previous_layer_last_updated_at`, else its
last success — never the latest attempt, since only a successful run delivers
data. `source` names which one was used.

---

## 8. How the page reaches its state

### The server and its API

`nld docs serve` (and `catalog serve`) adds a stdlib HTTP server
(`nld/docs/server/docs_server.py`):

| Endpoint | Returns |
|---|---|
| `GET /api/snapshot` | The snapshot the site was built from |
| `GET /api/state` | The state the last sync stored. Before the first sync of the project ends, the request waits for it, then says the state is not synchronised yet |
| `GET /api/health` | Whether the server is up, and whether it serves the live state (`state_enabled`) |
| `GET /api/admin/sync` | The store, the schedule and the last syncs, for the Admin page |
| `POST /api/admin/sync` | Starts a sync of the project (`?scope=all`: of every project the server reads). `202` when accepted, `409` when a sync is already running |
| `POST /api/admin/schedule` | Sets the automatic sync (a JSON body of at most 4 KiB: `enabled`, `interval_minutes`, `start_at`) |

The two `POST` endpoints are the only writes of the API, and they write the
docs' own store, never the system it reads. They need the
`X-NLD-Docs-Request: sync` header and, when the browser sends an `Origin`, the
server's own; anything else gets `403`. A link or a form of another site
cannot send the header, and a script of another origin cannot send it without
a CORS preflight the server never answers. This is a guard against
cross-site requests, not authentication: keep the server on loopback, or put
it behind the host's access control.

Under `catalog serve`, the API also answers under the folder of each product
(`/<product>/api/state`).

### The store and the synchroniser

Pages never wait on a backend. The server runs one synchroniser thread that
reads the backends and stores the result; every page reads what the last sync
stored.

- **When the backends are read**: at start when the store holds nothing, when
  the Admin page asks, and on the automatic schedule when it is switched on —
  one sync at a time.
- **The automatic sync is off by default** and set on the Admin page: every N
  minutes, from an optional start date and time (one interval after saving
  otherwise), so a sync started by hand does not move the next ones. The
  schedule is a row of the store: a restarted server follows it, and runs at
  once a sync it missed while it was down. `--sync-interval N` replaces it
  (`0` switches it off).
- **Pages follow the syncs.** An open page asks the status endpoint every
  30 seconds (not while the tab is hidden) and reads the state again when a
  sync stored a newer one. A served page reads the state in the background
  when it opens.
- **The store** is a DuckDB file outside the served folder,
  `output/nld-docs-state/<env>[-<profile>].duckdb`, one file per environment
  and profile so their states never mix. DuckDB is an optional extra of
  nld-core (`nld-core[duckdb]`): without it, or with `--state-store memory`,
  the state is kept in memory until the server stops, and the Admin page says
  so. Two servers cannot share one store file — DuckDB locks it — so the
  second keeps its state in memory and says why; give it its own
  `--state-store`.
- **Runs add up.** A sync merges the runs it read with those the store holds,
  by `flow_uid`; a run the store holds as running that the new read does not
  return is marked interrupted. Each flow records since when its history has
  no gap, so a flow running more than `--history-runs` times between two syncs
  says its history is truncated. Runs are kept 90 days, the days the pages
  show.
- **An old state, dated, beats none.** A sync that reaches no backend keeps
  the stored state; a flow that cannot be read keeps its last runs; the
  failure is in the Admin page's list of syncs.
- **A cache, not a database.** The store's tables (`docs_store_meta`,
  `docs_live_state`, `docs_flow_run`, `docs_flow_coverage`, `docs_sync_run`)
  carry a layout version (`3`). When the layout changes the tables are
  dropped and filled by the next sync, never migrated; the sync schedule is
  carried over. The runs accumulated beyond what one read returns are lost
  then, once.

**The Admin page** starts a sync of the project — on a platform, of the
product picked there (the one the namespace scope names first), or of every
product — switches the automatic sync on or off, says when the state is kept
in memory and what that costs, and lists the last 50 syncs with their
duration, flows read and runs stored.

### State sources

`state_source` tells the page where to look:

| `state_source` | The page reads | Set by |
|---|---|---|
| `none` | Nothing — the project view only; the state pages are hidden | The default for `build` / `deploy`, `catalog build` without `--with-state`, and `serve --no-state` |
| `api` | `/api/state` of the server, synced into its store | `nld docs serve`, `nld docs catalog serve` |
| `file` | A `state.json` next to the site | `nld docs state build`, `catalog build --with-state`, or `--state-url` on a build |

`nld docs state build` exists for a published site, which has no API to call:
it collects the state once and writes it beside the site, so a scheduled job
can refresh it while the site stays static — no endpoint to expose, no
credentials in a browser, no CORS. The cost is that the state is only as
fresh as the job. It warns when no backend could be reached, because the
published state would then show every section as unavailable. A site with a
`file` state shows the cockpit and the state pages, but no Admin page.

A published state carries the errors the executions recorded over the history
— up to 90 days, 2 000 characters each — which can quote SQL, hosts or URLs:
publish it behind the same access control as the logs. Its size grows with
the runs it holds.

---

## 9. Platform catalog builds

A data platform is several nld projects, and a reader should not have to know
which one holds the table they are after. `nld docs catalog build` reads
`nld_project_catalog.yml` (see `guide-project-catalog`) and builds:

- **one self-contained site per catalogued project**, in its own folder under
  the target — each readable alone;
- **`platform_index.js`** at the root, which every product site loads after
  its own page: every product's structures and flows with the product
  declaring them, which flow writes and reads what, the views, and where each
  product's live state is read. A product site then gains "All products" in
  its picker, search results from the other products (opening in their site),
  links to another product's structure, and an execution lineage that follows
  the runs of the other products, read from their state when the lineage
  reaches them;
- **the platform's own site at the root**: the same application, drawn from
  every product's snapshot merged (`nld/docs/platform_snapshot.py`).

**How the projects are loaded.** Every project is loaded once, in its own
execution context, with its own `.nld` folder — unless `NLD__CONFIG_FOLDER_PATH`
names one for all — and the process environment is restored after each one,
so two projects declaring the same connection are each read through their own.
Every project is loaded before any snapshot is built: the scheduling graphs of
the whole catalog are resolved per environment
(`resolve_catalog_scheduling_graphs`), and each snapshot is built with them, so
a task waiting for another product's task inherits its calendar
([§6](#6-schedules-dependency-rules-and-periods)).

**The root site.**

- **A product is a namespace.** Every namespace is prefixed with the name of
  the product declaring it (the product's root is its name), so the namespace
  scope selects one product, or one of its namespaces, and the product picker
  sets that scope. Ids are left as they are: the state, the links and the
  product sites use them.
- **One lineage** across products. An entity two products declare under one
  id is the first one's, in the catalog's order, which lists a product after
  the ones it reads.
- **Issues**: external references are dropped (every product is there); a
  product that could not be built is a `project_not_built` issue.
- **The overview** lists the products (asset counts, what each reads, a link
  to its own site) and shows the catalog folder's README.
- **The state is read, not merged on the server**: the page fetches each
  product's state where the product publishes it (`state_url`, API or
  `state.json`) and merges it — lists joined, available when one is,
  collected when the oldest was, a section not ok in one product not ok on
  the platform and named after it. The cockpit keeps one row per product. A
  slow or broken product costs its own rows only.
- The root loads every product's snapshot at once, so it is the heaviest
  page; the product sites load only `platform_index.js`.

**A table two products declare.** A catalog build joins a read to the flow
writing it in two cases, with no product, prefix or layer named in the code:

- a product **declares the table again** in a namespace of its own mapped to
  the same database and schema: two structures of one database, schema and
  name are one table, written by the flow writing the original;
- a product **reads the owner's id under a prefix**: the longest structure id
  of another product the reference ends with, at a namespace boundary, is the
  one read. A bare name is never matched.

Such a reference becomes an external reference instead of a broken one, and
its node links to the owner's page. These joins are made by catalog builds
only: `nld docs check --catalog` on one project matches ids exactly
([§4](#4-coverage-and-issues)).

**With state.** `catalog build --with-state` collects every project's live
state at build time, through each project's own connections, and writes it beside its
site (`state_source=file`), which the root reads product by product.
`nld docs catalog serve` builds the catalog with the `api` source and serves
it: one synchroniser reads every product's backends in turn, the root's Admin
page syncs one product or all of them, and the store defaults to
`output/nld-docs-state/catalog-<env>[-<profile>].duckdb`.

**What it reports**: per project, its structure and flow counts and the folder
it landed in; then, as warnings, the projects that could not be documented and
the projects that have no live state (for instance one that does not declare
the environment asked for), each with its error. The other projects build
regardless. The connection profile read is reported once per distinct environment
and profile.

**Opened from `file://`**, a browser refuses to `fetch` another product's
`state.json`: the cross-product lineage and the root's state then show the
reason instead of the runs. Serve the folder over HTTP to read them.

---

## 10. Code map

| Module | Responsibility |
|---|---|
| `nld/docs/snapshot_builder.py` | Builds the `ProjectSnapshot` from the loaded entities |
| `nld/docs/models.py` | The snapshot models, `DocsSiteConfig`, `DocsPlatformIndex`, `DocsCoverage`, `DocsIssue`, the schedule and next-run models, the `state_source` and issue-kind constants |
| `nld/docs/schedule_description.py` | Describes each schedule (calendar, cadence, rule, alignment), turns the scheduling findings into issues, and plans the next runs (`plan_next_runs`, `collect_next_runs`) |
| `nld/docs/documentation.py` | Resolves the markdown documenting the project and its assets |
| `nld/docs/source_index.py` | Indexes asset source files and finds the markdown sidecars |
| `nld/docs/lineage_builder.py` | Builds the lineage graph the UI draws |
| `nld/docs/catalog.py` | `CatalogSiteBuilder` (project loading, catalog scheduling graphs, cross-product joins, `platform_index.js`, the root site), `collect_catalog_structure_owners` |
| `nld/docs/platform_snapshot.py` | Merges the products' snapshots into the root site's snapshot |
| `nld/docs/site/site_builder.py` | Writes the site, the snapshot, the config, the state and the launcher |
| `nld/docs/site/assets/` | The buildless HTML/CSS/JS template (`app.js`, `cockpit.js`), shipped as package data |
| `nld/docs/server/docs_server.py` | The stdlib server, the read-only API and the Admin endpoints |
| `nld/docs/state/collector.py` | `LiveStateCollector` — reads the running system; the history defaults, outcome and SLA rules |
| `nld/docs/state/target.py` | `DocsStateTarget` — which environment and connection profile are read |
| `nld/docs/state/connectors.py` | `StateConnectorPool` — the read-only connectors of one collection |
| `nld/docs/state/models.py` | `DocsLiveState` and its per-section models |
| `nld/docs/state/sync.py` | `DocsStateSynchronizer` — the sync thread and the merge of runs |
| `nld/docs/state/store.py`, `nld/docs/state/duckdb_store.py` | The state store: in memory, or the DuckDB file |
| `nld/docs/state/errors.py` | Classifies a backend error into a section status and a short category |
| `nld/flow/execution/reader.py` | `ExecutionBackendReader` — the bulk, ranked, period-bounded read of the execution history |
| `nld/docs/task/docs_tasks.py` | The tasks behind the commands |
| `nld/cli/docs/` | `main_docs.py`, `catalog_docs.py`, `state_docs.py`, `params_docs.py` |
