---
name: guide-data-layers
description: >
  NLD data layers and the processes between them — landing, raw (JSON staging,
  flattening, deduplication), refinement (typed columns, semantic naming),
  business/Gold (joins, business rules), and consumer/Platinum (datamarts,
  BI-ready tables). Covers layer responsibilities, input/output conventions, and
  flow patterns.
user-invocable: false
---

# Guide: Data Layers

Reference for the NLD data layers — the pipeline from the landing zone to
consumer-ready tables.

## When to Use

Activate this guide when the agent is:
- Creating or modifying flows that move data between layers
- Designing the flows of a new source or dataset
- Naming the process that moves data between two layers
- Working with raw JSON staging (`raw_json_*`) or flattening flows
- Creating refined structures from raw data
- Building business or consumer layer tables/views
- Understanding the data pipeline topology

## Documentation

| Document | Path |
|----------|------|
| Raw layer | `${CLAUDE_PLUGIN_ROOT}/docs/data-layers/raw.md` |
| Refinement layer | `${CLAUDE_PLUGIN_ROOT}/docs/data-layers/refinement.md` |
| Business layer (Gold) | `${CLAUDE_PLUGIN_ROOT}/docs/data-layers/business.md` |
| Consumer layer (Platinum) | `${CLAUDE_PLUGIN_ROOT}/docs/data-layers/consumer.md` |

### Layer Overview

```
S3 Landing Zone
  ↓ ingestion (DLT)
raw_json_*          (jsonb staging)
  ↓ flatten (SQL flow)
raw_*               (flat typed columns)
  ↓ v_raw_*_latest  (deduplicated view)
refined_*           (clean, semantic naming)
  ↓
r_* / f_* / m_*     (Gold — joins, business rules)
  ↓
dim_* / dtm_*       (Platinum — datamarts, BI-ready)
```

### Layers

| Layer         | Description                                               |
|---------------|-----------------------------------------------------------|
| **Landing**   | Temporary storage for raw data extracted from the source  |
| **Raw**       | Complete raw data after ingestion                         |
| **Refined**   | Cleaned, standardized, quality-checked                    |
| **Business**  | Business logic applied                                    |
| **Consumer**  | Ready for consumption                                     |

### Processes

| From Layer | To Layer  | Process Name       | Description                               |
|------------|-----------|--------------------|-------------------------------------------|
| Source     | Landing   | `extraction`       | Extract data from external sources        |
| Source     | Raw       | `direct_ingestion` | Directly ingest data without landing      |
| Landing    | Raw       | `ingestion`        | Move data from landing to raw             |
| Raw        | Refined   | `refinement`       | Clean, standardize, and validate data     |
| Refined    | Refined   | `refinement`       | Further refine already refined data       |
| Refined    | Business  | `business`         | Apply business logic and transformations  |
| Business   | Business  | `business`         | Further business transformations          |
| Business   | Consumer  | `consumption`      | Prepare data for end-user consumption     |
| Consumer   | Consumer  | `consumption`      | Further consumer-specific transformations |

Process names are case-sensitive: use them exactly as listed, in flow
definitions, lineage metadata and documentation. A transition that is not in
this table needs an architecture review.

### Key Topics per Layer

**Raw** — JSON staging via DLT, flattening SQL flows, `v_raw_*_latest`
deduplicated views, raw structure conventions.

**Refinement** — reads from `v_raw_*_latest`, semantic column naming with
standard prefixes, proper SQL typing, primary key matching business key.

**Business (Gold)** — consumes refined data, applies business rules, joins
across sources, exposes business-meaningful entities.

**Consumer (Platinum)** — topmost layer, serves BI tools/APIs/ML, builds
dimension and datamart tables on top of business layer.

## Cross-References

- For field naming conventions and characterisations, see `guide-field-conventions`.
- For structure conventions and characterisations, see `guide-structure-conventions`.
- For the SQL of the flows, see `guide-sql-conventions`.
