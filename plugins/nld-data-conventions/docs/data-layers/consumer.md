# Consumer Layer ("Platinum")

## Overview

The **consumer layer** — also referred to as the **Platinum** layer — is the
topmost layer of the lakehouse. It serves data
to end consumers (BI tools, APIs, ML models, exports) by exposing
dimension-style and datamart-style tables built on top of the business layer.

```
Refined  →  Business (Gold)  →  Consumer (Platinum)
```

## Position in the Pipeline

- **Inputs**: business tables
  (referenced via the `predecessors` section of each consumer flow YAML).
- **Outputs**: dimension and datamart tables, plus their display views, ready
  for direct consumption by downstream tools.
- **Implementation**: pure SQL flows (`assets/<ns>/flows/*.{sql,yaml}`).
  No Python code runs in the consumer layer.

## Table Naming

The consumer layer distinguishes two main kinds of tables:

| Kind             | Description                                                                                  | Naming convention              |
|------------------|----------------------------------------------------------------------------------------------|--------------------------------|
| Dimension table  | Descriptive context entity used to slice/filter facts in BI tools.                          | `DIM_{DOMAIN}_{DESCRIPTION}`   |
| Datamart table   | Pre-aggregated, query-ready dataset purpose-built for a specific consumer or use case.       | `DTM_{DOMAIN}_{DESCRIPTION}`   |

`{DOMAIN}` is a short business sub-domain identifier (e.g. `FR_LEGAL_UNIT`,
`HR`). `{DESCRIPTION}` is a concise, business-meaningful name.

Auxiliary tables (display views, temporary work tables, parameter tables,
technical tables, data quality tables) follow the rules listed in
[Structure Convention — Auxiliary Structures](../structure/structure-convention.md#auxiliary-structures-business--consumer).

### Examples

- `DIM_FR_LEGAL_UNIT_ACTIVITY` — dimension table of legal-unit activities.
- `DIM_FR_LEGAL_UNIT_STAFF_RANGE` — staff-range dimension.
- `DTM_HR_JOB_OFFER_DAILY` — daily job-offer datamart (illustrative).
- `V_DIM_FR_LEGAL_UNIT_ACTIVITY` — display view exposing the dimension.

## Display Views

The consumer layer typically exposes its tables through display views. The
view prefixes the underlying table name with `V_` (e.g.
`V_DIM_FR_LEGAL_UNIT_ACTIVITY` for `DIM_FR_LEGAL_UNIT_ACTIVITY`); when it
filters or derives from the data, a more specific name may be defined.

## Templates

Consumer tables and their display views use the `nld_standard_tracking` template (see
[Structure Convention — Templates by Layer](../structure/structure-convention.md#templates-by-layer)).

## Files Required

For each consumer entity:

| File           | Path                                                                            | Purpose                |
|----------------|---------------------------------------------------------------------------------|------------------------|
| Flow YAML      | `assets/<ns>/flows/dim_<entity>.yaml` or `dtm_<entity>.yaml`                    | Flow configuration     |
| SQL            | `assets/<ns>/flows/dim_<entity>.sql` or `dtm_<entity>.sql`                      | Transformation SQL     |
| Structure      | `assets/<ns>/structure/dim_<entity>.yml` or `dtm_<entity>.yml`                  | Table schema           |
| View flow YAML | `assets/<ns>/flows/v_dim_<entity>.yaml` or `v_dtm_<entity>.yaml` *(optional)*   | Display view config    |
| View SQL       | `assets/<ns>/flows/v_dim_<entity>.sql` or `v_dtm_<entity>.sql` *(optional)*     | Display view SQL       |
| View structure | `assets/<ns>/structure/v_dim_<entity>.yml` or `v_dtm_<entity>.yml` *(optional)* | View schema, generated |

> Paths assume the namespace-folder layout (`<ns>` declared with `folder: true`
> in `nld_project.yml`). A namespace without `folder: true` is stored type first, under
> `assets/flows/<ns>/…` and `assets/structure/<ns>/…` instead.
