---
name: query
description: Answer the user prompt by querying Peaka.
---

# Query Peaka

Use the "peaka_execute_sql_query" tool to execute queries in Peaka.

## Prerequisites

Before running a query, make sure that:
1. You used the List Queries tool to see the queries the user has already saved in Peaka. If there is a saved query that matches our needs then you don't need to look for the rest of the prerequisites. This is only for SAVED QUERIES. If there is no saved query that matches our needs then we will create our own query in the following steps.
2. You have used the Explore skill to understand the shape of the user's data in Peaka.
3. You have identified the tables of interest - which tables need to be involved in the final query.
4. For each of the tables of interest, check the cache status. The "List Tables" tool result includes `isCached` and `isCacheable` for all tables. For tables that are going to be involved in the query, which are not cached, and are cacheable, use the Cache Tables skill for them.

## Execute the Query

If a saved query answers the user's request, run it with `peaka_execute_query` and its query ID.

Otherwise, read the query guide in this skill's references folder, then run Trino SQL with
`peaka_execute_sql_query`.

## Read the Result

An answer holds one page of rows: `columns`, `rows` (values as strings or `null`) and `returnedRows`.
When more rows follow, it also has a `cursor` and a `note`.

- For totals, counts and rankings, aggregate in SQL. Do not add up rows across pages.
- Select only the columns you need; wide rows mean fewer rows per answer.
- When the rows themselves are needed, call `peaka_read_query_page` with the cursor until no cursor
  comes back. The query is not run again. Do not page with `LIMIT`/`OFFSET`.
- If the answer has `ranAs`, Peaka rewrote your SQL to Trino; use `ranAs` for follow-up queries.

The query guide lists the other answer fields and the page-size options.
