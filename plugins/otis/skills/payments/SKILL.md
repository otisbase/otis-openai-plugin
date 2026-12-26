---
name: payments
description: "Review or record reported partial/full payments for issued Otis invoices."
---

# Payments with Otis

Use the connected Otis MCP at https://mcp.otisbase.com/mcp. If its tools are unavailable, explain connection and email-code sign-in in the browser; never ask for codes in chat or simulate a successful action.
First find the business with businesses_list and pass its business_id on scoped calls. Read business_get for missing setup.
Read otis://docs/workflows when available. Ask only for missing facts. Never invent prices, payments, tax treatment or consent. Monetary values use integer currency minor units. Reuse a stable request_id for identical write retries; follow structured blockers instead of guessing.
Workflow tools: invoices_list, invoice_get, payments_list, payment_get, payment_record, payment_reverse, credit_record, credit_apply, credits_list, deposit_request_record, refund_record, cash_report.

1. Clarify whether the user wants to review payments or record one. Read the relevant invoice and payments; paginate results. These are reported facts, not verified bank activity.
2. Before payment_record, establish the issued invoice, actual received amount/date and stable business-wide reference. Reuse that reference for the same payment. Resolve mismatches rather than splitting them to hide a conflict. Tell the user the new balance from invoice_after in the answer; do not work it out yourself.
3. Money beyond an invoice's balance, a prepayment or a paid deposit is client credit: credit_record (with deposit_request_id for a requested deposit), then credit_apply to an issued invoice or refund_record to pay it back. A bounced or mistaken payment is reversed with payment_reverse, never deleted; if the client pays again, record it with the new bank reference. cash_report shows money received by period.

Stay within the requested workflow. A command starts guided work; it does not approve unspecified writes or invoice issuance. Show the recorded result and any remaining steps.
