---
name: explore
description: Use this skill to explore the user's data sources and their shape in Peaka. You can't run any queries on tables for which you don't know the name or shape. You could use this skill for generic questions like when the user asks to "explore my data", "what data do I have", "show my catalogs", "explore my tables", "list schemas", "what's in peaka", "browse my connections", "what tables are available", or wants to understand the structure of their data sources in Peaka.
---

# Explore Data in Peaka

Explore the user's available data sources, schemas, tables, and columns in their Peaka project.

## Exploration Workflow

### Step 1: Fetch Project Metadata

Call `peaka_get_project_metadata` (no parameters) to retrieve the full structure of the project in a single call. The response includes catalogs, their schemas, tables, and columns (with data types).

Use this as the primary source of exploration information. Do not walk the catalog → schema → table → column hierarchy with separate calls when `peaka_get_project_metadata` already provides them.

### Step 2: List Tables (only when caching info is needed)

`peaka_get_project_metadata` does not include the `isCached` / `isCacheable` flags. Only when those properties are required — for example, before invoking the `cache-tables` skill or when the user explicitly asks about cache status — call `peaka_list_tables` with:
- `catalogId` — the catalog identifier
- `schemaName` — the schema name

Scope this call to just the schema(s) actually needed. Do not call it as part of routine exploration.

## Presentation Guidelines

- Group results hierarchically: Catalog > Schema > Table > Columns
- Use tables or structured lists for readability
- Summarize the total counts at each level (e.g., "Found 3 catalogs with 12 tables total")
- Highlight interesting or notable data types and relationships

## After Exploration

Once the user understands (or you understand) their data structure, they may want to query it. Offer to help write and run SQL queries using `peaka_execute_sql_query`.
