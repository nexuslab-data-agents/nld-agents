# Column Convention

## Overview

All columns in the refined, business, and consumer layers follow a semantic prefix convention that indicates the data type and purpose of the field. This ensures consistency across all sources and layers and makes the data model self-documenting.

## Standard Prefixes

| Prefix | Meaning | SQL Type | When to use | Examples |
|--------|---------|----------|-------------|----------|
| `cd_` | Code | CHARACTER VARYING | Any identifier or code held as a **string**, whether a human can read it (slug, category, ISO code, SIREN) or not (UUID, hash, alphanumeric external id). Never numeric, and never carries an `_id` suffix (see the `id_` vs `cd_` rule below) | `cd_siren`, `cd_contract_type`, `cd_company_slug`, `cd_checksum` |
| `ds_` | Description / string | CHARACTER VARYING | Free-text fields, names, descriptions, addresses | `ds_company_name`, `ds_address`, `ds_page_title` |
| `dt_` | Date | DATE | Date-only values (no time component) | `dt_creation`, `dt_last_modification` |
| `ts_` | Timestamp | TIMESTAMP / TIMESTAMP WITH TIME ZONE | Date+time values | `ts_published_at`, `ts_last_login` |
| `fl_` | Flag / boolean | BOOLEAN (except `fl_deleted`) | Boolean flags, yes/no indicators | `fl_is_active`, `fl_has_offices`, `fl_deleted` |
| `nb_` | Count | INTEGER | Counts, quantities, whole numbers | `nb_employees`, `nb_jobs`, `nb_offices` |
| `yr_` | Year | INTEGER | Year-only values | `yr_creation`, `yr_category` |
| `id_` | Identifier | INTEGER / BIGINT | A purely **technical, numeric** identifier that means nothing to a human: a record's own id, or a foreign key to another record's id. Never a string. Named `id_<entity>` with **no** trailing `_id` and **no** `cd_` prefix | `id_igdb_platform`, `id_company`, `id_sector` |
| `num_` | Number | NUMERIC | Decimal measures with no more specific prefix (coordinates, percentages, surfaces, durations), and what is called a number without being a count or an identifier (street number) | `num_latitude`, `num_parity_men`, `num_street` |
| `amt_` | Amount | NUMERIC / BIGINT | Monetary amounts. Put the currency in the name when it is fixed; otherwise pair the field with a currency code field | `amt_yearly_revenue_eur`, `amt_property_per_m2_eur` |
| `val_` | Value | INTEGER / NUMERIC | Scores and ratings: a value on a scale, not a count and not an amount | `val_metacritic_score`, `val_review_score` |

## Technical Tracking Prefixes

These prefixes are reserved for technical tracking columns provided by structure templates. They should not be used for business fields.

| Prefix/Name | Purpose | Provided by |
|-------------|---------|-------------|
| `ts_src_extracted_at` | Source extraction timestamp | raw_standard_tracking, refined_standard_tracking |
| `ts_src_inserted_at` | Source insert timestamp | raw_standard_tracking, refined_standard_tracking |
| `ts_src_updated_at` | Source last-update timestamp | raw_standard_tracking, refined_standard_tracking |
| `ts_prv_layer_updated_at` | Previous layer update timestamp | raw_standard_tracking, refined_standard_tracking |
| `ts_inserted_at` | Current layer insert timestamp | raw_standard_tracking, refined_standard_tracking |
| `ts_updated_at` | Current layer update timestamp | raw_standard_tracking, refined_standard_tracking |
| `fl_deleted` | Logical deletion flag | raw_standard_tracking |
| `ts_deleted_at` | Deletion timestamp | raw_standard_tracking |
| `ds_deleted_by` | Deleted by user/process | raw_standard_tracking |
| `ds_src_integrated_filename` | Ingestion source filename | raw_standard_tracking |
| `id_src_integrated_file_row_number` | Ingestion source row number | raw_standard_tracking |
| `_dlt_load_id` | DLT load batch identifier | raw_dlt_tracking |
| `_dlt_id` | DLT unique record identifier | raw_dlt_tracking |

## Layer-Specific Rules

### Source, Landing, Raw Layers
- Columns keep their **original source names** in the **source language** (no prefix convention, no translation)
- This preserves traceability back to the source system and avoids ambiguity
- The `key` column holds the entity identifier
- `raw_data` column holds the full JSON payload (for JSON-based sources)
- Technical tracking columns are added by templates
- Example: a French source with `raison_sociale`, `effectif`, `secteur_activite` keeps these names as-is in source, landing, raw_json, and raw layers

### Refined Layer
- All business columns use the **semantic prefix convention**
- All field names are in **English** — this is the translation boundary
- Primary key matches the business key of the raw source, and both are declared
  (see [Structure Characterisation](../structure/structure-characterisation.md))
- Data types are properly cast (no raw strings for dates, booleans, numbers)
- Template provides 6 tracking timestamps
- Example: `raison_sociale` → `ds_legal_name`, `effectif` → `nb_employees`, `secteur_activite` → `cd_sector` (a categorical code), `id_secteur_ref` → `id_sector` (a numeric foreign key)

#### Source timestamps must use template fields

When the source provides creation or modification timestamps, they **must** be mapped to the template-provided tracking fields — **never** as custom business columns:

| Source concept | Maps to template field | Synonyms |
|---|---|---|
| Creation date / inserted date | `ts_src_inserted_at` | created_at, dateCreation, inserted_at |
| Modification date / updated date | `ts_src_updated_at` | modified_at, dateModification, updated_at, last_modified |

