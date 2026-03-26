---
name: query
description: Answer to user prompt by querying Peaka.
---

# Query Peaka

Use the "peaka_execute_sql_query" tool to execute queries in Peaka.

## Prerequisites

Before running a query, make sure that:
1. You used the List Queries tool to see the queries the user has already saved in Peaka. If there is a saved query that matches our needs then you don't need to look for the rest of the prerequisites. This is only for SAVED QUERIES. If there is no saved query that matches our needs then we will create our own query in the following steps.
2. You have used the Discover skill to understand the shape of the user's data in Peaka.
3. You have identified the tables of interest - which tables need to be involved in the final query.
4. For each of the tables of interest, check the cache status. The "List Tables" tool result includes `isCached` and `isCacheable` for all tables. For tables that are going to be involved in the query, which are not cached, and are cacheable, use the Cache Data skill for them.

## Execute the Query

If you have identified a saved query that answers the user's request, use the Execute Query tool with the query id.

Otherwise use the Execute SQL Query tool. Make sure to take a look at the query guide before constructing your query, it's in the references folder of this skill.

## Generate an artifact

Create an HTML report that follows the style:

- Background: `#0f172a` (dark navy)
- Cards: `#1e293b` with `#334155` borders
- Font: Inter (Google Fonts)
- Charts: Chart.js loaded from CDN
- Accent colors: assign consistent colors per division/category
- Use `@media print` rules for PDF-friendly output
