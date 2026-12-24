---
name: export
description: "Export Otis records or audit history as paginated JSON, or import clients, work and expenses from another tool after a preview."
---

# Export with Otis

Use the connected Otis MCP at https://mcp.otisbase.com/mcp. If its tools are unavailable, explain connection and email-code sign-in in the browser; never ask for codes in chat or simulate a successful action.
First find the business with businesses_list and pass its business_id on scoped calls. Read business_get for missing setup.
Read otis://docs/workflows when available. Ask only for missing facts. Never invent prices, payments, tax treatment or consent. Monetary values use integer currency minor units. Reuse a stable request_id for identical write retries; follow structured blockers instead of guessing.
Workflow tools: records_export, import_preview, import_commit.

1. Ask which record kinds to export; records_export lists every kind it offers, including invoices, payments, credit notes, credits, estimates, projects, recurring schedules and the audit trail. Use records_export for each selected kind and follow next_offset until null; do not silently present one page as the whole export.
2. Keep the selected business clear and preserve recorded values and currency. State which kinds were exported and any incomplete pages. Exports are not transactional backups, and Otis does not restore a business from one.
3. To import from another tool, map its rows to clients, work or expenses (up to 200 rows a call) and show import_preview: new rows, likely duplicates and rows to fix. Call import_commit with the same rows only after the user approves; it saves valid rows, skips duplicates unless asked, and reports each row it could not save.

Stay within the requested workflow. A command starts guided work; it does not approve unspecified writes or invoice issuance. Show the recorded result and any remaining steps.
