---
name: guide-scheduling
description: >
  Architectural guide for the nld-core scheduling subsystem — the `environments`
  block in nld_project.yml (EnvironmentsConfig + `--env`/`NLD__ENVIRONMENT`
  resolution, and each environment's `scheduling.timezone`), the per-flow,
  per-environment `FlowTask` entity (schedule vs flow triggers, automatic
  lineage derivation adjusted by additional_predecessors/excluded_predecessors
  or fully overridden by predecessors, external/cross-product references, the
  dependency `rule` / `min_satisfied` / `alignment` of a flow trigger), the
  scheduling calendar nld derives (the portable cron subset, the
  daylight-saving rule, period keys, the calendar and derived cadence of every
  task), the declared `frequency` (intended execution cadence, checked against
  the derived cadence), the expected runs (`ExpectedRunPlanner`) and what a
  scheduler can express (`SchedulerSupport`, `find_unsupported_settings`), the
  period each execution serves (`period_key` / `scheduled_at`), the
  namespace-scoped scheduling policy (`namespaces.<ns>.scheduling`: the
  `max_attempts` retry budget, the `alerting` block that drives both nld's
  own alerts and the scheduler's, and the `read_builder_check` severity of
  the check that a task's predecessors build what its flow reads), the
  scheduling services, and the
  `nld scheduling` CLI (validate / deps / frequency / list / info / next /
  plan). Read when working on scheduling YAML under scheduling/, environment
  config, alerting, execution periods, or nld/scheduling/ code. For the
  cross-project catalogue see guide-project-catalog.
user-invocable: false
---

# Guide: Scheduling & Environments

Architectural reference for the nld-core scheduling subsystem — a **declarative,
environment-aware** spec for *which* flows run *when* and *in what order*. It is
implementation-agnostic: a platform (e.g. a Kestra generator) consumes this spec
to produce the actual scheduler config. nld-core determines when each flow is
expected to run (its calendar, in the environment's timezone); the scheduler
only triggers it, and nld records which period each execution serves.

## When to Use

Activate this guide when working on:
- `environments` in `nld_project.yml`, the `--env` flag, or `NLD__ENVIRONMENT`,
  and an environment's scheduling timezone
- `scheduling/` YAML definitions (`FlowTask` entities), including the
  dependency rule and alignment of a flow trigger
- `nld/scheduling/` code (models, calendar, resolver, graph, validator,
  planner, scheduler support, execution period, tasks)
- The `nld scheduling` CLI (validate / deps / frequency / list / info / next /
  plan)
- The period an execution records (`period_key`, `scheduled_at`) and
  `nld flow execute --period`
- Cross-project (`nld_project_catalog.yml`) dependency declarations
- The `scheduling` block of a namespace in `nld_project.yml` (retry budget,
  alerting) and how a flow execution raises an alert (`nld/flow/alerting/`)

## Environments

`nld_project.yml` accepts an optional `environments` block. An environment selects
a connection profile, may override project variables for that environment
only, and declares the timezone its crons are evaluated in.

```yaml
name: my_project
version: 1.0.0

environments:
  default: prd
  values:
    dev:
      connection_profile: dev
      variables:
        schema_name: opendata_dev
    prd:
      connection_profile: default
      scheduling:
        timezone: Europe/Paris   # IANA zone every cron of prd is evaluated in
```

Models (`nld/project/environment_config.py`):

- `EnvironmentConfig`: `connection_profile` (`str | None`), `scheduling`
  (`EnvironmentSchedulingConfig`), `variables` (`dict[str, str]`).
- `EnvironmentSchedulingConfig` (`extra="forbid"`, so a misspelt key fails
  the load instead of leaving a silent UTC calendar): `timezone`
  (`str | None`), an IANA name validated with `zoneinfo`.
- `EnvironmentsConfig`: `default` (`str | None`), `values`
  (`dict[str, EnvironmentConfig]`). `get_scheduling_timezone(env)` returns the
  declared zone, or None when the environment declares none or is not
  declared at all (a `FlowTask` may schedule an environment
  `nld_project.yml` does not list).

**The scheduling timezone** is the zone nld evaluates every cron of the
environment in — the zone the scheduler fires them in, so declare the same
one. Unset, crons are evaluated in UTC and `nld scheduling validate` warns
(`timezone_unset`). It drives the calendar of every task, the period keys,
the expected runs, the period each execution records and the docs Schedule
card (see the sections below).

**Active-environment precedence** (`resolve_name`):
`--env` flag → `NLD__ENVIRONMENT` variable → `environments.default`.
When environments are declared, the resolved name must be one of them
(otherwise `NldUnknownEnvironmentError`).

> `Project` also carries a free-form `properties` mapping (`dict[str, str]`)
> for platform metadata that the core model does not need to interpret.

## FlowTask entity

Built-in entity `scheduling` (`folder_name="scheduling"`,
`category="Scheduling"`), one file per scheduled flow under
`scheduling/<ns path>/<name>.yaml` — or
`<namespace folder>/scheduling/<sub path>/<name>.yaml` for a namespace stored
as a namespace folder. Defined in `nld/scheduling/models/scheduling.py`.

**Same-name tasks across namespaces.** Like structures and flows, a task name
may exist in several namespaces (`allow_same_name_across_namespaces`, see
`guide-entity-registry`): the convention of naming a task after its flow means
`sales.load_customer` and `marketing.load_customer` each get their own task, and
both are nodes of the scheduling graph. `get_flow_task_dict()` keys a
duplicated name by `<namespace>.<name>`, and `get_flow_task()` rejects an
ambiguous bare name with `AmbiguousEntityException`. A **bare** `flow` or local
predecessor reference (`load_customer`) is looked up in the declaring task's own
namespace first, then project-wide; qualified (`sales.load_customer`) and
root-anchored (`.load_customer`) references are taken as written. A bare name
that is still ambiguous fails with `NldSchedulingReferenceError` naming the
task and the candidates.

### `FlowTask(NldNamedBaseModel)`

| Field | Type | Purpose |
|-------|------|---------|
| `name` | `str` | Task name (inherited; file stem). |
| `flow` | `NldEntityReference[DataFlowDefinition]` | The scheduled flow — registry-resolved and validated. A bare name is looked up in the task's namespace first. |
| `params` | `dict[str, Any]` | Platform-specific knobs (data_sub_product, process_type, runner hints…). The core model never grows an attribute for these. |
| `environments` | `dict[str, EnvironmentScheduling]` | Per-environment scheduling, keyed by environment name. |
| `frequency` | `ExecutionFrequency \| None` | Intended execution cadence of the asset, used as the default across environments. See **Execution frequency** below. |
| `max_attempts` | `int \| None` (1–10) | Retry budget of this task alone, overriding the namespace-level one. See **Scheduling policy** below. |

Helpers: `for_environment(env)`, `is_active_in(env)` (present **and** `enabled`
**and** has a `trigger`), `merged_params(env)` (flow-level `params` overlaid with
the environment's `params`), `resolved_frequency(env)` (the env-level
`frequency`, falling back to the flow-level one).

### `EnvironmentScheduling`

| Field | Type | Purpose |
|-------|------|---------|
| `enabled` | `bool` (default `True`) | Whether the flow is scheduled in this env. |
| `trigger` | `Trigger \| None` | How it fires (see below). Absent ⇒ not scheduled. |
| `params` | `dict[str, Any]` | Env-level overrides of the flow-level `params`. |
| `frequency` | `ExecutionFrequency \| None` | Env-level override of the flow-level `frequency`. |

### Triggers (`nld/scheduling/models/trigger.py`)

A discriminated union on `kind`:

- **`ScheduleTrigger`** — `kind: schedule`, `cron: "<expr>"`. Time-based. The
  cron stays a string in the model; nld evaluates it on the portable subset
  (see **The scheduling calendar**), and `nld scheduling validate` fails on
  one outside it.
- **`FlowTrigger`** — `kind: flow`. Runs after upstream tasks reach a
  terminal state. Which of them it waits for and which of their runs count
  are its `rule`, `min_satisfied` and `alignment` (see **Dependency rules and
  alignment**). Two modes decide the upstream set, by whether `predecessors`
  is set:

  - **Additive mode** (`predecessors` empty) — the resolver derives the
    automatic lineage from the flow dependency graph, then unions in
    `get_all_predecessors()`:

    ```
    automatic lineage | get_all_predecessors()
    ```

  - **Override mode** (`predecessors` non-empty) — the flow dependency graph
    is **never consulted**, and the upstream set is exactly
    `get_all_predecessors()`. Use it when a task's upstream set should not
    track the flow's own dependencies.

  - `predecessors: list[FlowPrecondition]` — when non-empty, the **full
    override** of the automatic lineage (see above).
  - `additional_predecessors: list[FlowPrecondition]` — extra dependencies the
    flow-lineage derivation cannot see (an external/cross-product dependency,
    or a same-product one the flow graph doesn't express). Same shape as
    `FlowPrecondition` (`external`/`nld_project` supported).
  - `excluded_predecessors: list[FlowPrecondition]` — cancels a matching entry
    (same `name`/`external`/`nld_project`) out of
    `predecessors`/`additional_predecessors`. This is a **self-contained
    adjustment of this trigger's own explicit list** — it never reaches into
    the automatically derived lineage, so excluding something that was never
    added (or that only exists in the derived lineage) is a silent no-op, not
    an error. `external: true` is allowed here: it cancels a matching
    external addition.

  - `rule: all | any | at_least` (default `all`), `min_satisfied: int`
    (≥ 1; required with `at_least`, refused with any other rule — the model
    validator enforces both) and `alignment: same_period | previous_period |
    since_last_run` (default `same_period`). See **Dependency rules and
    alignment**.

  `FlowTrigger.get_all_predecessors()` does the actual combining:
  `predecessors + additional_predecessors`, minus anything matched out by
  `excluded_predecessors`. In additive mode the resolver rejects a
  `get_all_predecessors()` entry that duplicates the derived lineage
  (`NldSchedulingPredecessorError`) — a redundant no-op that is almost
  certainly a mistake. In override mode there is no derived lineage to
  collide with, so no such check applies.
  `get_effective_alignment(predecessor)` returns the predecessor's own
  `alignment`, else the trigger's.

### `FlowPrecondition`

Shape shared by `predecessors`, `additional_predecessors`, and
`excluded_predecessors`:

| Field | Type | Purpose |
|-------|------|---------|
| `name` | `NldEntityReference[FlowTask]` | The upstream **task** that must complete first (a task's trigger depends on another task's outcome). A bare local name is looked up in the declaring task's namespace first. |
| `external` | `bool` (default `False`) | When `False`, resolved against the local registry — a dangling predecessor is a load-time error. When `True`, the upstream lives in another data product; the reference is informational only, never resolved/validated locally. |
| `nld_project` | `str \| None` | For an external predecessor, the upstream **data product** (its nld project name); `name` is then the bare entity name. Only valid when `external: true` (validator enforces this). Consumers resolve `nld_project` to their platform's namespace. |
| `states` | `list[...]` | Terminal states that satisfy the precondition. Default `["SUCCESS", "WARNING"]` (`DEFAULT_PRECONDITION_STATES`), at least one. |
| `alignment` | `DependencyAlignment \| None` | Overrides the trigger's `alignment` for this predecessor alone. Ignored on an entry of `excluded_predecessors`. |

## Dependency rules and alignment

A flow trigger carries two independent settings (`nld/scheduling/models/dependency.py`).
Combined with each predecessor's `states`, they cover the usual trigger rules:

| `rule` | Waits for | With `states` | Usual name |
|--------|-----------|---------------|------------|
| `all` (default) | every effective predecessor | `SUCCESS`, `WARNING` (default) | all success |
| `all` | every effective predecessor | every final state | all done |
| `any` | the first of them | `SUCCESS`, `WARNING` | one success |
| `any` | the first of them | `FAILED` | one failed |
| `at_least` + `min_satisfied: n` | n of them | any | — |

The rule applies to the **effective predecessor list**: the declared
`predecessors`, or the derived lineage adjusted by `additional_predecessors`
and `excluded_predecessors`. Predecessors that are not scheduled in the
environment count in that list (they bound `min_satisfied`) although they
never run.

`alignment` (`DependencyAlignment`) says which run of each predecessor counts,
named in the **task's own calendar** (see below):

| `alignment` | The run of a predecessor a run of period K depends on |
|-------------|-------------------------------------------------------|
| `same_period` (default) | its run of period K |
| `previous_period` | its run of `calendar.previous_period_key(K)` |
| `since_last_run` | any of its runs completed since the task last ran, whatever its period — the only meaningful choice for a predecessor that runs on demand |

A predecessor's own `alignment` overrides the trigger's. A YAML that declares
none of these keys means `all` + `same_period`. The same predecessor declared
twice with different alignments raises `NldSchedulingPredecessorError` at
resolution; declared twice with the same alignment, it merges silently.
Limitation: two daily crons with different closed days share periods, so a key
may name a day the predecessor does not serve.

> **Scheduler translation.** These settings are nld-core's model; each
> scheduler generator decides what it can express (see **Expected runs and
> scheduler support**). The Kestra scheduling generator renders every flow
> trigger as Kestra's default `mode: ALL` with its default one-day window: it
> does not translate `any`, `at_least` / `min_satisfied`, nor any `alignment`,
> so a flow trigger scheduled through it waits for all its predecessors within
> that day whatever it declares. That window lines runs up by day, so
> `same_period` matches it only on a daily calendar. Keep `all` +
> `same_period` on a project that Kestra schedules; nld-core still uses the
> declared settings for the calendar, the expected runs, the execution
> period and the docs.

## Execution frequency

`frequency` (`nld/scheduling/models/frequency.py`) is the **intended execution
cadence** of a scheduled asset — first-class metadata, never read back from the
trigger. Two reasons it cannot be derived: a flow-triggered asset has no cron at
all, and a cron says when a run *fires*, not the cadence consumers are promised.
An asset that declares nothing is reported as undeclared, not given a guessed
cadence.

`ExecutionFrequency` values, from the most frequent to the least:
`continuous`, `hourly`, `intraday` (several runs a day, coarser than hourly),
`daily`, `weekly`, `monthly`, `quarterly`, `yearly`, plus `on_demand` — which
has no cadence at all and is therefore excluded from every comparison.

Declaration follows the `params` rule: flow-level `frequency` is the default,
an environment's `frequency` overrides it for that environment only
(`resolved_frequency(env)`). The resolved value lands on the scheduling graph
node, so it appears in `nld scheduling deps` (JSON `frequency` attribute and the
Mermaid node label).

The declared frequency is checked twice, both times as a warning:

- **Against the derived cadence** (`nld scheduling validate`,
  `cadence_below_declared`). nld derives the cadence each task actually runs
  at from its trigger (see **The scheduling calendar**) and warns when it is
  less frequent than the declared one: `intraday` declared on a daily cron,
  or a frequency declared by a task that will not run on its own in the
  environment (disabled, no trigger, waiting on an unscheduled predecessor).
  An `irregular` or `unknown` derived cadence, an undeclared frequency and a
  declared `on_demand` never compare. A scheduled task that declares no
  frequency gets `frequency_undeclared`.
- **Against the declared upstream** (`nld scheduling frequency`,
  `SchedulingFrequencyReporter`). A flow-triggered asset cannot deliver more
  often than the slowest thing it waits for, so the reporter compares the
  declared cadence against the **coarsest declared** frequency among the
  assets triggering it (walking further up when a direct trigger declares
  nothing), as if every rule were `all` — with `any`, it can flag a cadence
  that the derived cadence and `validate` accept. Declaring `hourly` behind a
  `daily` ingestion is flagged as inconsistent. Schedule-triggered assets
  have no upstream and are never flagged by this report; their cron is
  checked by `validate`.

Both checks are environment-scoped: the same declaration can be coherent in prd
and inconsistent in stg where the ingestion only runs weekly.

## The scheduling calendar

nld-core evaluates crons itself (`nld/scheduling/calendar/`), in the
environment's scheduling timezone, so it knows when each task is expected to
run and which period each run serves.

**The portable cron subset** (`parse_portable_cron`). Only what every
scheduler nld targets evaluates the same way: 5 fields made of lists, ranges
and steps (month and weekday names included), and the `@hourly`, `@daily`,
`@weekly`, `@monthly` and `@yearly` shortcuts, rewritten to 5 fields. Seconds
(6 fields), `L`, `W`, `#` and `?` are refused with `NldSchedulingCronError`
naming the cron (and the task). Ticks are iterated with cronsim. A cron outside
the subset never fails a project load: the resolver records the error on the
task's node, `nld scheduling validate` reports it as the error
`cron_not_portable`, and the task gets no calendar.

**Daylight saving** (`CronTickEvaluator`, the rule Kestra 2.1 applies — other
engines differ on these two days a year):

- *Spring gap* — a wall time that does not exist is shifted forward by the
  length of the gap: `30 2 * * *` in Europe/Paris runs at 03:30 on the last
  Sunday of March. A gap runs the cron once, at its first wall time
  (`*/15 2 * * *` runs once that day, at 03:00), and a shifted tick that lands
  on a regular one merges with it.
- *Autumn overlap* — a cron ticks at the first occurrence (earlier offset),
  and at the second one too when its next tick comes less than two hours
  later: `0 * * * *`, `*/15 * * * *` and `30 1,2,3 * * *` repeat, `0 */2 * * *`
  and `30 2 * * *` tick once.

Every comparison works on UTC instants.

**Period keys** (`ScheduleCalendar.period_key`). Each tick serves a period,
named with the period arithmetic of `nld.utils.period_calendar`
(`PeriodCalendar`, shared with `by_target_period`):

| Calendar cadence | Period key |
|------------------|------------|
| daily | the local date of the tick (`2026-12-10`) |
| weekly | the ISO week (`2026-W50`) |
| monthly | the month (`2026-12`) |
| hourly, intraday, irregular | the tick's local timestamp with its offset (`2026-10-25T02:00+01:00`; the offset keeps the two 02:00 of the autumn overlap apart) |

The time of day never changes a key: daily crons at 00:10 and 06:00 serve the
same days. `tick_of(key)`, `next_period_key` and `previous_period_key` skip the
closed periods of a calendar (the weekend of `0 6 * * 1-5`).

**The cadence of a cron** (`classify_cadence`, read from wall times, so
independent of the timezone): `hourly` (fires in every hour, closed days
allowed), `intraday` (more than once a day otherwise), `daily` (two years of
ticks show a smallest gap of one day, closed days allowed), `weekly` (every
gap is seven days), `monthly` (one tick in each calendar month), else
`irregular` (quarterly and yearly crons included). `ScheduleCadence` adds
`on_demand` (a task that will not run on its own) and `unknown` (an invalid
cron, a cycle, an external predecessor outside the loaded projects, an
`at_least` asking for more predecessors than the task has).

**The calendar and derived cadence of every task.** `SchedulingResolver`
gives each node of the `SchedulingGraph` a `calendar` (`ScheduleCalendar`: the
cron, the timezone and `source_task`, the schedule-triggered task the cron
comes from) and a `derived_cadence`:

- a schedule-triggered task gets its cron's calendar and cadence;
- a flow-triggered task gets the cadence its rule picks among its
  predecessors' (`combine_cadences`): sorted from the most to the least
  frequent — `hourly`, `intraday`, `daily`, `weekly`, `monthly`,
  `irregular`, `on_demand` — `all` takes the last, `any` the first,
  `at_least` the `min_satisfied`-th; no predecessor gives `on_demand`, an
  out-of-range `min_satisfied` gives `unknown`, and an `unknown` predecessor
  gives `unknown` unless enough are `on_demand` to decide. An unscheduled
  predecessor counts as `on_demand`;
- a flow-triggered task whose cadence is neither `on_demand` nor `unknown`
  **inherits** the calendar of its predecessors that run when they all share
  periods with the first of them in id order (`shares_periods_with`: the same
  timezone, and the same cron or the same daily, weekly or monthly cadence —
  two daily crons at 00:10 and 06:00 line up by day). That first calendar is
  inherited as is, so `source_task` names the root;
- a task that will not run on its own (disabled, no trigger, waiting on an
  unscheduled predecessor) is `on_demand`;
- an external predecessor is resolved through the other projects' graphs
  (`resolve_catalog_scheduling_graphs` over a project catalog, each project in
  its own timezone); a single project cannot see them, so it stays `unknown`
  there, and `unknown` never raises the cadence warning;
- in a cycle, the flow-triggered tasks stay `unknown`.

## Expected runs and scheduler support

**`ExpectedRunPlanner(graph, start, end)`** (`services/planner.py`) is pure and
needs no backend. It returns one `ExpectedRun` per tick of each task's calendar
in `[start, end)` — the ticks of its cron for a schedule-triggered task, of the
calendar it inherits for a flow-triggered one; a task without a calendar has
none. Each run carries `task`, `period_key`, `tick`, `rule`, `min_satisfied`
and its `dependencies` (`ExpectedRunDependency`: the predecessor `task`, the
`alignment`, the `period_key` it depends on — the same key for `same_period`,
the previous one for `previous_period`, none for `since_last_run` — and
`external`). An unscheduled predecessor has no run, so no run depends on it,
although it still counts in the rule. Runs are sorted by tick, a task after
the tasks that trigger it. Expected start times, durations and deadlines are
not part of an expected run.

**`SchedulerSupport`** (`services/scheduler_support.py`) is what a scheduler
generator declares it can express: its `name`, the `rules`, and the
`alignments` as `AlignmentSupport(alignment, calendar_cadences)`
(`calendar_cadences: None` meaning any calendar). `find_unsupported_settings(
graph, support)` returns every `UnsupportedSchedulingSetting` of a resolved
graph — one per (task, rule) and per (task, alignment), with the predecessors
concerned and the reason in words (`render_line()`), so a generator can report
by flow, before generating, what it would otherwise approximate. The cadence
compared with `calendar_cadences` is the task's calendar cadence, else its
derived cadence, and is not compared when `unknown` or `on_demand`. nld-core
ships no declaration: each generator owns its own. What Kestra 2.1 itself can
express:

```python
SchedulerSupport(
    name="kestra-2.1",
    rules=[DependencyRule.ALL, DependencyRule.ANY, DependencyRule.AT_LEAST],
    alignments=[
        AlignmentSupport(
            alignment=DependencyAlignment.SAME_PERIOD,
            calendar_cadences=[ScheduleCadence.DAILY],
        ),
    ],
)
```

`previous_period`, `since_last_run`, and `same_period` on a weekly or monthly
calendar are therefore unsupported there. The Kestra scheduling generator
declares no `SchedulerSupport` and renders every flow trigger as `mode: ALL`
(see **Dependency rules and alignment**).

## The period an execution serves

Every execution records the period it serves on its `FlowExecutionInfo`:
`period_key` (in the calendar of its task) and `scheduled_at` (the tick that
serves it). Both are None when no period applies; `scheduled_at` alone is None
when the period is known without a tick. `nld flow state execution
get-state | get-history | get-steps` show them (`how-to-get-execution-info`).

**Assigned automatically, never failing.** `DataFlowExecutor` sets the period
after building the task and before its state manager
(`ExecutionPeriodAssigner`, `flow/task/execution_period_assigner.py`), for
`nld flow execute` and `execute_data_flow()`; the deploy's view recreation and
reload, and the state compute, record none. The scheduling is the active
environment's (`NLD__ENVIRONMENT`, else the declared default), in its
scheduling timezone, resolved once per process. A project without any
FlowTask, a flow no active task schedules, or a task on demand records no
period silently; any other problem (no resolvable environment, several active
tasks scheduling the flow, an unreadable predecessor history) logs one warning
— `Execution period not determined, none recorded: <error>` — and the run goes
on. `ExecutionPeriodResolver` (`services/execution_period.py`) holds the rules,
each period tagged with its `ExecutionPeriodSource`:

- **`schedule`** — a schedule-triggered task serves the period of the latest
  tick of its cron at or before the start, with that tick: a run at 00:30 of a
  daily 02:00 cron serves the previous day.
- **`predecessors`** — a flow-triggered task takes the period from the runs
  its predecessors recorded, combined by its rule, in its *period reference*
  (its calendar, else its declared frequency). Only a predecessor that is
  local, aligned `same_period` or `previous_period`, and on the same effective
  primary state backend (same connection, profile and params) constrains the
  period — its history is then in the same tables. Its runs qualify when they
  recorded a period and ended in one of the edge's `states` (`SUCCESS` =
  `SUCCEEDED`, `WARNING` = `WARNING`, `FAILED` = `FAILED`); a
  `previous_period` key moves to the next period. `all` takes the latest key
  every readable constrained predecessor has, `any` the key of the most recent
  qualifying run, `at_least: n` the latest key that the readable predecessors
  having it plus all unconstrained ones bring to n (at least one readable
  predecessor having it). `since_last_run`, external and unreadable
  predecessors constrain nothing: they are satisfied for every period.
- **`calendar`** — with no readable constrained predecessor, or no key the
  rule accepts, the latest tick of its inherited calendar at or before the
  start.
- **`frequency`** — a task whose calendar is unknown (an external predecessor
  at run time, since a flow run resolves no catalog) keys its start with its
  declared `daily` (local date), `weekly` (ISO week) or `monthly` (month)
  frequency in the environment's timezone, with no tick. Other frequencies,
  and none, give no period. A chain crossing midnight gets the next day.
- **`forced`** — `nld flow execute --period` (see below).

A task whose derived cadence is `on_demand` gets no period.

**`nld flow execute --period`** backfills a period instead of the determined
one: a single canonical key for the task's reference (a date, `YYYY-Www`, or
`YYYY-MM`, or a tick's local time for an hourly calendar; a calendar key must
be a period the calendar serves), or `<from>..<to>`, every period of the range
in order, both ends included, closed periods skipped, stopping at the first
failure — a range only on a `by_target_period` flow. It serves any task with a
calendar or a declared `daily` / `weekly` / `monthly` frequency, whatever its
derived cadence, and is refused otherwise. `how-to-execute-a-flow` has the
option rules.

**`by_target_period` rolling.** A `rolling` window ends at the period the
execution serves: `scheduled_at`, else the first day of `period_key` taken as
a date in the flow's `period_timezone`, else the wall clock. A backfill rolls
the window the on-time run rolled (`guide-incremental`).

**Existing execution tables.** A SQL `_nld_execution_history` or
`_nld_execution_state` created before the two columns existed keeps working:
the backend reads each table's columns once per process and leaves out the
period fields it lacks, the run records no period and logs
`ExecutionPeriodColumnsMissing` (`EXEC-BACKEND-103`) once with the statements
that add them. The upgrade is optional and can run at any time: nullable
`ADD COLUMN`s, no table rebuild, no index; nld-core runs no DDL on these
tables at run time. The per-backend statements are in
`${CLAUDE_PLUGIN_ROOT}/docs/flow/backends/README.md` ("Execution period
columns"). Local and S3 files need nothing: an older file reads None.

## Scheduling policy: retries and alerting

A namespace's scheduled runs share a policy declared under the `namespaces`
block of `nld_project.yml` (`nld/scheduling/config/scheduling_config.py`):

```yaml
namespaces:
  .:                       # the root: every namespace inherits it
    scheduling:
      alerting:
        transports: [slack]             # the technologies, by transport name
        alert_on: [FAILED, WARNING]     # SchedulingExecutionState values
        slack:                          # each transport's own settings block
          channel: data-alerts
  "*.extraction":          # a wildcard level: every extraction sub-namespace
    scheduling:
      max_attempts: 2      # retry budget, first attempt included (1 = no retry)
```

`SchedulingPolicy` (`nld/scheduling/services/policy.py`) resolves both for a
task, with one asymmetry worth knowing: **`max_attempts` takes the nearest
declaring level** (a `FlowTask` may also override it directly), while
**`alerting` walks past levels that declare none** — so `"*.extraction"`
raising only its retry budget still inherits the root channel. Switching
alerting off is therefore explicit: `alerting: {enabled: false}` on the
nearer level. `nld scheduling info --name <task>` prints both values with the
declaring line.

`max_attempts` (integer 1–10, default 1) counts the first attempt: `1` means
no retry, `2` one retry. A `FlowTask`'s own `max_attempts` wins over every
namespace level; otherwise the nearest level carrying a `scheduling` block
decides, whatever it holds — a nearer level declaring only `alerting` gets
the default budget of 1.

`AlertingConfig` (`extra="forbid"`) types `enabled` (default true),
`transports` (the technologies by name, lower-cased, no repeats — required
when enabled, so a reader can tell exactly what a namespace alerts through),
`alert_on` (at least one `SchedulingExecutionState` — `SUCCESS`, `WARNING`,
`FAILED`, `KILLED`, `CANCELLED` — in any case, a typo failing at project load;
default `[FAILED]`) and `alert_after_consecutive_failures` (integer ≥ 1,
default 1; validated and shown by `nld scheduling info`, while nld's own
alerting does not read it). Each named transport may carry a block of its own
non-secret settings under its name (`slack.channel`, `telegram.chat_id`).
Transport names, and the settings keys of the built-in transports, are
validated against the transport registry when the project loads; the
settings of a transport added through `flow.additional_alert_transports`
are checked when a flow first builds it, so loading a project never imports
its Python code.

**One declaration, two alerting layers.** The same block drives:

- **nld itself** (`nld/flow/alerting/`): once `DataFlowTask.run` ends, the
  outcome is mapped on a level — a flow exception or a `blocking` quality
  violation is `FAILED` on a failed execution; an `error`-severity violation
  is `FAILED` too but the execution completes (the pipeline goes on); any
  other violation is `WARNING`. nld raises only these two levels. If the
  level is in `alert_on`, nld posts the alert itself through every declared
  transport this environment configures; the message names the flow, the
  environment, the project, the execution status and the violated checks or
  the error. Transports live in `nld/flow/alerting/transports/`: built-in
  `slack` (an incoming webhook, `NLD__ALERTING__SLACK__WEBHOOK_URL`; the
  `channel` setting is informational, the webhook decides where the message
  goes) and `telegram` (a bot, `NLD__ALERTING__TELEGRAM__BOT_TOKEN`, posting
  to `NLD__ALERTING__TELEGRAM__CHAT_ID` or, when that variable is unset, the
  `chat_id` setting). A platform adds one with a `FlowAlertTransport`
  subclass (`name`, `required_env_vars`, `optional_env_vars`,
  `settings_keys`, `from_environment`, `send`; a transport holding a secret
  returns it from the `secret_values` property and posts through
  `post_json(url, payload, timeout_seconds, display_url)`, which raises
  `FlowAlertDeliveryException` with the status or error class and the masked
  `display_url`, without cause or context, so no `requests` error quoting the
  secret URL reaches a log) declared under
  `flow.additional_alert_transports` (`name` + `transport_class`) in
  `nld_project.yml`; its class is imported on first lookup only. A declared
  transport whose required secret is not in the environment is skipped with
  a log line, and a misconfigured one (Telegram without a chat id) is skipped
  with a warning — never an error. The execution context owns a
  `FlowAlertingProvider` (`context.alerting_provider`, built when the project
  is initialised, replaceable with `set_alerting_provider`) that hands each
  flow the `FlowAlertingService` in force for its namespace; the task itself
  builds nothing. The transport-neutral runtime side comes from the
  scheduler as environment variables:
  `NLD__ALERTING__OUTCOME_LINE_TEMPLATE` (a `string.Template` with `$status`,
  `$alerted`, `$level`, printed once after the run so the scheduler can read
  the outcome back), `NLD__ALERTING__ATTEMPT` / `NLD__ALERTING__MAX_ATTEMPTS`
  (a failure is alerted on the last attempt only; earlier ones are retried),
  `NLD__ALERTING__EXECUTION_REFERENCE` (the scheduler's execution id, quoted
  in the message) and `NLD__ALERTING__EXECUTION_URL` (the run's page in the
  scheduler's UI, `http(s)` only: the message links the reference to it).
  The environment named in the message is `NLD__ENVIRONMENT`, or the
  project's resolved environment. Delivery problems are logged, never
  raised: alerting cannot fail a run. The logged reason has every
  transport's `secret_values` masked, custom transports included.
- **the scheduler**: a generator (nld-scheduling-generator for Kestra) reads
  `SchedulingPolicy.alerting()` to label each flow and to hand the pod the
  variables above — for each named transport, the variables its class
  declares, mapped to the platform's secret keys; the scheduler's own alert
  reacts to failures nld could not report (a pod that never started, an
  out-of-memory kill) and stays quiet when the outcome line says nld already
  alerted.

Run by hand with none of the variables set, nld neither posts nor prints
anything; the declaration only describes what scheduled runs do.

The same block sets how strictly `nld scheduling validate` checks that a
flow-triggered task waits for the builders of what its flow reads (the
`read_builder_not_predecessor` check, see **Services**):

```yaml
namespaces:
  "*.report":
    scheduling:
      read_builder_check: error   # warning (default) | error | off
```

`read_builder_check` walks past the levels that do not declare it, like
`alerting`: a `"*.extraction": {max_attempts: 2}` level does not reset an
`error` declared at the root. With no level declaring it, the check is a
warning.

## Services

In `nld/scheduling/services/`:

- **`SchedulingResolver`** — resolves each `FlowTrigger`'s upstream set: a
  non-empty `predecessors` is a full override (`get_all_predecessors()`
  alone, the flow graph is never consulted); otherwise the automatic lineage
  derived from the flow dependency graph, unioned with
  `get_all_predecessors()` (which already nets `predecessors` +
  `additional_predecessors` against `excluded_predecessors`). Raises
  `NldSchedulingPredecessorError` only when an additive-mode entry
  duplicates the derived lineage. Bare `flow` and predecessor references are
  resolved in the task's namespace first (see "Same-name tasks across
  namespaces"); lineage derivation matches structures by their reference as
  written, like `nld flow deps`, so same-name structures must be referenced
  qualified. Built with the environment's `timezone` (UTC when None) and
  optional `upstream_graphs` (the resolved graphs of other projects, keyed by
  nld project name), it then derives every node's calendar and cadence (see
  **The scheduling calendar**). A cron outside the portable subset is recorded
  on its node, never raised.
- **`SchedulingGraph`** — the environment's trigger graph. Each node carries its
  trigger kind, cron, resolved `frequency`, `calendar`, `derived_cadence` (or
  `cron_error`), the flow it schedules and, for a flow-triggered node, its
  `rule` and `min_satisfied` and the alignment of its unscheduled
  predecessors; each edge carries the predecessor's effective `alignment` and
  its `states`. Accessors: `get_calendar`, `get_derived_cadence`,
  `get_cron_error`, `get_rule`, `get_min_satisfied`,
  `get_predecessor_alignment`, `count_effective_predecessors` (edges in, local
  and external, plus the unscheduled predecessors).
- **`SchedulingValidator`** — `validate()` resolves the graph and raises
  `NldSchedulingCycleError` on a cycle; `collect_findings(graph)` then returns
  the `SchedulingValidationFinding`s (`check`, `entity`, `environment`,
  `message`, `severity`), sorted by entity then check
  (`SchedulingCheckName`):

  | Check | Severity | Raised when |
  |-------|----------|-------------|
  | `cron_not_portable` | error | a cron is outside the portable subset |
  | `min_satisfied_out_of_bounds` | error | an `at_least` rule asks for more predecessors than the task's effective predecessors |
  | `previous_period_without_calendar` | error | `previous_period` on a predecessor that is not scheduled or runs on demand (an `unknown` one raises nothing) |
  | `cadence_below_declared` | warning | the derived cadence is less frequent than the declared frequency, tasks declared for the environment that will not run there included |
  | `frequency_undeclared` | warning | a scheduled task declares no frequency |
  | `predecessors_calendar_mismatch` | warning | the `same_period` predecessors that have a calendar share no periods |
  | `read_builder_not_predecessor` | `read_builder_check` of the task's namespace: warning (default), error, or off | a flow-triggered task's flow reads a structure (one of the flow's `predecessors`) that a scheduled task builds, and that builder is neither the task, nor one of its predecessors, nor an ancestor of one: the flow may run before the object is built. The message names the builder to wait on, and the declared predecessors that run before it |
  | `timezone_unset` | warning | the environment has scheduled tasks and declares no scheduling timezone |

  `read_builder_not_predecessor` has known limits. A builder in another
  product is checked only when the validator is given the other products'
  graphs and writers (`upstream_graphs`, `upstream_writers`: `nld scheduling
  validate --catalog`). An external predecessor without `nld_project` is not
  matched, and a structure that no flow writes is skipped. Only membership
  is verified: with an `any` or `at_least` rule, the builder can be a
  predecessor and still not have run.

- **`SchedulingFrequencyReporter`** — builds a `SchedulingFrequencyReport`
  (`entries`, `undeclared_entries`, `inconsistent_entries`,
  `count_by_frequency()`); each `SchedulingFrequencyEntry` exposes the declared
  `frequency`, the `upstream_frequency` it is checked against, `is_declared` and
  `is_inconsistent`. It compares declarations only and does not read the
  calendars.
- **`ExpectedRunPlanner`**, **`SchedulerSupport`** /
  **`find_unsupported_settings`** and **`ExecutionPeriodResolver`** — see the
  sections above.
- **Rule wording** (`services/rule_wording.py`) — `describe_dependency_rule`
  ("after all 2 predecessors, same day", "after any of 3 predecessors, same
  day", "after at least 2 of 3 predecessors, same day", "after `x` of the
  previous day", one alignment per group when they differ),
  `describe_alignment`, `describe_calendar` (the cron in words with its
  timezone, "inherited from `<root>`" for a flow-triggered task, or why there
  is none) and `describe_cadence` ("derived: daily, declared: hourly").
- **`SchedulingPolicy`** — bound to one project's
  `scheduling_namespace_config`; resolves a task's retry budget
  (`max_attempts()`, `resolve_max_attempts()` = the value with its origin)
  and alerting (`alerting()` = the config in force or None,
  `resolve_alerting()` = the declaration with its origin) from the
  namespace-scoped `scheduling` block, see above. `alerting_for_namespace()`
  answers the same question for a namespace alone — the path a running flow,
  which has no task, takes.

## CLI

```
nld scheduling validate  --env <env> [--catalog <dir>]
nld scheduling deps      --env <env> [--format json|mermaid] [--task-name <t>]
                                     [--namespace <ns>] [--upstream] [--downstream]
                                     [--override-output-folder-path <dir>]
nld scheduling frequency --env <env> [--frequency <value>]
nld scheduling list      [--namespace <ns>] [--env <env>]
nld scheduling info      --name <task> [--namespace <ns>]
nld scheduling next      [--name <task> [--namespace <ns>]] [--count <n>] [--env <env>]
nld scheduling plan      --from <YYYY-MM-DD> --to <YYYY-MM-DD>
                         [--name <task> [--namespace <ns>]] [--format table|json]
                         [--env <env>]
```

- `validate` — resolves the environment's graph (a cycle or a dangling
  reference raises), then logs one line per finding of `collect_findings` in
  the environment's scheduling timezone: an error makes the command fail
  (`NldSchedulingValidationError`), a warning is only reported. The closing
  line counts the scheduled tasks and the warnings. Alone, it resolves one
  project: an external predecessor is `unknown` there and raises nothing,
  and a line says that external predecessors were not checked against what
  their flows read. `--catalog` names the folder holding
  `nld_project_catalog.yml`. The other catalogued products are then loaded,
  so external predecessors get their calendars, and
  `read_builder_not_predecessor` also checks builders in those products.
- `deps` — outputs the scheduling dependency graph for an environment, with the
  usual lineage filters. The graph file lands in a timestamped folder under
  `output/` unless `--override-output-folder-path` names the folder to write
  to — the standard file-output option shared with `nld flow deps` and other
  file-writing commands, so programmatic callers get a deterministic path
  instead of parsing stdout. The JSON nodes carry `calendar` (cron, timezone,
  `source_task`), `derived_cadence`, `rule` and `min_satisfied`; the edges
  `alignment`.
- `frequency` — reports every scheduled asset with its declared cadence, the
  cadence its triggers allow, and a status (`ok` / `undeclared` /
  `inconsistent`), plus a per-cadence breakdown. `--frequency` narrows the
  report to one cadence ("which assets are daily?").
- `list` — every scheduled task as a table (name, namespace, flow,
  frequency, effective max attempts, environments with their trigger kind),
  sorted by name then namespace so same-name tasks sit side by side.
  `--env` keeps only the tasks active in that environment ("what runs in
  prd?") and shows the environment's frequency.
- `info` — one scheduled task's declaration: its frequency, retry policy and
  alerting (each with the `nld_project.yml` line that decided it), params
  and per-environment triggers, with the alignment a predecessor overrides.
  For each environment the task lists it adds what nld derives: the `rule`
  line of a flow-triggered task in words ("after all 2 predecessors, same
  day"), the `calendar` line (the cron in words with its timezone,
  "inherited from `<root>`" for a flow-triggered task, or why there is none:
  on demand, unknown, an invalid cron, predecessors sharing no calendar) and
  the `cadence` line (derived next to declared, marked `⚠` when the task runs
  less often than it declares). A scheduling error elsewhere in the project
  shows as `calendar: unavailable: <error>` instead of hiding the
  declaration. A same-name task is designated by `--name sales.load_customer`
  or `--name load_customer --namespace sales`.
- `next` — the next `--count` (default 5) ticks after now, with the period
  each serves (columns Namespace, Task, Tick, Period), in the environment's
  scheduling timezone. Without `--name`, every schedule-triggered task (a cron
  error is logged and the task skipped); with `--name`, one task, a
  flow-triggered one showing the ticks of the calendar it inherits.
- `plan` — the expected runs from local midnight of `--from` to local
  midnight after `--to` (both days included) in the environment's scheduling
  timezone, UTC when unset: one row per run (Tick, Period, Task, Rule —
  `schedule`, `all`, `any` or `at_least n` — and Depends on, each dependency
  as `task[period]`, `task[since last run]` for `since_last_run`, suffixed
  `(external)` for another product's). Without `--name`, every scheduled
  task. `--format json`
  writes `{environment, timezone, from, to, runs}` to stdout and nothing else.
  A named task without a calendar gets a line saying why it has no run.

`validate`, `deps`, `frequency`, `next` and `plan` are environment-aware
(`--env`, same precedence as above), and they and `info` load the whole
project, since the trigger graph crosses namespaces (`info` resolves the graph
of each environment the task lists). `list` loads only the lineage of
`--namespace` when it is given.

## Examples

`scheduling/clh/business/dwh/flow_a.yaml` — flow-triggered in prd (automatic
lineage, adjusted), cron in stg:

```yaml
name: flow_a
flow: clh.business.dwh.flow_a
frequency: daily          # intended cadence, both environments
environments:
  prd:
    trigger:
      kind: flow
      additional_predecessors:
        - name: clh.business.dwh.flow_external_input
  stg:
    frequency: weekly     # staging refreshes less often
    trigger:
      kind: schedule
      cron: "0 2 * * 1"
```

`excluded_predecessors` cancels a matching entry back out — useful when an
environment- or template-level override needs to drop one addition without
re-declaring the rest:

```yaml
environments:
  prd:
    trigger:
      kind: flow
      additional_predecessors:
        - name: clh.business.dwh.flow_external_input
        - name: clh.business.dwh.flow_staging_probe
      excluded_predecessors:
        - name: clh.business.dwh.flow_staging_probe   # only relevant in stg
```

Disabled in one env, pure automatic derivation (no adjustments) in the other:

```yaml
name: flow_c
flow: clh.business.dwh.flow_c
params:
  data_sub_product: sirene
  process_type: refinement
environments:
  prd:
    trigger:
      kind: flow          # predecessors derived from the flow graph, unadjusted
  stg:
    enabled: false
```

```yaml
# an external predecessor lives in another data product — add it since the
# local flow graph cannot see across products
environments:
  stg:
    trigger:
      kind: flow
      additional_predecessors:
        - name: some_upstream_task
          external: true
          nld_project: clh_acquisition_opendata
```

`predecessors` fully replaces the automatic lineage — the flow dependency
graph is not consulted at all. Use it when the scheduled order must not track
the flow's own dependencies:

```yaml
environments:
  prd:
    trigger:
      kind: flow
      predecessors:            # the complete upstream set — the derived
        - name: clh.business.dwh.flow_b   # lineage is ignored entirely
```

A dependency rule and alignments: run once two of the three predecessors are
done, counting yesterday's run of `load_rates`. With a daily calendar,
`nld scheduling info` words it "after at least 2 of 3 predecessors: same day
for sales.load_customer, sales.load_orders; previous day for
sales.load_rates":

```yaml
environments:
  prd:
    trigger:
      kind: flow
      rule: at_least
      min_satisfied: 2
      predecessors:
        - name: load_customer
        - name: load_orders
        - name: load_rates
          alignment: previous_period
```

## Cross-project dependencies

An `external` precondition's `nld_project` names a project in the platform-level
**`NldProjectCatalog`** (`nld_project_catalog.yml`) — the cross-project DAG that
records every project and the predecessor links between them. The catalogue
expresses the dependency at the *project* grain; a `FlowPrecondition` with
`external: true` expresses the same dependency at the *flow* grain. See
**`guide-project-catalog`** for the full model and YAML.

`resolve_catalog_scheduling_graphs(projects, environment)`
(`nld/project/catalog_scheduling.py`) resolves every project of a catalog,
each after the projects its external predecessors name (depth first, in name
order) and in its own scheduling timezone, handing the resolved graphs to the
next resolver: an external node then gets the calendar and cadence of the
upstream task. A project in a cycle of projects sees the other side as
`unknown`; a project whose resolution raises `NldSchedulingError` is left out,
and its consumers see it as `unknown`. The `nld scheduling` commands and a flow
run resolve one project only; a catalog build of the docs
(`guide-project-docs`) resolves the whole catalog.

## Relationship to other entities & layers

- **Flows** (`guide-flows`, `how-to-trace-flow-lineage`) provide the dependency
  graph the resolver derives predecessors from.
- **Connections** (`guide-connections`) — an environment selects a
  `connection_profile`.
- **Execution state** (`how-to-get-execution-info`) — each execution records
  the period it serves; `how-to-execute-a-flow` covers `--period`.
- **Incremental** (`guide-incremental`) — a `by_target_period` rolling window
  ends at the period the execution serves.
- **Docs** (`guide-project-docs`) — a flow's Schedule card, the rule badges
  and cadence chips on the graphs, and the Period column of its runs come
  from this subsystem.
- This entity is the *spec*; platform-specific scheduler config (e.g. Kestra
  workflows) is **generated** from it — it is not the scheduler itself.
