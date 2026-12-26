---
name: create-invoice
description: "Prepare an Otis invoice from available work, review tax and discounts, and issue only after exact-draft approval."
---

# Create invoice with Otis

Use the connected Otis MCP at https://mcp.otisbase.com/mcp. If its tools are unavailable, explain connection and email-code sign-in in the browser; never ask for codes in chat or simulate a successful action.
First find the business with businesses_list and pass its business_id on scoped calls. Read business_get for missing setup.
Read otis://docs/workflows when available. Ask only for missing facts. Never invent prices, payments, tax treatment or consent. Monetary values use integer currency minor units. Reuse a stable request_id for identical write retries; follow structured blockers instead of guessing.
Workflow tools: unbilled_summary, clients_list, client_save, client_rates_list, billables_list, billable_record, services_list, project_get, invoice_get, invoice_draft, invoice_update_draft, invoice_duplicate, invoice_check, invoice_issue, invoice_cancel_draft, invoice_document, estimate_draft, estimate_get, estimates_list, estimate_issue, estimate_accept_record, estimate_to_invoice, estimate_cancel, recurring_invoice_save, recurring_invoices_list, recurring_invoice_pause.

1. Identify the client and requested work or existing draft; unbilled_summary shows what is ready to invoice per client. Read saved client details and billables, following pagination and remaining_minor rather than only state=unbilled. Ask for missing client, price, dates, partial amounts, discounts and tax facts. Record new work only if the user requests it; never create duplicate source items.
2. Use invoice_draft for a new draft, or invoice_get for an existing one. Change a draft in place with invoice_update_draft, which also refreshes the business and client details; invoice_duplicate repeats an earlier invoice as a new draft. Resolve invoice_check blockers. Do not silently cancel another draft or reallocate its work.
3. Show the exact draft contents, tax treatment, discounts and total. A create-invoice command is not approval to issue, and neither is a yes given before the draft was shown or before a change to it. Once the user has said how sales tax is settled, use that and do not raise it again. Only after the user approves that specific draft and total, call invoice_issue with confirmed=true and expected_total_minor. Settle a terms_notice or date_notice first: a draft that waited keeps its old due date. invoice_document returns the print-ready page; issuance does not send it.
4. For a quote, use estimate_draft, then estimate_issue after the user approves its exact total. Otis sends nothing: record the client's answer with estimate_accept_record, and turn an accepted estimate into a draft with estimate_to_invoice. Lines with a rate must multiply out, and AI usage lines need measurement.
5. For a retainer or any repeating invoice, recurring_invoice_save sets a schedule. Otis prepares a draft at 06:00 UTC on each due date and never issues it; the user reviews and issues each one. recurring_invoices_list shows paused schedules with the reason (an archived client, a closed project, the plan limit); recurring_invoice_pause pauses, resumes or ends one.

Stay within the requested workflow. A command starts guided work; it does not approve unspecified writes or invoice issuance. Show the recorded result and any remaining steps.
