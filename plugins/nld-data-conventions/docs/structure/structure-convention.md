# Structure Convention

## Scope

These conventions apply to all NLD-managed structures: `raw_`, `v_raw_*_latest`, `refined_`, business, and consumer tables/views.

They do **not** apply to externally-managed structures where the schema is determined by the ingestion tool (DLT) or the source system:
- `source_*` (external source definition)
- `landing_*` (S3 landing zone files)
- `raw_json_*` (DLT-managed JSON staging tables)

## Field Ordering

### Rule: Business key first

The business key (primary key / business identifier) must always be the **first field** in the `fields:` section of the structure YAML. When the key has several fields, they all come first, in key order.

This ensures:
- Consistent field ordering across all structures
- The business key is immediately visible when reading the structure
- The SQL that lists the fields in the order of the structure starts with the identifying column

**Example**:

```yaml
fields:
  job_reference:                    # Business key — always first
    data_type: CHARACTER VARYING
    description: Job reference code
  job_name:                         # Other fields follow
    data_type: CHARACTER VARYING
  contract_type:
    data_type: CHARACTER VARYING
```

### Rule: Template-provided fields are implicit

Fields provided by templates (`raw_standard_tracking`, `refined_standard_tracking`, etc.) are **not listed** in the `fields:` section. They are added automatically by the template system.

The `fields:` section only contains entity-specific business fields.

## Characterisations

### Naming Convention

```
<structure_name>__<constraint_suffix>
```

| Constraint | Suffix | Example |
|---|---|---|
| Primary key | `pk_<structure_name>` | `pk_refined_web_hr_wttj_job` |
| Business key | `<structure_name>__business_key` | `raw_web_hr_wttj_jobs__business_key` |
| Unique | `<structure_name>__<field>_key` | `raw_web_hr_wttj_jobs__dlt_id_key` |

### Business Key vs Primary Key

- **Business key**: The business identifier of the entity. Used by `DEDUPLICATED_SELECT` for deduplication.
- **Primary key**: The technical unique constraint on the table. Used by `UPSERT` for conflict resolution.

On `raw_*` tables the primary key is always the **business key fields +
`ts_src_extracted_at`**: the raw layer keeps one record per source extraction,
so the business key alone is not unique. `ts_src_extracted_at` carries
`exclude_from_upsert_match`, so UPSERT conflict matching still happens on the
business key alone. On `refined_*` and downstream tables (one record per
entity), the business key and primary key point to the **same field(s)**, and
both are still declared: a primary key alone is not enough.

### Choosing the Business Key

1. **Prefer the source system's business identifier** over the extraction slug. Look for fields like `reference`, `id`, `code` in the source JSON.
2. **Verify uniqueness and non-null coverage**: the business key must be 100% non-null and unique across the dataset.
3. **Fall back to the extraction slug** (`key` column) if no suitable business key exists or if the business key has NULLs.

## Templates by Layer

| Layer | Structure Type | Templates |
|---|---|---|
| `raw_json_*` | TABLE | `raw_standard_tracking` + `raw_dlt_tracking` |
| `raw_*` (loaded from `raw_json_*`) | TABLE | `raw_standard_tracking` + `raw_dlt_tracking_excluded_from_upsert_update` |
| `v_raw_*_latest` | VIEW | `raw_standard_tracking` |
| `refined_*` | TABLE | `refined_standard_tracking` |
| `v_refined_*` | VIEW | `refined_standard_tracking` |
| business | TABLE, and its `V_` views | `nld_standard_tracking` |
| consumer | TABLE (`DIM_` / `DTM_`), and its `V_` views | `nld_standard_tracking` |

> **dlt tracking on the raw layer.** The dlt bookkeeping fields (`_dlt_id`,
> `_dlt_load_id`) must not drive UPSERT change detection on a `raw_*` table
> populated by the SQL UPSERT flow: a re-ingestion regenerates `_dlt_load_id`
> and would otherwise rewrite every row. Use
> `raw_dlt_tracking_excluded_from_upsert_update` (its dlt fields carry
> `exclude_from_upsert_update`) for `raw_*` tables loaded from `raw_json_*`.
> Keep the plain `raw_dlt_tracking` on `raw_json_*` (the dlt ingestion target).
> When a source has no `raw_json_*` layer and the `raw_*` table is itself the
> dlt ingestion target (e.g. bulk-file sources), keep the plain
> `raw_dlt_tracking`.

## Tags

