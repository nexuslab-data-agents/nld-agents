---
name: guide-field-conventions
description: >
  NLD data conventions for fields — column naming prefixes (cd_, ds_, dt_, ts_,
  fl_, nb_, yr_, id_, num_, amt_, val_) and field characterisations (record lifecycle tracking,
  logical deletion, source tracking, UPSERT behavior control).
user-invocable: false
---

# Guide: Field Conventions

Reference for NLD field-level data conventions — column naming and field
characterisations.

## When to Use

Activate this guide when the agent is:
- Naming new columns in a structure YAML
- Adding or modifying field characterisations in field templates
- Working with record lifecycle tracking fields (ts_inserted_at, ts_updated_at)
- Working with logical deletion fields (fl_deleted, ts_deleted_at)
- Working with UPSERT behavior (exclude_from_upsert_match, exclude_from_upsert_update)
- Deciding whether a column holds personal data and must be marked `sensitive`

## Documentation

| Document | Path |
|----------|------|
| Field naming convention | `${CLAUDE_PLUGIN_ROOT}/docs/field/field-naming-convention.md` |
| Field characterisations | `${CLAUDE_PLUGIN_ROOT}/docs/field/field-characterisation.md` |

### Key Topics

**Column naming** — all columns use semantic prefixes:
- `cd_` (code), `ds_` (description/string), `dt_` (date), `ts_` (timestamp)
- `fl_` (flag/boolean; `fl_deleted` may also be BIGINT or INT), `nb_` (count), `yr_` (year), `id_` (numeric identifier), `num_` (number)
- `amt_` (monetary amount), `val_` (score or rating)
- **`id_` vs `cd_`**: a field is never both. `id_<entity>` = a purely technical identifier, always numeric. `cd_<x>` = an identifier or code held as a string, readable by a human or technical (slug, category, UUID, postal code). Neither takes an `_id` suffix: `cd_<x>_id` and `id_<x>_id` are invalid. In a referential the composite key is a code (`cd_genre = 'igdb-31'`) and each numeric source id is `id_igdb_genre`.
- **Full word of a prefix**: allowed only with that prefix. `cd_postal_code` is valid; `cd_street_number` is not (`number` goes with `num_`: `num_street`). Exception: `ds_` is generic and may hold any word (`ds_release_date_src` is valid)
- **Arrays**: element prefix + plural name (`id_genres` for numeric ids, `cd_genres` for string codes)
- Source/Landing/Raw layers keep original source names (no prefix, no translation)
- Refined layer is the translation boundary — all names in English with prefixes; the root dictionary is in English, the dictionary of a source's namespace in the language of the source
- Source timestamps must map to template fields (`ts_src_inserted_at`, `ts_src_updated_at`), never custom columns

**Field characterisations** — technical ones live in field templates, business ones (the common set of `nld-core-usage:guide-structures`) on the field in the structure file:
- Record lifecycle: `rec_insert_tst`, `rec_insert_by`, `rec_last_update_tst`, `rec_last_update_by`
  (the framework never fills the two `_by` columns, but it keeps `rec_insert_by`
  out of the UPSERT `UPDATE SET`)
- Logical deletion: `rec_deletion_flag`, `rec_deletion_tst`, `rec_deletion_by`; `fl_deleted` is BIGINT, INT or BOOLEAN, each with its own default and filter
- Source tracking: `rec_source_extraction_tst`, `rec_source_insert_tst`, `rec_source_last_update_tst`
- Data format: `epoch_ms` (timestamp as Unix epoch milliseconds)
- UPSERT control: `exclude_from_upsert_match`, `exclude_from_upsert_update`
- Governance: `sensitive` — personal or sensitive data, masked by nld in every output that shows or persists row values (audits, `nld docs`, quality results); mark it in every layer the column reaches; on Snowflake the deploy attaches the `masking_policy` attribute's policy (or the namespace default) to the column; never quote one of its values in a markdown file

## Cross-References

- The prefixes here name a **column** by its content type (`cd_`, `ds_`, …). The
  prefix that names a whole **table** by its type — `R_`/`F_`/`M_` (business),
  `DIM_`/`DTM_` (consumer), `P_` parameter, `W_` work, `T_` technical, `DQ_`
  data quality — is a
  separate convention. Don't stop at column prefixes: for `p_` (a
  manually-curated parameter / mapping table) and the rest, see "Structure naming
  by type" in the `guide-structure-conventions` skill.
- For structure-level conventions (characterisations, ordering, templates), see
  the `guide-structure-conventions` skill.
