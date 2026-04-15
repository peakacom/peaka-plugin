---
name: discover
description: Use this skill to discover the user's data sources and their shape in Peaka. You can't run any queries on tables for which you don't know the name or shape. You could use this skill for generic questions like when the user asks to "discover my data", "what data do I have", "show my catalogs", "explore my tables", "list schemas", "what's in peaka", "browse my connections", "what tables are available", or wants to understand the structure of their data sources in Peaka.
---

# Discover Data in Peaka

Explore the user's available data sources, schemas, tables, and columns in their Peaka project using a top-down discovery workflow.

## Discovery Workflow

Follow these steps in order. At each level, present results clearly and ask if the user wants to drill deeper.

### Step 1: List Catalogs

Call `peaka_list_catalogs` (no parameters) to retrieve all available catalogs in the project. Catalogs represent connected data sources (databases, SaaS integrations, APIs, etc.). Present each catalog with its name, type, and connection info.

### Step 2: List Schemas

For catalogs the user is interested in, call `peaka_list_schemas` with:
- `catalogId` — the catalog identifier from Step 1

Present the available schemas within each selected catalog.

### Step 3: List Tables

For schemas the user wants to explore, call `peaka_list_tables` with:
- `catalogId` — the catalog identifier
- `schemaName` — the schema name from Step 2

Present the available tables within each selected schema.

### Step 4: List Columns

For specific tables, call `peaka_list_columns` with:
- `catalogId` — the catalog identifier
- `schemaName` — the schema name
- `tableName` — the table name from Step 3

Present each column with its name, data type, and any constraints.

## Presentation Guidelines

- Group results hierarchically: Catalog > Schema > Table > Columns
- Use tables or structured lists for readability
- Summarize the total counts at each level (e.g., "Found 3 catalogs with 12 tables total")
- Highlight interesting or notable data types and relationships

## After Discovery

Once the user understands their data structure, they may want to query it. Offer to help write and run SQL queries using `peaka_execute_sql_query`. Remind them that table references in queries must include catalog and schema prefixes wrapped in double quotes.
