# Refinement Layer

## Overview

The refinement layer transforms raw data into clean, standardized, typed columns suitable for business consumption. It sits between the raw layer (ingested JSON/flat data) and the business layer (business logic, joins, aggregations).

```
Raw Table → v_raw_*_latest (deduplicated view) → Refined Table → v_refined_* (exposed view)
```

## Input

The refinement always reads from a **raw latest view** (`v_raw_*_latest`), which provides deduplicated data using the `DEDUPLICATED_SELECT` strategy. This ensures the refinement operates on exactly one row per entity key.

## Output

A **refined table** with:
- Semantic column names using standard prefixes
- Proper SQL data types (not raw strings)
- A `primary_key` and a `business_key`, both on the business key of the raw source
- Tracking timestamps via the `refined_standard_tracking` template

## Field Naming Conventions

All refined fields use semantic prefixes. See [Column Convention](../field/field-naming-convention.md) for the full reference.

Summary of prefixes: `cd_` (code), `ds_` (description), `dt_` (date), `ts_` (timestamp), `fl_` (flag/boolean), `nb_` (number), `yr_` (year), `id_` (numeric identifier), `num_` (numeric), `amt_` (monetary amount), `val_` (score or rating).

### Dual Field Pattern

For fields requiring transformation or validation, keep both the raw source value and the transformed value. The source value uses a `_src` suffix:

```sql
, TRANCHE_EFFECTIFS AS CD_STAFF_RANGE_SRC          -- Raw source value (as-is)
, COALESCE(TRANCHE_EFFECTIFS, '#') AS CD_STAFF_RANGE  -- Cleaned/transformed value
```

```sql
, UNITE_PURGEE AS FL_PURGED_STATUS_SRC             -- Raw string value
, CASE
    WHEN LOWER(UNITE_PURGEE) IN ('true','t','1') THEN TRUE
    ELSE FALSE
  END AS FL_PURGED_STATUS                           -- Transformed boolean
```

This pattern enables:
- Audit trail: compare source vs transformed values
- Debugging: identify transformation issues
- Downstream flexibility: consumers can choose which version to use

**Ordering rule**: the `_src` column always sits **immediately before** its
corrected twin — in the structure YAML `fields:` section and in the SELECT
list alike (original first, corrected right after, as in the examples above) —
so the pair reads source → transformation at a glance.

## SQL Transformation Patterns

### Simple Rename
```sql
CODE AS CD_SIREN
```

### String to Boolean
```sql
CASE
  WHEN LOWER(FLAG_FIELD) IN ('true','t','1','yes','y') THEN TRUE
  WHEN LOWER(FLAG_FIELD) IN ('false','f','0','no','n') THEN FALSE
END AS FL_IS_ACTIVE
```

### String to Date with Bounds
```sql
-- Date between 1900 and 2099 that exists in the calendar
CASE
  WHEN DATE_FIELD ~ '^(19|20)\d{2}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$' THEN
    CASE
      WHEN RIGHT(DATE_FIELD, 2)::INT <= EXTRACT(
        DAY FROM (LEFT(DATE_FIELD, 7) || '-01')::DATE + INTERVAL '1 month - 1 day'
      )
      THEN DATE_FIELD::DATE
    END
END AS DT_CREATION
```

### String to Integer
```sql
-- At most 9 digits always fit an INT
CASE WHEN NB_FIELD ~ '^\d{1,9}$' THEN NB_FIELD::INT END AS NB_EMPLOYEES
```

An invalid or out-of-range value gives `NULL`.

> **A regex on the format guards the shape, not the value.** One bad row aborts
> the whole batch. See
> [SQL Writing Rules](../sql/sql-conventions.md#3-guard-the-casts-of-text-values).

### Null Coalescing
```sql
COALESCE(CODE_FIELD, '#') AS CD_CATEGORY
```

### JSON Field Extraction (from raw_data jsonb column)
```sql
RAW_DATA->'page'->>'slug' AS CD_SLUG
, (RAW_DATA->'page'->>'updated_at')::TIMESTAMP AS TS_SRC_UPDATED_AT
, (RAW_DATA->'page'->'metas'->>'title')::TEXT AS DS_PAGE_TITLE
```

## Nested Array Handling

When a source column is an **array**, its refined treatment depends on the
nature of the elements:

### Referential multi-values

Arrays of names/codes that point at a referential (genre lists, platform name
lists, tag lists) stay on the parent refined table as a **cleaned, sorted jsonb
array** carrying a `references` characterisation with `multi_value: true`
towards the referential table:

```sql
PROFILE_GENRE AS DS_PROFILE_GENRES_SRC,
(SELECT JSONB_AGG(BTRIM(G) ORDER BY BTRIM(G))
   FROM UNNEST(STRING_TO_ARRAY(PROFILE_GENRE, ',')) AS G
  WHERE BTRIM(G) <> '') AS DS_PROFILE_GENRES
```

### Metric arrays → dedicated refined table (grain explosion)

Arrays whose elements are **measures/KPIs keyed by a dimension** (per-platform
completion times, per-region statistics, per-store prices) are actual metric
data at a finer granularity than the parent — **never** keep them as opaque
jsonb on the parent refined table. Explode them into an **additional refined
table at their natural granularity**:

- **Primary key** = parent business key + the element's dimension key
  (e.g. `id_game` + `ds_platform_name`).
- One properly typed, prefixed **KPI column per measure** (`nb_`, `num_`, …),
  applying the usual cleaning rules (0-means-no-data → NULL, unit conversions).
- The dimension key carries a `references` characterisation when a matching
  referential table exists.
- The child table is a full refined citizen: its own flow YAML (`UPSERT`,
  `by_source_tst`), its own `v_refined_*` view and scheduling entities; the
  parent table drops the jsonb column.
- **Multiple metric arrays sharing the same grain merge into ONE child table**:
  FULL JOIN on the grain, the fullest-coverage array is authoritative for the
  shared metrics, the others contribute only their exclusive columns. Guard the
  primary key with a GROUP BY against duplicate dimension entries inside a
  single payload array.

Only genuinely unstructured, low-analytical-value nests may remain jsonb on the
parent — document the reason in the structure field description.

## Tracking Timestamps

Every refined SQL must include these 6 tracking columns at the end of the SELECT:

```sql
, TS_SRC_EXTRACTED_AT
, TS_SRC_INSERTED_AT
, TS_SRC_UPDATED_AT
, TS_UPDATED_AT AS TS_PRV_LAYER_UPDATED_AT
, CURRENT_TIMESTAMP AS TS_INSERTED_AT
, CURRENT_TIMESTAMP AS TS_UPDATED_AT
```

These are provided by the `refined_standard_tracking` template in the structure YAML.

## Write Strategy

Refinement flows use `UPSERT` with `incremental: by_source_tst`:
- New rows are inserted
- Existing rows (matching primary key) are updated
- Incremental processing based on source timestamp changes

## Files Required

For each refined entity:

| File | Path | Purpose |
|------|------|---------|
| Flow YAML | `assets/<ns>/flows/refinement/refined_<prefix>_<entity>.yaml` | Flow configuration |
| SQL | `assets/<ns>/flows/refinement/refined_<prefix>_<entity>.sql` | Transformation SQL |
| Structure | `assets/<ns>/structure/refined_<prefix>_<entity>.yml` | Table schema |

> Paths assume the namespace-folder layout (`<ns>` declared with `folder: true`
> in `nld_project.yml`). A namespace without `folder: true` is stored type first, under
> `assets/flows/<ns>/…` and `assets/structure/<ns>/…` instead.
