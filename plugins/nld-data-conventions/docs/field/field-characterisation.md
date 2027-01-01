# Field Characterisation

## Overview

Field characterisations are metadata annotations applied at the **column level**, in field templates or in structure files. They serve two purposes:

1. **Semantic tagging** — identify the role of a field (e.g., insertion timestamp, deletion flag, DLT identifier)
2. **Framework behavior control** — drive UPSERT behavior (exclude fields from match or update)

**Technical** characterisations (record tracking, dlt, ingestion, UPSERT control) are defined inside field templates, which are then included via structure templates: never repeat them in a structure file. **Business** characterisations are declared on the field itself in the structure file: take them from the common set of `nld-core-usage:guide-structures` (`field-characterisation.md` §4, with ready-made definitions in `field_characterisations/`) before you invent a name.

## Field Characterisations Reference

### Record Lifecycle Tracking

These characterisations tag fields that track the lifecycle of a record at the **current data layer**.

| Characterisation | Column Name | Data Type | Default | Description |
|-----------------|-------------|-----------|---------|-------------|
| `rec_insert_tst` | `ts_inserted_at` | TIMESTAMP WITH TIME ZONE | CURRENT_TIMESTAMP | When the record was created at this layer |
| `rec_insert_by` | `ds_inserted_by` | CHARACTER VARYING | | User/process that created the record |
| `rec_last_update_tst` | `ts_updated_at` | TIMESTAMP WITH TIME ZONE | CURRENT_TIMESTAMP | When the record was last updated at this layer |
| `rec_last_update_by` | `ds_updated_by` | CHARACTER VARYING | | User/process that last updated the record |

`rec_insert_by` and `rec_last_update_by` are built-in nld-core
characterisations: a created-by / updated-by column is matched by its
characterisation, never by its name. Both are single-field-per-structure, like
their timestamp counterparts.

The two user columns are **not** filled by the framework. A flow execution has
no acting user, so nld-core never injects a value into them: they are written by
the application (or the source query) that owns the record. What the framework
does apply is the insert-only rule — the `rec_insert_by` field is excluded from
the UPSERT `UPDATE SET` exactly like `rec_insert_tst`, so the creator of a row
survives every later update.

### Logical Deletion Tracking

These characterisations tag fields that support soft-delete patterns.

