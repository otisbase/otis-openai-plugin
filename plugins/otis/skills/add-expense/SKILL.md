---
name: add-expense
description: "Record or correct an Otis expense, optionally billable to a client."
---

# Add expense with Otis

Use the connected Otis MCP at https://mcp.otisbase.com/mcp. If its tools are unavailable, explain connection and email-code sign-in in the browser; never ask for codes in chat or simulate a successful action.
First find the business with businesses_list and pass its business_id on scoped calls. Read business_get for missing setup.
Read otis://docs/workflows when available. Ask only for missing facts. Never invent prices, payments, tax treatment or consent. Monetary values use integer currency minor units. Reuse a stable request_id for identical write retries; follow structured blockers instead of guessing.
Workflow tools: clients_list, expenses_list, expense_get, expense_record, expense_delete, expense_categories_list, expense_report, import_preview, import_commit.

1. Collect vendor, category, description, date and cost. Ask whether the expense belongs to a client and whether it should be billable; cost and billable amount are separate facts. When the user mentions them, record when and how it was paid or that it is unpaid and when it is due, what it was for, and the vendor's entity and W-9 status in their own fields. Do not ask for all of these every time, and never record a tax ID. Inspect prior records if this might be an edit or duplicate.
2. Use expense_record with expense_id for an edit. A billable_amount_minor creates or updates one linked billable atomically; do not call billable_record for it again. Keep one spelling per vendor; when similar_vendors is in the answer, ask if it is the same vendor. Preserve required existing values during replacement. expense_delete removes an expense whose billable no invoice holds. Use expense_categories_list to keep categories consistent. Save several expenses given at once together with one import_commit call (kind expenses) instead of one call each. Report what was saved; references are links, not uploaded attachments.
3. To import expenses, show import_preview and call import_commit only after the user approves; duplicates are skipped unless the user asks. expense_report summarises costs by category or vendor and period, lists unpaid bills and possible duplicates, and with group_by vendor lists the payees a US business may owe a Form 1099. Those are candidates for the user's accountant; name what needs_a_fact is missing instead of guessing.

Stay within the requested workflow. A command starts guided work; it does not approve unspecified writes or invoice issuance. Show the recorded result and any remaining steps.
