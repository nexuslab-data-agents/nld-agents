---
name: guide-sql-conventions
description: >
  SQL writing rules for NLD flows (the .sql files): no `*` in any form (SELECT *,
  alias.*, COUNT(*) → COUNT(1)), uppercase identifiers, functions and keywords
  (string literals, JSON keys, regex patterns and quoted identifiers keep their
  case), and casts of text values guarded on the value, not only the shape. Use
  when writing or reviewing the SQL of a flow.
user-invocable: false
---

# Guide: SQL Conventions

Reference for the NLD rules on the SQL source text of the flows.

## When to Use

Activate this guide when the agent is:
- Writing or editing the `.sql` file of a flow
- Reviewing a flow SQL change
- Casting text source columns

## Documentation

| Document | Path |
|----------|------|
| SQL writing rules | `${CLAUDE_PLUGIN_ROOT}/docs/sql/sql-conventions.md` |

### Key Topics

- **No `*`** — list the columns, and use `COUNT(1)`.
- **Uppercase** — identifiers, functions and keywords; literals, JSON keys, regex patterns and quoted identifiers keep their case.
- **Guarded casts** — check the value of a text before the cast, not only its shape.

## Cross-References

- For column naming, see the `guide-field-conventions` skill.
- For the layers the flows move data between, see the `guide-data-layers` skill.
