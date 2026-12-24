# Otis for ChatGPT and Codex

Free business records through your AI: clients, work, expenses, invoices, payments, timers, business settings, tax settings and export.

[Otisbase](https://otisbase.com) is a free MCP server for client billing, built for consultants and small agencies. There is no app or dashboard: your AI assistant is the interface. You tell it what happened, it records the work, expenses and payments in Otis, and Otis issues the invoices you approve. Otis stores the records and enforces the rules, such as invoice numbering, totals and exact-total approval. Issued invoices cannot be rewritten.

This is the Otis plugin for ChatGPT and Codex. It bundles the remote Otis MCP connection with a menu skill and nine workflow skills, so the assistant knows how to run each job step by step. It runs no local backend, model inference, hooks or shell scripts; records stay in the Otis service, stored in the EU on Cloudflare.

## What's new

### 1.3.0 · 22 December 2026 · Reports drawn in squares

Revenue, expenses, profit, AI usage, tax and overdue invoices by age now have the same squares and client colours as the other cards.

- Ask what you invoiced and see each month as a block of squares, stacked by client, with its amount above. The card says what one square is worth, and a switch shows what you were paid instead.
- Expenses, profit, AI usage and tax show one square a day, with the amount for each month or quarter above its weeks.
- Ask how late everyone is and see each open invoice on the day it was due, with a column for each age.
- Point at a client to see their squares, and at a month or a day to see what is in it.
- Tax figures show only when you charge tax, and the revenue card says when payments were for older invoices.
- Clients you bill without hours now get their own colour on every card.
- Very large amounts, amounts under a dollar and long client names fit on small cards. A shortened amount shows in full when you point at it.
- Asking for a report whose first day is after its last day now says so, instead of answering with zeros.

Every release: [CHANGELOG.md](CHANGELOG.md) and [otisbase.com/changelog](https://otisbase.com/changelog). Watch this repository's releases to hear about new versions.

## Install

### Codex

```bash
codex plugin marketplace add otisbase/otis-openai-plugin
codex plugin add otis@otis
```

Or run `codex /plugins`, or use the Plugins tab in the ChatGPT desktop app. Start a new session, then type `$otis:` to pick a skill.

### ChatGPT

Open [Otis in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6adc8b3c2cc48191a94bb373698a5575) and choose Connect. The version there can be older than this repository while OpenAI reviews an update.

Full steps for every assistant are on [How to install](https://otisbase.com/connect). Sign-in uses an email code in your browser.

## Connect without a plugin

The plugin is optional. Any assistant that supports remote MCP servers can add Otis directly with this URL:

```
https://mcp.otisbase.com/mcp
```

Sign-in uses OAuth with an email code, so there is no API key to copy. Use a single Otis connection in each client: if you already connected Otis directly, check that connection before enabling the plugin's copy.

## Skills

| Skill | Purpose |
| --- | --- |
| menu | Open the menu |
| create-invoice | Create invoice |
| record-work | Record work |
| add-expense | Add expense |
| clients | Clients |
| invoices | Invoices |
| payments | Payments |
| business-settings | Business settings |
| tax-settings | Tax settings |
| export | Export |

Choosing a skill never approves an action: issuing an invoice still needs your exact total. Payments are reported facts. Tax guidance is not automatic tax determination. Details are on [otisbase.com/skills](https://otisbase.com/skills).

## Other agents

| Agent | Repository |
| --- | --- |
| Claude, Cowork and Claude Code | [otisbase/otis-claude-plugin](https://github.com/otisbase/otis-claude-plugin) |
| ChatGPT and Codex | [otisbase/otis-openai-plugin](https://github.com/otisbase/otis-openai-plugin) |
| Grok Bot and Grok Build | [otisbase/otis-grok-plugin](https://github.com/otisbase/otis-grok-plugin) |
| GitHub Copilot, VS Code, Kiro, Perplexity and other agents that read Agent Plugins 1.0 or Agent Skills | [otisbase/otis-agent-plugin](https://github.com/otisbase/otis-agent-plugin) |

## Links

- [Otisbase](https://otisbase.com)
- [How to install](https://otisbase.com/connect)
- [MCP docs](https://otisbase.com/docs): the endpoint, the rules and every tool
- [Privacy Policy](https://otisbase.com/privacy) and [Terms of Service](https://otisbase.com/terms)
- Support: [support@otisbase.com](mailto:support@otisbase.com)

## License

Released under the [MIT License](LICENSE). Otisbase is operated by Boon IT SRL.

This repository is generated from the Otis workflow catalog by `npm run plugins:build` in the Otis source project. Do not edit it by hand.
