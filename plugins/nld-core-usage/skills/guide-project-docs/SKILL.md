---
name: guide-project-docs
description: >
  Architectural guide for the nld-core `nld docs` command group — the local
  back + front UI and execution cockpit of a whole nld project or platform.
  Covers the repository-only `ProjectSnapshot` (schema 1.8, `display_name`,
  each flow's resolved schedule and next runs), documentation read from
  `<entity>.md` / `_namespace.md` / the project README, coverage and issue
  gating with `nld docs check` (broken references fail, `scheduling` findings
  are warnings), the buildless generated site and its pages (Cockpit, Longest
  runs, the Schedule card, the execution lineage and lineage graphs with rule
  badges and cadence chips, the Period of each run, Admin), the read-only
  live-state collector (environment and connection profile, 1000 runs per flow
  over 90 days, run outcomes, flow health, SLA, freshness), the server that
  syncs that state into a DuckDB store with its Admin endpoints, the
  `none`/`file`/`api` state sources, and catalog builds and `catalog serve`
  (the platform's merged root site, cross-product joins and calendars). Read
  when working on `nld/docs/`, `nld/cli/docs/`, or publishing a project's
  documentation.
user-invocable: false
---

# Guide: Project Documentation UI (`nld docs`)

`nld docs` turns an nld project into a web application — generated, served
and deployed locally — showing every namespace, structure, field, flow,
template, standard, owner, term and lineage edge the repository declares,
with the schedule nld derives for each flow, optionally overlaid with the
live state of the running system: an execution cockpit for one project, or
for a whole platform.

Two properties shape everything:

- **The document is built from the repository alone** — no database is
  contacted, so it can be produced in CI, diffed between commits, and read
  offline.
- **The live state is a separate, best-effort, read-only layer** — every
  section degrades to "unavailable" with its reason, so the project view
  always works with no environment at all, and reading the state never
  writes to the system it reads.

## When to Use

Activate this guide when the agent is working on:
- `nld/docs/` (snapshot, documentation resolution, schedule description,
  site builder and its pages, server, state collector, store and
  synchroniser, catalog and platform site) or `nld/cli/docs/`
- Any `nld docs` command: `build`, `deploy`, `serve`, `check`,
  `state build`, `catalog build`, `catalog serve`
- Documenting assets with markdown sidecars (`<entity>.md`,
  `_namespace.md`, the project `README.md`)
- Gating CI on documentation coverage or broken cross-references
- Reading what ran, failed or is late for an environment, or how long runs
  take, in the cockpit
- Reading a flow's schedule, its dependency rule, its next runs and the
  period of its runs in the UI
- Publishing a project's (or a platform's) documentation, and deciding how
  the published page reaches its live state

## Document Resolution

The full architectural reference is at
`${CLAUDE_PLUGIN_ROOT}/docs/project-docs/project-docs-design.md`.

### Key Sections

| Task | Section |
|------|---------|
| The commands and every option | "1. CLI" |
| What the snapshot holds, `display_name`, and diffing two builds | "2. The snapshot (`ProjectSnapshot`)" |
| Which markdown file documents what | "3. Where documentation comes from" |
| Coverage, issue kinds and levels, what `check` fails on | "4. Coverage and issues" |
| The generated files, the pages, the execution lineage and the lineage graph | "5. The generated site and its pages" |
| The Schedule card, next runs, rule and alignment badges, cadence chips, the Period column | "6. Schedules, dependency rules and periods" |
| Environment and profile, read-only reads, history defaults, outcomes, health, SLA, freshness | "7. The live state" |
| `/api/*` and the Admin endpoints, the store and the synchroniser, `none` / `file` / `api` | "8. How the page reaches its state" |
| One site per catalogued project, the platform root site, cross-product joins and calendars, `catalog serve` | "9. Platform catalog builds" |
| Module responsibilities | "10. Code map" |

## Working Rules

- **Documentation is filesystem-driven.** To document an asset, add
  `<entity>.md` next to it — nothing is declared in the YAML. A namespace
  takes `_namespace.md`, the project takes `README.md` (or `PROJECT.md`).
- **Name the catalog when the project reads another one.** `--catalog`
  turns a cross-project reference from a `broken_reference` **error** into
  an `external_reference`; without it, a refined layer reading its
  acquisition layer reports a page of false alarms. The single-project check
  matches structure ids exactly; only a catalog build joins a table declared
  again in another product or an owner id read under a prefix.
- **`check` is the documentation gate, not the scheduling gate.** It exits 1
  on a broken reference and under `--min-coverage`. Scheduling findings are
  `scheduling` issues, always warnings; gate the scheduling with
  `nld scheduling validate`.
- **Sensitive audit values are masked.** The snapshot masks the audited
  columns of structures with `sensitive` fields, hides the audit's Source
  when the committed YAML holds sensitive values, and masks every column of
  an audit whose structure cannot be resolved. Fields carry the lock marker.
  The sidecar `<audit>.md` is free text and is published unmasked: never quote
  a sensitive value in it.
- **Diff `content_json()`, not the snapshot.** `meta` carries
  `generated_at` and the next runs, so it changes on every run.
- **Name the environment you mean, and check the profile.** The state is
  read for `--env` (else `NLD__ENVIRONMENT`; the declared default is not
  used), through `--profile-name`, else the environment's
  `connection_profile`, else the default profile — with a warning. A
  connection that lacks the profile is reported unavailable, never read
  through another one.
- **Pages read a store, not the backends.** `serve` syncs the state into a
  DuckDB store (`nld-core[duckdb]`; in memory otherwise) at start when it is
  empty, from the Admin page, and on the automatic schedule, which is off
  until switched on (Admin page or `--sync-interval`). Two servers cannot
  share one store file: give each its own `--state-store`.
- **Calendars across products resolve only in a catalog build.** A
  single-project site shows a task waiting for another product's task as
  `unknown`; `nld docs catalog build` / `catalog serve` resolve them.
- **The rule badges are nld-core's reading.** They show what nld-core
  resolves for a flow trigger, not what a scheduler runs. A generator can
  report what its scheduler cannot express through
  `find_unsupported_settings` (`guide-scheduling`); the docs do not, and the
  Kestra scheduling generator declares no support yet.
- **Keep `serve` on loopback.** Binding `--host` elsewhere with the state
  layer on exposes the live-state API and the Admin endpoints that start a
  sync; their header guard stops cross-site requests, it is not
  authentication. Use `--no-state` or a loopback address on a shared
  network. The command warns, it does not refuse.
- **A published site uses `state build` (or `catalog build --with-state`),
  not the API.** It has no endpoint to call: collect the state into
  `state.json` from a scheduled job and the site stays static. The state is
  then only as fresh as the job, and it carries up to 90 days of recorded
  errors — publish it behind the same access control as the logs.
- **Do not add a dependency for the front-end.** The template is buildless
  HTML/CSS/JS with no build step and no CDN (`app.js`, `cockpit.js`); that
  is a property to preserve. The store's DuckDB is an optional server-side
  extra.

## Cross-References

- `guide-project` — the `Project` container and `nld_project.yml` the
  snapshot reads (`display_name`, `environments.values.<env>
  .connection_profile` and `.scheduling.timezone`).
- `guide-entity-registry` — the entity types and loading the snapshot walks.
- `guide-project-catalog` — `nld_project_catalog.yml`, which
  `nld docs catalog build` and `catalog serve` read.
- `guide-scheduling` — the calendar, derived cadence, dependency rule,
  alignment and expected runs the Schedule card and the graph marks show,
  the validation findings that become `scheduling` issues, and the declared
  `frequency` the SLA compares a flow's last success against.
- `guide-deployment` — the deployment metadata the state layer diffs the
  repository against.
- `how-to-get-execution-info` — the same execution state, the period of each
  run included, read from the shell instead of the UI.
