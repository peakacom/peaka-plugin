# Peaka Query Guide

Reference for writing and running queries through the Peaka MCP tools. Peaka uses **Trino's ANSI SQL compliant query engine** — all SQL must follow Trino syntax.

## SQL Dialect: Trino

Peaka runs on Trino (formerly PrestoSQL). This means:

- Standard ANSI SQL with Trino extensions
- Table references use three-part naming: `"catalog"."schema"."table"`
- Double quotes for identifiers (not backticks)
- Trino functions and operators (not MySQL/PostgreSQL-specific ones)
- Date/time functions follow Trino conventions

## Table Referencing

Every table in Peaka is addressed as `catalog.schema.table`:

```sql
-- Raw ServiceTitan tables
SELECT * FROM "servicetitan_abc123"."crm"."leads"
SELECT * FROM "servicetitan_abc123"."accounting"."invoices"
SELECT * FROM "servicetitan_abc123"."job_planning"."jobs"

-- Semantic layer tables (Peaka queries)
SELECT * FROM "investor_report"."monthly"."monthly_revenue"

-- General pattern
SELECT * FROM "{catalogName}"."{schemaName}"."{tableName}"
```

The `catalogName` for raw ServiceTitan data is auto-discovered by the explore skill and stored in `metadata.json` under `catalogs.servicetitan[].id`. You never need to hardcode it — read it from metadata. For semantic layers, it's the query catalog name (e.g., `investor_report`), also stored in `catalogs.semantic_layers[]`.

## Running Queries Through the Peaka MCP

### Ad hoc SQL: `peaka_execute_sql_query`

Pass the project ID and raw Trino SQL:

```json
{
  "projectId": "AbC12345",
  "query": "SELECT division, SUM(total) AS revenue FROM \"st_cat\".\"accounting\".\"invoices\" GROUP BY division ORDER BY revenue DESC"
}
```

If the SQL is not valid Trino (for example PostgreSQL `::` casts), Peaka rewrites it to Trino, runs it,
and returns the SQL it ran as `ranAs`. Use `ranAs` for follow-up queries.

### Saved queries: `peaka_execute_query`

Find the ID with `peaka_list_queries`, then pass `projectId` and `queryId`. The answer has the same shape.

### Saving a query: `peaka_create_query`

```json
{
  "displayName": "Monthly Revenue by Division",
  "inputQuery": "SELECT division, report_month, SUM(total_revenue) AS revenue FROM \"investor_report\".\"monthly\".\"monthly_revenue\" GROUP BY division, report_month ORDER BY report_month DESC",
  "queryType": "PLAIN"
}
```

- `queryType`: `PLAIN` (default) or `MATERIALIZED`
- `schedule` (MATERIALIZED only): `{"type": "interval", "repeatDuration": "PT6H"}` with an ISO-8601 duration
  (`PT15M`, `PT6H`, `P1D`), or `{"type": "cron", "cronExpression": "0 0 * * *", "timezone": "UTC"}`.

Materialized queries are stored and refreshed on a schedule, which suits expensive aggregations.

## Reading the Answer

```json
{
  "columns": [{"name": "division", "type": "varchar"}, {"name": "revenue", "type": "bigint"}],
  "rows": [["HVAC", "1250000"], ["Plumbing", "830000"]],
  "returnedRows": 2
}
```

- `rows` is an array of arrays in `columns` order. Every value is a string or `null`; convert by the column
  `type` (`"1250000"` for a `bigint`, `"2.5"` for a `double`). JSON and array columns arrive as JSON text.
- `returnedRows` counts the rows in this answer, not in the whole result.

When more rows follow, the answer also has:

- `cursor`: pass it to `peaka_read_query_page` (with the same `projectId`) for the next page.
- `note`: says that the rows are not the whole result.

Other fields that may appear:

| Field | Meaning |
|---|---|
| `running: true` | The query has no rows yet. Call `peaka_read_query_page` with the cursor. |
| `truncatedCells`, `cellsCutTo` | Long values were cut to `cellsCutTo` characters. Select fewer columns to see more of them. |
| `tooLarge: true` | One row does not fit an answer. Select fewer or shorter columns. |
| `ranAs` | The Trino SQL Peaka ran in place of yours. |

