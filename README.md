# Peaka Plugin

Peaka skills plus the Peaka MCP server — explore catalogs/schemas/tables, cache data, and run SQL against connected sources.

## Contents

- `.claude-plugin/plugin.json` — plugin manifest
- `.mcp.json` — Peaka MCP server configuration
- `skills/` — bundled skills (`explore`, `cache-tables`, `query`)

## Installation

Works the same in Claude Code (CLI), Claude Desktop, and Cowork — all use the `/plugin` command.

```
/plugin marketplace add peaka/peaka-plugin
/plugin install peaka@peaka-peaka-plugin
```

Replace `peaka/peaka-plugin` with the actual GitHub `owner/repo` once published.

## Local development

To iterate on the plugin without publishing, point the marketplace at the working directory:

```
/plugin marketplace add /Users/peaka/work/peaka/peaka-plugin
/plugin install peaka@peaka-peaka-plugin
```

Claude Code re-reads the plugin from disk on each session, so edits to `skills/`, `.mcp.json`, or `plugin.json` show up after a restart.
