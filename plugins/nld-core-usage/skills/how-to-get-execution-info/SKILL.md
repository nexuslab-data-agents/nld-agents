---
name: how-to-get-execution-info
description: >
  Inspect the persisted execution state of an `nld` flow from the
  shell using the `nld flow state execution` subcommand group. Use when
  the user asks "did this flow run?", "when did it last succeed?", "why
  did it fail?", "which period did this run serve?", or wants the
  step-by-step breakdown of a specific execution. Covers `get-state` (latest header), `get-history` (newest
  first, optionally limited), and `get-steps` (per-execution step list,
  selected via `--latest` or `--flow-uid`). Commands render a concise
  text summary to stdout by default; pass `--format json` for the full
  machine-readable payload, or `--output` to write JSON to a file.
user-invocable: true
---

# How to Get Execution Info for a Flow

**Classification**: Atomic Skill | Flow State Inspection

---

## Definition

- **What**: Read the persisted execution state of a flow (header, full
  history, step detail) via the `nld flow state execution` subcommand
  group.
- **When**: The user asks about a flow's last run, its history, the
  status of a specific execution, or why a step failed. Also use as a
  troubleshooting first step before diving into raw SQL.
- **Why**: These commands resolve the flow definition, target the
  **primary** state backend connector automatically, and emit
  schema-stable JSON. Reaching for raw SQL works as a fallback but
  bypasses the namespace + connector resolution the CLI does for you.

For the underlying state model (`FlowExecutionInfo`,
`FlowExecutionState`, `FlowExecutionHistory`, dual state backend
semantics), see the `guide-flows` and `guide-incremental` skills.

---

## Prerequisites

- Run from a directory with `nld_project.yml`.
- The flow must have a `state_backend_connector` configured (either
  inline on the flow YAML, or via the namespace-level default in
  `namespaces.<ns>.flow.default_state_backend_connector` of
  `nld_project.yml`). If neither is set, the CLI raises a clear
  RuntimeError.
- The execution-side read accessors (`get_latest_execution_info`,
  `get_execution_history`) are implemented on the base
  `ExecutionBackendStateManager`: they read the execution header via
  `retrieve_latest_execution_state` and populate
  `FlowExecutionInfo.steps` through an abstract
  `_get_steps_for(flow_uid)` hook that every backend implements. Every
  backend that supports writes therefore supports execution reads —
  headers and step lists alike: PostgreSQL, BigQuery, Snowflake,
  DuckDB, SQLite, S3 blob storage, and the local file backend. Row-based
  backends implement `_get_steps_for` against their
  `_nld_execution_step_history` table; blob and local backends resolve
  inline steps from the loaded execution payloads.
- The resolver lazy-loads state-backend connectors from
  `connection_configs`, so the CLI works even when the executor has
  not yet loaded the connector for a regular run.

---

## The commands

```
nld flow state execution get-state    --name <flow> [--namespace <ns>]
                                      [--format text|json]
                                      [--output] [--override-output-folder-path <dir>]

nld flow state execution get-history  --name <flow> [--namespace <ns>]
                                      [--limit <N>]
                                      [--format text|json]
                                      [--output] [--override-output-folder-path <dir>]

nld flow state execution get-steps    --name <flow> [--namespace <ns>]
                                      (--flow-uid <UID> | --latest)
                                      [--format text|json]
                                      [--output] [--override-output-folder-path <dir>]
```

### Common flags

| Flag | Purpose |
|------|---------|
| `--name <flow>` | Flow name (required). |
| `--namespace <ns>` | Namespace of the flow. Optional — the registry resolves it from the project layout when omitted. **Use this to read historical rows persisted under a previous namespace if the flow was relocated.** |
| `--profile-name <profile>` | Optional. Select the credential profile of the state backend connection to read from. |
| `--format text\|json` | Stdout rendering. `text` (default) prints a concise human-friendly summary; `json` prints the full machine-readable payload. |
| `--output` | Boolean flag. Write JSON to a fixed file under `output/<timestamp>/`. File output is always JSON, independent of `--format`. |
| `--override-output-folder-path <dir>` | Write into `<dir>` instead of the timestamped folder; implies `--output`. |

### Per-command flags

| Command | Flag | Purpose |
|---------|------|---------|
| `get-history` | `--limit <N>` | Cap to the most recent N executions. Default: no limit. |
| `get-steps` | `--flow-uid <UID>` | Steps for a specific execution. Mutually exclusive with `--latest`. |
| `get-steps` | `--latest` | Steps for the most recent execution. Mutually exclusive with `--flow-uid`. |

The `get-steps` selector is a true mutually-exclusive group: passing
neither flag, or both, raises a Click `UsageError` before any backend
call.