**Do not** create custom fields like `ts_src_created_at` or `ts_src_modified_at` — these are synonyms of `ts_src_inserted_at` and `ts_src_updated_at` which are already provided by the `refined_standard_tracking` template.

In the refinement SQL, override the template defaults by selecting the source timestamp with the template field name:

```sql
-- Map source creation timestamp to ts_src_inserted_at
, TO_TIMESTAMP(AUDIT_DATE_CREATION / 1000) AS TS_SRC_INSERTED_AT
-- Map source modification timestamp to ts_src_updated_at
, TO_TIMESTAMP(AUDIT_DATE_MODIFICATION / 1000) AS TS_SRC_UPDATED_AT
```

#### Language of the business dictionary

The dictionary follows the same translation boundary:

| Vocabulary | Dictionary | Language |
|---|---|---|
| Refined layer and after | The root dictionary | English |
| Raw layer of a source | The dictionary of the namespace of that source | The language of the source, with `en` `translations` |

- The root dictionary stays in English: no raw vocabulary of a source in it.
- Resolve a name in the dictionary **before** you write the structure
  (`nld-core-usage:how-to-use-business-dictionary`).
- A new term ships in the same pull request as the column that uses it.

### Business Layer
- Same prefix convention as refined
- Business-specific aggregations and calculations
- May join multiple refined sources

### Consumer Layer
- Same prefix convention
- Optimized for consumption (may denormalize)

## Naming Guidelines

1. **Use snake_case** for all column names
2. **Be specific**: `ds_company_name` not `ds_name`
3. **Include entity context** when ambiguous: `cd_legal_unit_category` not `cd_category`
4. **Use English** for all column names
5. **Avoid abbreviations** unless widely understood (`tst` for timestamp, `src` for source)
6. **Prefix determines the type** - a `cd_` field must always be CHARACTER VARYING, an `id_` field must always be numeric, a `fl_` must always be BOOLEAN, except `fl_deleted` (see [Types of `fl_deleted`](field-characterisation.md#types-of-fl_deleted))
7. **`id_` vs `cd_`** - a field is *never* both. See the rule below.
8. **The full word of a prefix only goes with that prefix** - `cd_postal_code` is valid, `cd_street_number` is not. `ds_` is the exception: it may hold any word. See the rule below.

### Full word of a prefix

Each prefix stands for a word. That word may appear in a column name only when the
column has that prefix:

| Word | Prefix | Invalid | Use instead |
|---|---|---|---|
| code | `cd_` | `num_region_code` | `cd_region` |
| number | `num_` | `cd_street_number` | `num_street` |
| count | `nb_` | `num_rating_count` | `nb_rating_count` |
| amount | `amt_` | `num_invoice_amount` | `amt_invoice_eur` |
| value | `val_` | `amt_property_value_eur` | `amt_property_eur` |
| date | `dt_` | `ts_start_date` | `ts_start` |
| year | `yr_` | `nb_creation_year` | `yr_creation` |
| description | `ds_` | `cd_job_description` | `ds_job_description` |

The same goes for `timestamp` (`ts_`), `flag` (`fl_`) and `identifier` (`id_`).

- The word is allowed with its prefix, never required: `dt_release` is as valid as
  `dt_release_date`.
- `ds_` is generic: a description or free string may hold the word of any prefix.
  `ds_release_date_src`, the release date as the source prints it, is valid. The
  content still decides the prefix: a code stays `cd_`.
- The `_id` suffix stays forbidden everywhere, after `id_` included.
- When a name breaks the rule, first check which prefix the content calls for. The
  prefix is often what is wrong, not the word.
- The tracking columns provided by the templates keep their names.

### `id_` vs `cd_`

| | `id_` | `cd_` |
|---|---|---|
| What it holds | A purely technical identifier | An identifier or a code, readable by a human or technical |
| Type | Always numeric (INTEGER / BIGINT) | Always a string (CHARACTER VARYING) |
| Examples | `id_sector = 31`, `id_igdb_game = 1942` | `cd_country = 'FR'`, `cd_company_slug = 'acme'`, `cd_checksum = '9f2c…'` |

Choose in this order:

1. The source gives a string (slug, UUID, hash, alphanumeric id): `cd_`.
2. The value is made of digits but is a code people read and write, or its
   leading zeros matter (postal code, SIREN, department): `cd_`, kept as a string.
   Never cast it to a number: `01000` would become `1000`.
3. The value is a number whose only role is to identify a record: `id_`, kept
   numeric. In a source where every column is text (CSV), cast it.

Neither prefix takes an `_id` suffix. `cd_<x>_id` and `id_<x>_id` are both
invalid: a string `cd_company_id` becomes `cd_company`, and a numeric
`id_company_id` becomes `id_company`.

### Arrays

An array field takes the prefix of its **elements** and a **plural** name,
whatever its storage type (usually `jsonb`): `id_genres` for an array of numeric
ids (`[12, 31]`), `cd_genres` for an array of string codes (`["igdb-31"]`),
`ds_developers` for an array of names.

### Business referentials

In an `r_`/`p_` referential that unifies several sources, the two prefixes carry
distinct roles:

- The referential's own key is a **source-prefixed composite code**, e.g.
  `cd_genre = 'igdb-31'` / `'hltb-Roguelike'` — a string code, so `cd_`.
- Each linked source id is a numeric **identifier**, e.g. `id_igdb_genre = 31` —
  so `id_igdb_<dimension>`, never `cd_igdb_<dimension>_id`. A source whose own
  identifier is a string gives a `cd_<source>_<dimension>` instead.
