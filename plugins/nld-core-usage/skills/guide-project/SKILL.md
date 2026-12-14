---
name: guide-project
description: >
  Architectural guide for the nld-core project & execution-context layer — the
  Project container (nld_project.yml, entity_path, environments with their
  scheduling timezone, properties, the flow block and the namespace-scoped
  namespaces block), TaskRequest,
  NldExecutionContext (contextvars, load_entities, connectors), StandardTask,
  and the complete task→entity access chain. Read when working on Project
  loading, the execution context, task wiring, or nld_project.yml shape.
user-invocable: false
---

# Guide: Project & Execution Context

Architectural reference for how a running task consumes entities — the context
classes and the `Project` container that owns the entity registry.

This is one of four guides covering the base layer:

- `guide-base-model` — the core Pydantic classes.
- `guide-entity-registry` — entity definitions, providers, registry, loading.
- **`guide-project`** (this) — execution context, `Project`, task entity consumption.
- `guide-project-catalog` — the multi-project `NldProjectCatalog`.

## When to Use

Activate this guide when the agent is working on:
- `Project` loading or the `nld_project.yml` shape (`entity_path`, `environments` and each environment's `scheduling.timezone`, `properties`, `flow`, `namespaces`, `additional_entity_paths`)
- Namespace-scoped structure/flow/scheduling settings, or the wildcard namespace keys that resolve them
- Namespace folders (`namespaces.<ns>.folder: true`) and `project.entity_layout`
- Namespace deploy units and groups (`namespaces.<ns>.deploy`)
- Entity roots shipped outside the project (`additional_entity_paths`, `pkg://`)
- `NldExecutionContext`, `TaskRequest`, or `contextvars`-based context access
- `StandardTask` and how tasks pick up the active context
- What a command logs when it starts (execution name, uuid, parameter values,
  secret masking) or fails (the full exception chain)
- `load_entities()` / `init_project()` / connector loading from the context
- The task → registry → entity access chain

## Document Resolution

The full architectural reference is at
`${CLAUDE_PLUGIN_ROOT}/docs/nld-base/project-design.md`.

### Key Sections

| Task | Section |
|------|---------|
| How a task reaches entities | "1. Entity Access Chain" |
| Task input parameters | "2. TaskRequest" |
| Execution context | "3. NldExecutionContext" |
| Project container + nld_project.yml | "4. Project" |
| `flow` and `namespaces` blocks, namespace resolution | "4. Project" → "The `namespaces` block" |
| Retry budget and alerting (`scheduling` facet) | "4. Project" → "The `scheduling` facet: retries and alerting" |
| Standard task base class | "5. StandardTask" |
| What a command logs at start and on failure (parameters, masking, exception chain) | "5b. What every command logs" |
| End-to-end worked example | "6. Complete Entity Access Chain" |

## Cross-References

- `how-to-set-up-a-project` — the procedure to initialize a project or audit
  an existing one's configuration, key by key.
- `guide-entity-registry` — the registry the project owns and how loading works
  (including selective loading via `load_entities`).
- `guide-project-catalog` — when a platform is several projects.
- `guide-scheduling` — the `environments` block on `nld_project.yml`, the
  scheduling timezone and the calendar nld derives from it.
- `guide-connections` — connectors loaded on demand from the context.