### Output shapes

Under `--format json` (and in every `--output` file), the payloads are:

| Command | Payload |
|---------|---------|
| `get-state` | `FlowExecutionInfo` header (no `steps`). `{}` when no execution exists. |
| `get-history` | `{"executions": [...]}` — each entry includes its `steps`, newest first. |
| `get-steps` | `[FlowStepExecutionInfo, ...]`. `[]` when the UID is unknown or no execution exists. |

`null` fields are stripped from every payload (`exclude_none=True`), so
`period_key` (the period the execution served, e.g. `2026-12-13`, `2026-W50`)
and `scheduled_at` (the tick that served it) appear only when the run
recorded them.

Under the default `--format text`, the same data is rendered as a
concise summary suitable for terminal reading. `get-state` and the
execution overview of `get-steps` add a `Period` line when the run
recorded one (`2026-12-13, scheduled at 2026-12-13T02:00:00+01:00`, or the
key alone when it has no tick); `get-history` has a `period` column,
dropped when none of the listed executions recorded one. `get-steps` opens with an
execution overview block (flow UID, status, strategy, start/end, duration,
rows, error) and then lists the steps in a table whose `rows`, `files`,
`check` (data quality verdict: `PASS|WARN|FAIL|SKIP` with violations,
observed and expected values) and `error` columns appear only when a step
carries a value. Pipe with `--format json` when feeding the output to `jq`
or another consumer.

### The period an execution served

`nld flow execute` records on each execution the period of its scheduling it
served (`guide-scheduling` → "The period an execution serves"): the latest
tick of its cron, the periods its predecessors recorded, the calendar it
inherits, its declared frequency, or the `--period` it was run with
(`how-to-execute-a-flow`). A retry at 00:20 of a flow on a daily 02:00 cron
shows the previous day; a backfill shows the period it replayed, not the day
it ran.
No period is recorded for a flow no active `FlowTask` schedules, a task on
demand, a deploy's view recreation or reload, or the state compute.

---

## Recipes

### 1. Was this flow's last run successful?

```
nld flow state execution get-state --name daily_sales_refresh
```

Inspect `execution_status` (`SUCCEEDED` / `FAILED` /
`SUCCEEDED_WITH_WARNING`), `started_at`, `ended_at`, and
`execution_error`. Empty `{}` means the flow has never been recorded.

### 2. Show the last 10 executions

```
nld flow state execution get-history --name daily_sales_refresh --limit 10
```

Useful for trend questions: "is this flow flaky?", "how often did it
backfill?", "which day did each run serve?", or for surfacing the
`flow_uid` of an old failed run.

### 3. Find the first failure in recent history

```
nld flow state execution get-history --name daily_sales_refresh --limit 50 --format json \
  | jq '.executions[] | select(.execution_status == "FAILED") | {flow_uid, started_at, execution_error}'
```

Pass `--format json` whenever piping into `jq` — without it stdout is
the text summary, not the machine payload.

### 4. Step-by-step breakdown of the latest run

```
nld flow state execution get-steps --name daily_sales_refresh --latest
```

Returns the ordered step list with `step_name`, `started_at`,
`duration_seconds`, `step_status`, `step_error`, `query`,
`source_entries_in_*`, `target_entries_*_in_*`, `metadata`,
`custom_kpis`. Use this when a flow ran but a specific step misbehaved.

### 5. Re-investigate a specific historical execution

Once you have a UID from step 3:

```
nld flow state execution get-steps --name daily_sales_refresh \
  --flow-uid 0654d17d-6a47-473e-92a2-999d8edd6705
```

### 6. Capture for downstream analysis

```
nld flow state execution get-history --name daily_sales_refresh --limit 100 \
  --override-output-folder-path ./out
```

Writes `flow_state_execution_get_history.json` into `./out/`. Prefer
this over redirecting stdout when composing with other commands — the
CLI prints a log line about the destination, which would otherwise
pollute a redirected file.

### 7. Flow was relocated; old rows live under a previous namespace

```
nld flow state execution get-history --name wttj_companies_extraction \
  --namespace source_web_hr
```

The registry resolves the flow at its new location (e.g.
`wttj.extraction`), but rows written before the move carry the old
`flow_namespace`. Pass `--namespace` to read the historical rows
directly.

---

## Backend-specific access

The CLI is the canonical reader, but knowing the underlying tables
helps when the CLI is unavailable or when you need joins beyond what
the JSON exposes.

### PostgreSQL (fully supported)

Tables live under the connection's configured schema (or `public`
when no schema is set):

