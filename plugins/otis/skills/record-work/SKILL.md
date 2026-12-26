---
name: record-work
description: "Record or correct Otis billable time, services or reported AI usage, or start and stop a timer that tracks work time."
---

# Record work with Otis

Use the connected Otis MCP at https://mcp.otisbase.com/mcp. If its tools are unavailable, explain connection and email-code sign-in in the browser; never ask for codes in chat or simulate a successful action.
First find the business with businesses_list and pass its business_id on scoped calls. Read business_get for missing setup.
Read otis://docs/workflows when available. Ask only for missing facts. Never invent prices, payments, tax treatment or consent. Monetary values use integer currency minor units. Reuse a stable request_id for identical write retries; follow structured blockers instead of guessing.
Workflow tools: clients_list, client_save, client_rates_list, billables_list, billable_get, billable_record, billable_delete, timer_start, timer_stop, timers_list, timer_get, timer_update, timer_resume, projects_list, project_save, project_get, project_close, services_list, service_save, service_archive, time_report, ai_usage_report, import_preview, import_commit.

1. When the user is starting work now, use timer_start for the client and task; when they say they stopped, use timers_list to find the running timer and timer_stop. Pass a reported time only if the user gives one. Ask for the hourly rate if it is not known, and pass rate_minor so the tracked hours are recorded as billable work. Several timers can run; never stop one the user did not mean. timer_update corrects a running or stopped timer; timer_resume picks the same work back up.
2. Identify the client, description, kind, quantity/unit, supplied amount and optional rate/cost. AI usage must be explicitly measured or estimated; do not measure or price it automatically. When two clients have similar names, name the one you used and ask if the user said only the short name. A fixed-price job billed in parts is one work item for the full agreed price: invoice part of its remaining_minor each time, and never record the next part again. Before recording work for a client, look for it with billables_list: it may be there from an earlier chat. Inspect existing records when the request might be an edit or duplicate.
3. Create with billable_record. When the user gives several entries at once, save them together with one import_commit call (kind work, each with its worked_on day) instead of one call each, so they see one card for all; ask first only if something is missing or looks like a duplicate. Preserve item_id when correcting an unreserved, uninvoiced item; billable_delete removes work no invoice holds. Do not edit linked expenses through this tool. Return the recorded facts and remaining billable amount; saving work does not invoice it.
4. Pass project_id when the work belongs to a project, so it counts toward the budget; project_get shows hours and money used and left. A closed project and an archived client take no new work or timers. Use client_rates_list and services_list for agreed rates instead of guessing. To bring work over from another tool, show import_preview first and call import_commit only after the user approves. time_report and ai_usage_report summarise by period and client.

Stay within the requested workflow. A command starts guided work; it does not approve unspecified writes or invoice issuance. Show the recorded result and any remaining steps.
