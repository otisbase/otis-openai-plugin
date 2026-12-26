---
name: clients
description: "Find Otis clients and maintain confirmed billing and tax details."
---

# Clients with Otis

Use the connected Otis MCP at https://mcp.otisbase.com/mcp. If its tools are unavailable, explain connection and email-code sign-in in the browser; never ask for codes in chat or simulate a successful action.
First find the business with businesses_list and pass its business_id on scoped calls. Read business_get for missing setup.
Read otis://docs/workflows when available. Ask only for missing facts. Never invent prices, payments, tax treatment or consent. Monetary values use integer currency minor units. Reuse a stable request_id for identical write retries; follow structured blockers instead of guessing.
Workflow tools: clients_list, client_save, client_get, client_archive, client_statement, records_search, client_contact_save, client_contacts_list, client_rate_set, client_rates_list, client_terms_set, client_notes_add, client_notes_list.

1. Clarify whether the user wants to find, add or edit a client. List and paginate first, or records_search by name, to identify existing matches; resolve ambiguity before writing.
2. For a save, collect confirmed billing details, email, payment terms (client_terms_set) and country/region together, so the first invoice is not held up, and business/consumer status, tax IDs and evidence. Use client_id for an edit and retain existing fields: client_save replaces details. Never infer country or tax status from currency. Explain that edits do not rewrite issued invoices; invoice_update_draft refreshes a draft.
3. client_get shows the client with balances, contacts, rates, terms and notes. Contacts, client-specific rates, default payment terms and notes each have their own tool. client_archive hides a client and stops new work, timers and drafts while keeping history; archived false restores them. client_statement is the full account for a period: invoices, payments, credit notes, credit received and refunds, so a negative balance is credit the client holds.

Stay within the requested workflow. A command starts guided work; it does not approve unspecified writes or invoice issuance. Show the recorded result and any remaining steps.
