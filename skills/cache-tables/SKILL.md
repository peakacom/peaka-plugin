---
name: cache-tables
description: Use this skill when the user asks to "cache a table", "cache my data", "speed up queries", "enable caching", or when you need to cache tables before running a query. Prerequisites — you must already know which tables need caching (their catalogId, schemaName, tableName) and their isCacheable/isCached status from a prior peaka_list_tables call.
---

# Cache Tables in Peaka

Cache tables in the user's Peaka project to improve query performance and ensure complete results. Some data sources (especially SaaS connectors) return limited results unless their tables are cached first.

## Prerequisites

Before using this skill, you must know which tables are of interest for the query the user wants to execute or be explicitly asked to cache the table(s) by the user.

Before using this skill, you must already have the table information from a prior `peaka_list_tables` call. Each table in that response includes:
- **`isCacheable`** — whether the table supports caching
- **`isCached`** — whether the table is currently cached

Only proceed with caching for tables where `isCacheable: true` and `isCached: false`. If a table is already cached or not cacheable, skip it.

## Caching Workflow

### Step 1: Start Caching

Call `peaka_create_cache` for each table that needs caching:
- `catalogId` — the catalog identifier
- `schemaName` — the schema name
- `tableName` — the table name

If multiple tables need caching, call `peaka_create_cache` for each one. Inform the user that caching has started and that it is a long-running operation.

### Step 2: Poll for Completion

Caching is asynchronous and can take time depending on the data size. After starting a cache, poll for its status by calling `peaka_get_cache_statuses` (no parameters) approximately every **10 seconds** until the status reaches a terminal state.

The possible cache status values are:
- **`RUNNING`** — caching is in progress (keep polling)
- **`NOT_INITIALIZED`** — should not be possible in this state (since a call to start cache was already made)
- **`COMPLETED`** — caching finished successfully
- **`FAILED`** — caching encountered an error
- **`CANCELLED`** — caching was cancelled
- **`DELETED`** — cache was removed

**Terminal states:** `COMPLETED`, `FAILED`, `CANCELLED`, `DELETED`, `NOT_INITIALIZED`
**Non-terminal states:** `RUNNING` — continue polling every ~10 seconds

While polling, keep the user informed of progress. When `peaka_get_cache_statuses` returns execution history or progress info, relay that to the user.

### Step 3: Report Result

- **On `COMPLETED`:** Inform the user that the table is cached and ready for querying.
- **On `FAILED`:** Report the failure and suggest the user check the data source connection or try again.
- **On `CANCELLED` / `DELETED`:** Inform the user that the caching did not complete.

When monitoring multiple tables, report status for each table as they individually reach terminal states.
