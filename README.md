# Otis for ChatGPT and Codex

Invoicing app for freelancers, contractors and small agencies: create invoices and quotes, log hours and expenses, get paid on time, see unpaid and unbilled work.

[Otisbase](https://otisbase.com) is an MCP server, so there is no dashboard: your AI assistant is the interface. You tell it what happened, it records the work, expenses and payments in Otis, and Otis issues the invoices you approve. Otis stores the records and enforces the rules, such as invoice numbering, totals and exact-total approval. Issued invoices cannot be rewritten.

This is the Otis plugin for ChatGPT and Codex. It bundles the remote Otis MCP connection with a menu skill and ten workflow skills, so the assistant knows how to run each job step by step. It runs no local backend, model inference, hooks or shell scripts; records stay in the Otis service, stored in the EU on Cloudflare.

## What's new

### 1.4.0 · 26 December 2026 · Find and bill the work you forgot

Ask “what haven’t I billed?” and go from recorded hours to invoices you approve one by one. Otis also tells you who you paid, what you still owe and what the whole business made.

- A new Bill unbilled work skill lists what you never invoiced by client, drafts what you choose, shows each draft in full and issues it only after your yes.
- Say how and when you paid a bill, or that you haven’t yet, what it was for, and whether you have the vendor’s W-9. Otis never stores a tax ID.
- Ask who you paid this year and see totals for each vendor. For a US business, see who may need a Form 1099-NEC or 1099-MISC, by the IRS lines of the year you paid them. It is a list to check with your accountant.
- Ask what the whole business made, on the day money moved or on the day you invoiced, with sales tax kept apart.
- See the bills you still owe, and expenses that look entered twice.
- Ask who owes you and also see how fast each client paid before, their email and the reminders you recorded.
- List invoices, payments and expenses between two days.
- Your assistant checks the year before you issue an invoice: when the due date has already passed or the date of the work is far off, it asks first.
- Otis points out time on a stopped timer that was never recorded, and the part of a fixed price that is not recorded yet, when you ask what is unbilled.
- Before you issue a draft that waited a few days, your assistant is told when its due date no longer fits the client’s payment terms.
- Your assistant hears when a vendor looks like one you already have under another spelling, when two clients are easy to mix up, and when work may be recorded twice.
- Time from a timer counts on the day you worked, also when you record it later.
- You can drop the rest of a partly invoiced job you won’t bill, and remove a payment method recorded by mistake.
- Your assistant is told to show you each version of an invoice before it becomes final, also when you said yes early.
- When you pay someone for services or rent, your assistant asks once for the facts your 1099 list needs.
- The business at a glance sets the expenses you paid beside the money you received.
- A new account that is not set up yet says so, instead of saying you have no access.
- An expense you bill on no longer says “1 expense” on the invoice.
- Otis takes less of your conversation: its list of tools is shorter, with the everyday ones first.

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
| bill-unbilled-work | Bill unbilled work |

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