| Characterisation | Column Name | Data Type | Default | Description |
|-----------------|-------------|-----------|---------|-------------|
| `rec_deletion_flag` | `fl_deleted` | BIGINT, INT or BOOLEAN | `0` or `FALSE` | Deletion flag, see [Types of `fl_deleted`](#types-of-fl_deleted) |
| `rec_deletion_tst` | `ts_deleted_at` | TIMESTAMP WITH TIME ZONE | | When the record was logically deleted |
| `rec_deletion_by` | `ds_deleted_by` | CHARACTER VARYING | | User/process that deleted the record |

#### Types of `fl_deleted`

`fl_deleted` is the one `fl_` column that may be numeric. Its type decides its
values, its default and its filter:

| Type | Values | Default | Filter on live rows | Needed by, with nld-core 0.1.4a0 |
|---|---|---|---|---|
| BIGINT or INT | `0` / `1` | `0` | `FL_DELETED = 0` | `DEDUPLICATED_SELECT`, which renders `<flag> = 0` |
| BOOLEAN | `FALSE` / `TRUE` | `FALSE` | `FL_DELETED = FALSE` | `UPSERT_LOGICAL_DELETE`, which renders `SET <flag> = TRUE` and `COALESCE(<flag>, FALSE) = FALSE` |

- BIGINT and INT follow the same rules.
- nld-core 0.1.4a0 writes these literals whatever the type of the column. On
  PostgreSQL the wrong type fails: there is no implicit cast between a number
  and a boolean. With this version, one table cannot be both the target of an
  `UPSERT_LOGICAL_DELETE` and the source of a `DEDUPLICATED_SELECT`.
- The default of the field template matches the type: PostgreSQL refuses
  `DEFAULT 0` on a BOOLEAN.
- The flag keeps the same type along the layers, or the flow converts it
  explicitly: `FL_DELETED = 1` gives a BOOLEAN,
  `CASE WHEN FL_DELETED THEN 1 ELSE 0 END` gives a number. PostgreSQL has no
  cast between BIGINT and BOOLEAN.

### Source System Tracking

These characterisations tag fields that preserve timestamps from the **original source system**.

| Characterisation | Column Name | Data Type | Description |
|-----------------|-------------|-----------|-------------|
| `rec_source_extraction_tst` | `ts_src_extracted_at` | TIMESTAMP WITH TIME ZONE | When the data was extracted from the source |
| `rec_source_insert_tst` | `ts_src_inserted_at` | TIMESTAMP WITH TIME ZONE | When the record was created in the source system |
| `rec_source_last_update_tst` | `ts_src_updated_at` | TIMESTAMP WITH TIME ZONE | When the record was last updated in the source system |

### Previous Layer Tracking

These characterisations tag fields that carry forward timestamps from the **upstream data layer**.

| Characterisation | Column Name | Data Type | Description |
|-----------------|-------------|-----------|-------------|
| `rec_previous_layer_insert_tst` | `ts_prv_layer_inserted_at` | TIMESTAMP WITH TIME ZONE | When the record was inserted in the previous layer |
| `rec_previous_layer_update_tst` | `ts_prv_layer_updated_at` | TIMESTAMP WITH TIME ZONE | When the record was last updated in the previous layer |

### DLT Tracking

These characterisations tag fields managed by the DLT ingestion framework.

| Characterisation | Column Name | Data Type | Description |
|-----------------|-------------|-----------|-------------|
| `dlt_id` | `_dlt_id` | CHARACTER VARYING | DLT-assigned unique record identifier |
| `dlt_load_id` | `_dlt_load_id` | CHARACTER VARYING | DLT load batch identifier |

### Ingestion Tracking

These characterisations tag fields that track the source file from which a record was ingested (CSV/file-based ingestion).

| Characterisation | Column Name | Data Type | Description |
|-----------------|-------------|-----------|-------------|
| `ingestion_file_name` | `ds_src_integrated_filename` | CHARACTER VARYING | Name of the ingested source file |
| `ingestion_file_row_number` | `id_src_integrated_file_row_number` | BIGINT | Row number within the ingested source file |

### Data Format

These characterisations describe the encoding format of a field value, enabling downstream tools to interpret or convert it correctly.

| Characterisation | Description | Typical Data Type | Example Values |
|-----------------|-------------|-------------------|----------------|
| `epoch_ms` | Timestamp stored as Unix epoch in **milliseconds** | BIGINT | `1758793419000` (= 2025-09-25 11:43:39 UTC) |

Apply `epoch_ms` on source/raw fields that store timestamps as integer milliseconds since Unix epoch. This signals to ingestion tools (e.g., `JsonFromLandingResourceConfig.source_updated_at_field`) and downstream transformations that the value must be divided by 1000 before converting to a timestamp.

### UPSERT Behavior Control

These characterisations modify how the NLD UPSERT process handles specific fields. They are applied **alongside** a semantic characterisation on the same field.

| Characterisation | Effect | Typically Applied To |
|-----------------|--------|---------------------|
| `exclude_from_upsert_update` | Field is **not updated** during UPSERT (preserves original value on conflict) | Any insert-only field. The framework itself excludes `rec_insert_tst` and `rec_insert_by`, so the characterisation is needed only for other fields |
| `exclude_from_upsert_match` | Field is **not compared** when determining if a record has changed | Timestamp fields (`rec_last_update_tst`, `rec_deletion_tst`, `rec_source_*_tst`, `rec_previous_layer_*_tst`) — prevents timestamp drift from triggering unnecessary updates |

### Sensitivity

`sensitive` marks a field that holds sensitive or personal data. nld never
shows or stores its values in its own outputs: audits, the `nld docs` site
and data quality results show `***` instead (and the audit keeps counts
only). It is applied **alongside** a semantic characterisation, on
the structure's own field (not in a field template). Its only attribute is
`masking_policy`, the name of the `masking_policy` governance entity that
protects the column on Snowflake; without it the default policy of the
namespace applies.

Never quote a value of a `sensitive` column in a markdown file (audit report,
documentation): nld masks its own outputs, not text written by hand.

Which fields to mark:

- personal data of natural persons: names, first names, personal addresses,
  emails, phone numbers, birth dates, national identifiers;
- the SIRENE `ds_fr_legal_unit_individual_*` fields of sole traders, and their
  personal addresses;
- derived columns (a concatenation of a first and a last name) are sensitive
  too.

Mark the column in every layer it reaches (raw, refined, business, consumer).
Generated view structures inherit the mark on their passthrough fields.

## Field Template Mechanics

### Template Structure

A field template defines a single column with its characterisations and lineage:

```yaml
field:
  name: ts_inserted_at
  description: Technical - The record was created at (date and time)
  data_type: TIMESTAMP WITH TIME ZONE
  default: CURRENT_TIMESTAMP
  characterisations:
  - rec_insert_tst
  - exclude_from_upsert_update
lineage:
  expression: CURRENT_TIMESTAMP
  structure_type_overrides:
    VIEW:
      source_characterisation: rec_insert_tst
```

### `override_existing_field_on_characterisation`

Some field templates include this property to allow the template to **replace** an existing field that already carries a specific characterisation. This is used when a downstream layer redefines a tracking field inherited from an upstream structure:

```yaml
field:
  name: fl_deleted
  description: Technical - The record deletion flag (1 means record is deleted)
  data_type: BIGINT
  default: 0
  characterisations:
  - rec_deletion_flag
override_existing_field_on_characterisation: rec_deletion_flag
```

For a BOOLEAN flag: `data_type: BOOLEAN`, `default: FALSE`.

### `source_characterisation` (Lineage)

Field templates use `source_characterisation` in their lineage section to map values from upstream structures. The NLD framework resolves the source field by matching the characterisation name:

```yaml
lineage:
  expression: {source_field}
  source_characterisation: rec_last_update_tst
  structure_type_overrides:
    VIEW:
      source_characterisation: rec_previous_layer_update_tst
```

This means: "For TABLE structures, read the upstream field tagged `rec_last_update_tst`. For VIEW structures, read the upstream field tagged `rec_previous_layer_update_tst`."

## Distribution by Structure Template

| Structure Template | Field Characterisations Included |
|-------------------|--------------------------------|
| `raw_standard_tracking` | `ingestion_file_name`, `ingestion_file_row_number`, `rec_source_extraction_tst`, `rec_source_insert_tst`, `rec_source_last_update_tst`, `rec_previous_layer_update_tst`, `rec_insert_tst`, `rec_last_update_tst`, `rec_deletion_flag`, `rec_deletion_tst`, `rec_deletion_by` |
| `raw_dlt_tracking` | `dlt_load_id`, `dlt_id` |
| `raw_dlt_tracking_excluded_from_upsert_update` | `dlt_load_id`, `dlt_id` (both also carry `exclude_from_upsert_update`) — for `raw_*` tables loaded from `raw_json_*` |
| `refined_standard_tracking` | `rec_source_extraction_tst`, `rec_source_insert_tst`, `rec_source_last_update_tst`, `rec_previous_layer_update_tst`, `rec_insert_tst`, `rec_last_update_tst` |
| `refined_standard_tracking_with_logical_deletion` | Same as `refined_standard_tracking` + `rec_deletion_flag`, `rec_deletion_tst`, `rec_deletion_by` |
| `nld_standard_tracking` | `rec_source_extraction_tst`, `rec_source_insert_tst`, `rec_source_last_update_tst`, `rec_previous_layer_update_tst`, `rec_insert_tst`, `rec_last_update_tst` |
| `nld_standard_tracking_with_logical_deletion` | Same as `nld_standard_tracking` + `rec_deletion_flag`, `rec_deletion_tst`, `rec_deletion_by` |