| Tag | When to use |
|---|---|
| `target_structure_is_managed_by_flow_execution` | Only on `raw_json_*` tables (DLT-managed schema) |

## Table Naming by Layer

The following naming rules apply to the **business** ("Gold") and **consumer**
("Platinum") layers. The layers before them (`source_`, `landing_`, `raw_json_`,
`raw_`, `v_raw_*_latest`, `refined_`) follow their own conventions documented
in the [Raw Layer](../data-layers/raw.md) and
[Refinement Layer](../data-layers/refinement.md) pages.

> **Casing.** Naming formulas are written in uppercase for readability;
> physical PostgreSQL objects are lowercase (`R_{DOMAIN}_{DESCRIPTION}` →
> `r_fr_legal_unit_activity`).

> **Domain root entity.** `{DOMAIN}` is a short business sub-domain identifier.
> The root entity of a domain may omit `{DESCRIPTION}` (`r_video_game`);
> satellite tables extend the root name (`r_video_game_genre`,
> `r_video_game_platform`).

### Business Layer ("Gold")

See [Business Layer](../data-layers/business.md) for the full description.

| Structure type         | Description                                                                                                            | Naming convention                    |
|------------------------|------------------------------------------------------------------------------------------------------------------------|--------------------------------------|
| Referential table      | State information: business entities and classification codes — *what things are*. One row per current entity state, updated in place. | `R_{DOMAIN}_{DESCRIPTION}`           |
| Historical referential | Every past state of a referential entity (SCD type 2), validity-bounded; additive to the `R_` table.                    | `R_{DOMAIN}_{DESCRIPTION}_HISTORY`   |
| Fact table             | Transactional data: purchase orders, sales orders, account lines, events, observations — *what happened, when, how much*. Append-mostly, aggregated downstream. | `F_{DOMAIN}_{DESCRIPTION}`           |
| Mart table             | Aggregated data derived from referential and fact tables, losing the source granularity (pre-aggregated business datasets). | `M_{DOMAIN}_{DESCRIPTION}`           |

### Consumer Layer ("Platinum")

See [Consumer Layer](../data-layers/consumer.md) for the full description.

| Structure type    | Description                                                                                                  | Naming convention                                                          |
|-------------------|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| Dimension table   | Dimension table of the Platinum layer                                                                        | `DIM_{DOMAIN}_{DESCRIPTION}`                                               |
| Datamart table    | Datamart table of the Platinum layer                                                                         | `DTM_{DOMAIN}_{DESCRIPTION}`                                               |

### Auxiliary Structures (Business & Consumer)

These rules apply to the business **and** consumer layers.

| Structure type        | Description                                                                                                                                                           | Naming convention                                  |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|
| Display view          | View exposing a table to downstream consumers (typically the next layer). Prefixes the underlying table name with `V_` (e.g. `V_R_FR_LEGAL_UNIT_ACTIVITY`, `V_F_FR_PROPERTY_VALUES`, `V_DIM_FR_LEGAL_UNIT_ACTIVITY`); a specific name may be used when the view filters or derives from the data. A view selects only structures of its own nld project: data read from another project goes into a table named by its layer's table convention. | `V_<TABLE_NAME>`                                   |
| Working table         | Temporary table used during processing. **Optional**: transient, may be truncated/rebuilt at every run, has no display view, is never granted to consumers and never consumed downstream. | `W_{DOMAIN}_{DESCRIPTION}`                         |
| Parameter table       | Table maintained manually by Data Engineers, for technical or business needs: manually-curated master data (e.g. units of measure), seeds carrying a fixed referential, or calculation parametrization (thresholds, rates, mapping values). | `P_{DOMAIN}_{DESCRIPTION}` (e.g. `P_CUS_TENANT_DATA_RANGE`, `P_CUS`, `P_UOM`) |
| Technical table       | Table for technical needs such as logging or monitoring.                                                                                                              | `T_{DOMAIN}_{DESCRIPTION}` (e.g. `T_LOG_RUN`, `T_LOG_INC`) |
| Data quality table    | Table holding the data quality issues detected on the data: one row per finding (the rule that detected it, the rows or keys concerned, the evidence, its status). Every table of detected data quality issues takes this prefix, never `T_`. A finding's settings (rules, alerting) are parameter tables (`P_`). | `DQ_{DOMAIN}_{DESCRIPTION}` (e.g. `DQ_COMPANY_INCOHERENCE`) |

The structure of a view over a **single source** is generated with
`nld structure generate`, not extracted from the database. See
`nld-core-usage:guide-structures`.
