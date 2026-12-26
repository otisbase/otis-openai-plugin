---
name: bill-unbilled-work
description: "Find work recorded in Otis that was never invoiced, show it by client, and turn it into invoices, each issued only after the user approves its exact draft."
---

# Bill unbilled work with Otis

Use the connected Otis MCP at https://mcp.otisbase.com/mcp. If its tools are unavailable, explain connection and email-code sign-in in the browser; never ask for codes in chat or simulate a successful action.
First find the business with businesses_list and pass its business_id on scoped calls. Read business_get for missing setup.
Read otis://docs/workflows when available. Ask only for missing facts. Never invent prices, payments, tax treatment or consent. Monetary values use integer currency minor units. Reuse a stable request_id for identical write retries; follow structured blockers instead of guessing.
Workflow tools: unbilled_summary, billables_list, invoices_list, invoice_get, client_get, client_rates_list, timers_list, timer_stop, tax_rates_list, tax_guide, invoice_draft, invoice_update_draft, invoice_cancel_draft, invoice_check, invoice_issue, invoice_document.

1. Answer "what haven't I billed?" first. Call unbilled_summary: amount_minor is what no draft or invoice holds, reserved_minor is what open drafts already hold. Then read the items with billables_list for each client, following next_offset until it is null, and count remaining_minor, not amount_minor: a partly billed item has only its remainder left. Name what unbilled_summary leaves out: timers_not_recorded (time without a rate) and budgets_not_recorded (the part of a fixed price nobody recorded yet).
2. Show a short list, largest amount first: client, hours still to bill (hours_to_bill), amount, and the oldest day of work. Give the total and, apart from it, what waits on open drafts. Do not add the two together. Ask which clients to bill, unless the user already said.
3. For each chosen client, check what is there before drafting: an open draft for the same client (invoices_list with status draft), payment terms and email (client_get), and the tax treatment used on their last issued invoice. If a draft already holds work, offer to finish it. Ask for the tax treatment when nothing on record settles it; never assume none. Work that looks recorded twice, or at another rate than the client's, is a question for the user, not a correction to make.
4. Draft one invoice per client with invoice_draft, one line per item for its remaining_minor. Item descriptions print on the invoice, so point out any that read like a private note before going on. Run invoice_check and resolve its blockers.
5. Show each draft in full: client, every line with hours, rate and amount, discounts, tax, total and due date. Say that the lines add up to the unbilled amount shown before, or what was left out and why. Then ask whether to issue it. Finding the work, choosing a client or asking for a draft is not approval to issue; the approval names or clearly answers that draft and its total. One approval can cover several drafts only when the user saw each one.
6. Only after that, call invoice_issue with confirmed true and expected_total_minor. If the user wants to wait or changes nothing, leave the draft and say it stays a draft. Finish with what was issued, what stays on drafts and what is still unbilled, read again from unbilled_summary. Otis does not send invoices: offer invoice_document or the user's own email.

Stay within the requested workflow. A command starts guided work; it does not approve unspecified writes or invoice issuance. Show the recorded result and any remaining steps.
