# SQL Writing Rules

## Scope

These rules apply to the SQL of the flows: the `.sql` files next to the flow
YAML files. They are about the **source text**, not the physical objects, which
are lowercase `snake_case`.

The case folding described here is PostgreSQL's: it folds unquoted identifiers
to lowercase, so `R_ORDER` in the source resolves to the table `r_order`. On
another engine, check how it resolves an unquoted identifier before you apply
rule 2.

## 1. No `*`

The `*` wildcard is **forbidden** in every form. Always list the columns.

1. **`SELECT *`**.
2. **`SELECT alias.*`**, also in a CTE that loads a source table. It ties the
   transformation to every upstream column: a new or renamed upstream column
   changes the result without any edit of this SQL.
3. **`COUNT(*)`**: use `COUNT(1)`.

**FORBIDDEN**:

```sql
WITH ORDERS AS (
    SELECT O.*, EXTRACT(YEAR FROM O.TS_ORDERED)::INT AS YR_ORDERED
    FROM SALES.V_REFINED_ORDER O
)

SELECT YR_ORDERED, COUNT(*) AS NB_ORDERS FROM ORDERS GROUP BY YR_ORDERED;
```

**CORRECT**:

```sql
WITH ORDERS AS (
    SELECT
          O.ID_ORDER
        , EXTRACT(YEAR FROM O.TS_ORDERED)::INT AS YR_ORDERED
    FROM SALES.V_REFINED_ORDER O
)

SELECT YR_ORDERED, COUNT(1) AS NB_ORDERS FROM ORDERS GROUP BY YR_ORDERED;
```

List exactly the columns that are used downstream, plus the computed ones.

## 2. Uppercase identifiers, functions and keywords

Write in **UPPER CASE**:

- column, table, view, schema and database names: `ID_ORDER`, `SALES.R_ORDER`
- function names: `COALESCE`, `EXTRACT`, `JSONB_ARRAY_ELEMENTS_TEXT`
- keywords: `SELECT`, `FROM`, `LEFT JOIN`, `GROUP BY`

**Never** change the case of these, it carries meaning:

- string literals: `'shipped'`
- JSON keys: `->>'name'`
- regex patterns: `'^[a-z]+$'`
- quoted identifiers: `"MixedCaseColumn"`

**FORBIDDEN**:

```sql
select id_order, cd_order_status
from sales.r_order
where cd_order_status = 'SHIPPED';         -- the literal changed case too
```

**CORRECT**:

```sql
SELECT
      ID_ORDER
    , CD_ORDER_STATUS
FROM SALES.R_ORDER
WHERE CD_ORDER_STATUS = 'shipped';         -- the literal keeps its case
```

## 3. Guard the casts of text values

A regex that checks the **shape** of a text value is necessary before a cast to
a stricter type, and not sufficient. One row that passes the regex and fails the
cast aborts the whole batch, and the flow fails. A full refresh casts every row
again, so it is the most exposed.

- `^\d{4}-\d{2}-\d{2}$` accepts the year `0000` and `2024-02-31`.
- `^\d+$` accepts a number too large for `INT`.

Guard the **value** too, so that a bad value becomes `NULL`.

**FRAGILE**:

```sql
CASE WHEN RELEASE_DATE ~ '^\d{4}-\d{2}-\d{2}$' THEN RELEASE_DATE::DATE END
CASE WHEN EMPLOYEES ~ '^\d+$' THEN EMPLOYEES::INT END
```

**CORRECT**:

```sql
-- Date between 1900 and 2099 that exists in the calendar
CASE
  WHEN RELEASE_DATE ~ '^(19|20)\d{2}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$' THEN
    CASE
      WHEN RIGHT(RELEASE_DATE, 2)::INT <= EXTRACT(
        DAY FROM (LEFT(RELEASE_DATE, 7) || '-01')::DATE + INTERVAL '1 month - 1 day'
      )
      THEN RELEASE_DATE::DATE
    END
END AS DT_RELEASE

-- At most 9 digits always fit an INT
CASE WHEN EMPLOYEES ~ '^\d{1,9}$' THEN EMPLOYEES::INT END AS NB_EMPLOYEES
```

The nested `CASE` matters: it compares the day with the last day of the month
only once the shape is known to be right.