### Page size

One answer holds up to `pageSize` rows (500 by default, at most 10,000) within the connection's answer size
(40,000 characters by default). Wide rows mean fewer rows per answer. `maxChars` asks for a smaller answer;
it cannot raise the connection's limit.

### Large results

1. **Aggregate in SQL first.** For totals, counts, or rankings, use `COUNT`, `SUM` and `GROUP BY`; never add
   up rows across pages yourself.
2. **Select only the columns you need.** `SELECT *` on wide tables returns only a few rows per answer.
3. **Page when the rows themselves are needed.** Call `peaka_read_query_page` with the last cursor until no
   cursor comes back. Read pages in order and within 5 minutes of each other. The query runs once; pages do
   not re-run it, so do not use `LIMIT`/`OFFSET` to page.
4. Once the next page is read, earlier cursors stop working. A passed or expired cursor returns an error;
   run the query again.

## Trino SQL Reference

### SELECT Syntax

```sql
SELECT [ ALL | DISTINCT ] column_expression [, ...]
FROM "catalog"."schema"."table"
[ JOIN "catalog"."schema"."table2" ON condition ]
[ WHERE condition ]
[ GROUP BY expression [, ...] ]
[ HAVING condition ]
[ ORDER BY expression [ ASC | DESC ] [ NULLS { FIRST | LAST } ] [, ...] ]
[ LIMIT count ]
[ OFFSET count ]
```

### Joins

```sql
-- Inner join
SELECT j.id, i.total
FROM "st_cat"."job_planning"."jobs" j
INNER JOIN "st_cat"."accounting"."invoices" i ON j.id = i.jobId

-- Left join (keep all jobs even without invoices)
SELECT j.id, COALESCE(i.total, 0) as revenue
FROM "st_cat"."job_planning"."jobs" j
LEFT JOIN "st_cat"."accounting"."invoices" i ON j.id = i.jobId

-- Supported: INNER, LEFT OUTER, RIGHT OUTER, FULL OUTER, CROSS
```

### Aggregations

```sql
-- Common aggregate functions
SELECT
    COUNT(*) as total_jobs,
    COUNT(DISTINCT technicianId) as unique_techs,
    SUM(total) as total_revenue,
    AVG(total) as avg_ticket,
    MIN(createdOn) as first_job,
    MAX(createdOn) as last_job
FROM "st_cat"."job_planning"."jobs"

-- Group by with rollup
SELECT division, report_month, SUM(revenue)
FROM "ir"."monthly"."monthly_revenue"
GROUP BY ROLLUP (division, report_month)
```

### Date/Time Functions (Trino-specific)

```sql
-- Current date/time
SELECT CURRENT_DATE, CURRENT_TIMESTAMP

-- Date arithmetic (Trino uses INTERVAL keyword)
SELECT * FROM "st_cat"."crm"."leads"
WHERE CAST(createdOn AS date) >= CURRENT_DATE - INTERVAL '30' DAY

-- Extract parts
SELECT EXTRACT(YEAR FROM CAST(createdOn AS date)) as year,
       EXTRACT(MONTH FROM CAST(createdOn AS date)) as month
FROM "st_cat"."accounting"."invoices"

-- Date formatting
SELECT DATE_FORMAT(CAST(createdOn AS timestamp), '%Y-%m') as month_key
FROM "st_cat"."crm"."leads"

-- Date truncation
SELECT DATE_TRUNC('month', CAST(completedOn AS date)) as month_start
FROM "st_cat"."job_planning"."jobs"
```

### String Functions

```sql
CONCAT(first_name, ' ', last_name)    -- String concatenation
LOWER(status)                          -- Lowercase
UPPER(name)                            -- Uppercase
TRIM(description)                      -- Remove whitespace
SUBSTR(phone, 1, 3)                    -- Substring
LENGTH(name)                           -- String length
REPLACE(source, 'old', 'new')         -- Replace
CAST(amount AS VARCHAR)                -- Type cast to string
```