| Table | Holds |
|-------|-------|
| `_nld_execution_state` | One row per `(flow_namespace, flow_name)` — the latest execution. Source for `get-state`. |
| `_nld_execution_history` | One row per execution. Source for `get-history`. |
| `_nld_execution_step_history` | One row per (execution, step). Joined back into `get-state` and `get-history` via `flow_uid`. |

`_nld_execution_state` and `_nld_execution_history` carry the period
columns `period_key` and `scheduled_at` when the table has them. A table
created before them keeps working on every SQL backend: the backend leaves
the missing columns out of its reads and writes, the run records no period
and logs `ExecutionPeriodColumnsMissing` (`EXEC-BACKEND-103`) once, quoting
the `ALTER TABLE … ADD COLUMN` statements that add them. Running them is
optional and safe at any time (nullable columns, no rebuild, no index); the
per-backend statements are in
`${CLAUDE_PLUGIN_ROOT}/docs/flow/backends/README.md` ("Execution period
columns").

Read-only SQL fallback:

```sql
select *
from _nld_execution_history
where flow_namespace = 'source.raw'
  and flow_name = 'daily_sales_refresh'
order by started_at desc
limit 10;
```

### S3 blob storage (fully supported for execution reads)

The S3 backend implements `get_latest_execution_info` and
`get_execution_history`, so `get-state` and `get-history` work directly
against an S3 state backend (and via the dual-state primary when an S3
backend is declared as primary). State lives as JSON artifacts under
the backend's `s3_root_path`, derived from the flow's `S3Structure`
target by `determine_parameters_for_flow_definition` (composed
`s3_root_prefix` + `s3_folder_path`):

- per-execution info: `<s3_root_path>/state/execution_info/<flow_uid>.json`
- consolidated history: `<s3_root_path>/state/execution_history.json`

`get-steps` is served from the same `FlowExecutionInfo` payload, so the
step list is available too. The period fields are part of the payload; a
file written before they existed reads them as None.

### BigQuery / Snowflake / DuckDB / SQLite

The CLI reads from these row-based backends via the shared
`get_latest_execution_info` / `get_execution_history` implementations
on `ExecutionBackendStateManager`, which select the latest header from
`_nld_execution_state` / `_nld_execution_history` and attach steps via
each backend's `_get_steps_for(flow_uid)` — a query against
`_nld_execution_step_history`. `get-state`, `get-history`, and
`get-steps` return populated step lists on all four backends.

For ad-hoc analysis, the same tables are reachable via each
connector's native CLI (`bq query`, `snowsql`, `duckdb`, `sqlite3` — on
SQLite every table lives in the database file's `main` schema).

### Local file backend

The local filesystem backend serves execution reads through the same
default read accessors. State lives as JSON or Parquet artifacts on
the connector's root path under the `state/` layout shared with S3:
per-execution info under `state/execution_info/<flow_uid>.json` and
consolidated history at `state/execution_history.json`.

---

## Dual state backend

When `state_backend_connector` declares both `primary` and `secondary`
(see `guide-flows` §8.3), **all reads target the `primary` only**. The
`secondary` backend is a write-only mirror of per-run artifacts —
asking it for history would miss the consolidated history file, which
is primary-only by design.

If a flow is configured with a secondary and you specifically want to
inspect what landed there, use that connector's own CLI (psql / bq /
duckdb / s3 ls) against the documented table or path layout.

---

## Guidelines for agents

- **Start with the CLI**, not raw SQL. The CLI handles namespace
  resolution, the dual-state primary selection, and the step-history
  join for you.
- **Don't run `get-history` without `--limit`** on a long-lived flow
  unless you actually need the full history — payloads can be megabytes.
- **`get-steps` without `--latest` or `--flow-uid` is a usage error**;
  pick one. Use `get-history` first to find a UID, then drill into
  `get-steps --flow-uid`.
- **Empty `{}` from `get-state` is a signal**, not a failure: the flow
  has no recorded execution under the current `(namespace, name)`. If
  you expected rows, check whether the flow was relocated and re-run
  with `--namespace <previous>`.
- **`--output` writes a deterministic file name**
  (`flow_state_execution_get_state.json`,
  `flow_state_execution_get_history.json`,
  `flow_state_execution_get_steps.json`). Use
  `--override-output-folder-path` to control the directory; the file
  name itself is fixed.

---

## Cross-references

- Architectural reference: `guide-flows` (`FlowExecutionInfo` /
  `FlowExecutionState` / `FlowExecutionHistory`, save vs read paths,
  step tracking decorator).
- For the dual state backend semantics (which writes mirror to
  secondary, which stay primary-only): `guide-incremental` §4.4 "Dual
  State Backend".
- For incremental processing state (separate from execution state):
  `how-to-get-incremental-info`.
