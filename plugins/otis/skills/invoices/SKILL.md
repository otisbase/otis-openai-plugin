---
name: invoices
description: "Review Otis drafts, issued invoices and recorded balances, or cancel a specifically requested draft."
---

# Invoices with Otis

Use the connected Otis MCP at https://mcp.otisbase.com/mcp. If its tools are unavailable, explain connection and email-code sign-in in the browser; never ask for codes in chat or simulate a successful action.
First find the business with businesses_list and pass its business_id on scoped calls. Read business_get for missing setup.
Read otis://docs/workflows when available. Ask only for missing facts. Never invent prices, payments, tax treatment or consent. Monetary values use integer currency minor units. Reuse a stable request_id for identical write retries; follow structured blockers instead of guessing.
Workflow tools: invoices_list, invoice_get, invoice_check, invoice_cancel_draft, invoice_void, credit_note_issue, credit_notes_list, credit_note_get, invoice_mark_sent, invoice_reminder_record, late_fee_add, invoice_document, receivables_summary, aging_report, dashboard_summary, revenue_report, profitability_report, tax_report, records_search, record_history.

1. Read and paginate invoices, then inspect the selected invoice or its readiness with invoice_get and invoice_check. Balances reflect reported payments, not verified bank activity. dashboard_summary gives the business at a glance; receivables_summary and aging_report show who owes what and how late; revenue_report, profitability_report (scope business for the whole business, basis cash or issued) and tax_report cover a period; record_history shows how a record changed.
2. Cancel only a specifically requested unissued draft with its reason; explain released reservations. An issued invoice is never rewritten. Void it with invoice_void only while it has no payments, credit notes or applied credit; it keeps its number and its work becomes unbilled again. Otherwise correct it with credit_note_issue, after the user approves the exact amount; credit beyond the balance becomes client credit.
3. Otis sends nothing; say so once, not with every invoice. invoice_mark_sent and invoice_reminder_record record what the user says they sent, so do not keep asking, and late_fee_add adds a fee as new work for the next invoice. Creating or issuing an invoice uses the create-invoice workflow with separate exact-draft approval. Reporting a payment uses the payments workflow.

Stay within the requested workflow. A command starts guided work; it does not approve unspecified writes or invoice issuance. Show the recorded result and any remaining steps.
