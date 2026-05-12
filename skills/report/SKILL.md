---
name: report
description: Generate a report from the user's prompt.
---

# Preflight checks

 1. Make sure you have used the explore skill to understand the user's data. Ideally you can determine which tables and columns should be involved in the query by using explore.
 2. Make sure you have used the cache-tables skill to check and manage table caches and inform the user about the cache status of the tables which should be involved in the query. Caching is required for more accurate results.
 3. Make sure to use the query skill and the query-guide reference to obtain the data required to generate the report.

# Generate Report

Create an HTML report. General approach:

1. **KPI Summary Cards** — top-level numbers with MoM/YoY deltas
2. **Detail Sections** — charts and tables per the report spec
3. **Insight Cards** — contextual narrative explaining what the numbers mean

# Styling

Use a professional dark theme (consistent across all report types):

- Background: `#0f172a` (dark navy)
- Cards: `#1e293b` with `#334155` borders
- Font: Inter (Google Fonts)
- Charts: Chart.js loaded from CDN
- Accent colors: assign consistent colors per division/category
- Use `@media print` rules for PDF-friendly output