### Numeric Functions

```sql
ROUND(total / 100.0, 2)              -- Round to 2 decimals
ABS(change_amount)                     -- Absolute value
CEIL(ratio)                            -- Round up
FLOOR(ratio)                           -- Round down
COALESCE(total, 0)                     -- Null handling
NULLIF(denominator, 0)                 -- Avoid division by zero

-- Safe division pattern
SELECT ROUND(
    CAST(SUM(sold_jobs) AS DOUBLE) / NULLIF(SUM(total_estimates), 0) * 100, 1
) as close_rate
```

### Conditional Logic

```sql
-- CASE statement
SELECT
    CASE
        WHEN total > 10000 THEN 'Large'
        WHEN total > 2000 THEN 'Medium'
        ELSE 'Small'
    END as job_size
FROM "st_cat"."job_planning"."jobs"

-- COALESCE for defaults
SELECT COALESCE(division, 'Unassigned') as division
FROM "st_cat"."job_planning"."business_units"

-- IF shorthand
SELECT IF(status = 'Completed', total, 0) as completed_revenue
```

### Window Functions

```sql
-- Running total
SELECT report_month, revenue,
    SUM(revenue) OVER (ORDER BY report_month) as running_total
FROM "ir"."monthly"."monthly_revenue"

-- Month-over-month change
SELECT report_month, revenue,
    LAG(revenue) OVER (ORDER BY report_month) as prev_month,
    revenue - LAG(revenue) OVER (ORDER BY report_month) as mom_change
FROM "ir"."monthly"."monthly_revenue"

-- Rank
SELECT technician_name, total_revenue,
    RANK() OVER (ORDER BY total_revenue DESC) as revenue_rank
FROM tech_summary
```

### Common Table Expressions (CTEs)

```sql
WITH monthly AS (
    SELECT
        DATE_TRUNC('month', CAST(completedOn AS date)) as month,
        SUM(total) as revenue,
        COUNT(*) as job_count
    FROM "st_cat"."accounting"."invoices"
    WHERE CAST(completedOn AS date) >= DATE '2025-01-01'
    GROUP BY DATE_TRUNC('month', CAST(completedOn AS date))
),
prior_year AS (
    SELECT
        DATE_TRUNC('month', CAST(completedOn AS date)) as month,
        SUM(total) as revenue
    FROM "st_cat"."accounting"."invoices"
    WHERE CAST(completedOn AS date) >= DATE '2024-01-01'
      AND CAST(completedOn AS date) < DATE '2025-01-01'
    GROUP BY DATE_TRUNC('month', CAST(completedOn AS date))
)
SELECT
    m.month,
    m.revenue as current_revenue,
    p.revenue as prior_revenue,
    ROUND((m.revenue - p.revenue) / NULLIF(p.revenue, 0) * 100, 1) as yoy_growth_pct
FROM monthly m
LEFT JOIN prior_year p ON EXTRACT(MONTH FROM m.month) = EXTRACT(MONTH FROM p.month)
ORDER BY m.month
```

## Common Trino Gotchas

- **Double quotes for identifiers**, not backticks: `"schema"."table"` not `` `schema`.`table` ``
- **Single quotes for strings**: `WHERE status = 'Active'`
- **CAST is required** for date comparisons on string columns: `CAST(createdOn AS date)`
- **INTERVAL syntax**: `INTERVAL '30' DAY` not `INTERVAL 30 DAY`
- **No LIMIT without ORDER BY warning**: Trino allows it, but results are non-deterministic
- **Division returns integer by default**: Use `CAST(x AS DOUBLE) / y` for decimal results
- **BOOLEAN literals**: `TRUE` / `FALSE`, not `1` / `0`
- **NULL handling**: Use `IS NULL` / `IS NOT NULL`, not `= NULL`
- **No ILIKE**: Use `LOWER(col) LIKE '%pattern%'` instead
- **Array access**: Trino arrays are 1-indexed, not 0-indexed
