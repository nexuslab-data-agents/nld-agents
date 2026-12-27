---
name: guide-structure-conventions
description: >
  NLD data conventions for structures — structure characterisations (primary_key,
  business_key, unique), field ordering rules, structure templates, and table
  naming conventions per layer, including the business/consumer table prefixes
  (r_ referential, f_ fact, m_ mart, w_ working, p_ parameter, t_ technical,
  dim_/dtm_ consumer, v_ display views).
user-invocable: false
---

# Guide: Structure Conventions

Reference for NLD structure-level data conventions — characterisations, field
ordering, templates, and layer-specific rules.

## When to Use

Activate this guide when the agent is:
- Creating or modifying structure YAML files
- Naming a table or view in any layer (business prefixes: `r_` referential,
  `f_` fact, `m_` mart, `w_` working, `p_` parameter, `t_` technical,
  `dq_` data quality findings;
  consumer: `dim_`/`dtm_`; display views: `v_<table>`)
- Defining primary keys, business keys, or unique constraints
- Ordering fields in a structure definition
- Working with structure templates (raw_standard_tracking, refined_standard_tracking, etc.)
- Working with raw, refined, business, or consumer layer structures

## Documentation

| Document | Path |
|----------|------|
| Structure characterisations | `${CLAUDE_PLUGIN_ROOT}/docs/structure/structure-characterisation.md` |
| Structure conventions | `${CLAUDE_PLUGIN_ROOT}/docs/structure/structure-convention.md` |

### Key Topics

**Structure characterisations** — table-level metadata:
- `primary_key` — technical unique constraint, drives UPSERT conflict resolution
- `business_key` — business identifier, drives DEDUPLICATED_SELECT deduplication
- `unique` — additional unique constraints

**Structure conventions**:
- Business key must always be the first field in the `fields:` section
- Applies to `raw_*`, `v_raw_*_latest`, `refined_*`, business, and consumer structures
- Does NOT apply to externally-managed structures (`source_*`, `landing_*`, `raw_json_*`)
- Every raw, refined and business table declares both a `business_key` and a
  `primary_key`, even when they list the same fields
- On `raw_*` tables the `primary_key` is always the business key fields +
  `ts_src_extracted_at` (the raw layer keeps one record per extraction, so the
  business key alone is not unique; `ts_src_extracted_at` is
  `exclude_from_upsert_match` so UPSERT still matches on the business key)
- The structure of a single-source view is generated (`nld structure generate`),
  not extracted

**Structure naming by type** — the prefix encodes what a table *is* (a separate
convention from the column-content prefixes in `guide-field-conventions`; easy to
miss). See the "Table Naming by Layer" and "Auxiliary Structures" tables in
`structure-convention.md`:
- Business (Gold): `R_` referential/reference, `F_` fact, `M_` mart
- Consumer (Platinum): `DIM_` dimension, `DTM_` datamart
- Auxiliary (business & consumer): display view = underlying table name prefixed
  `V_` (`v_<table>`); `W_` work/temporary table; `P_` parameter table
  (manually-curated master / mapping data, e.g. a cross-source id map); `T_`
  technical table (logging/monitoring); `DQ_` data quality table (the data
  quality issues detected on the data, one row per finding: every table of
  detected issues takes `DQ_`, never `T_`)
- Raw/refined layers keep their layer prefixes (`raw_`, `refined_`,
  `v_raw_*_latest`, `v_refined_*`)

## Cross-References

- For field-level conventions (column naming, characterisations), see the
  `guide-field-conventions` skill.
