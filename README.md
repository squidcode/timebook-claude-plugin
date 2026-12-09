# Timebook plugin for Claude

[Timebook](https://usetimebook.com) is time tracking, invoicing and bookkeeping
for freelancers and single-member LLCs. This plugin connects Claude to your
Timebook account and teaches it two workflows.

## Install

In Claude, add **Timebook** from the Claude directory. In Claude Code:

```
/plugin install usetimebook --marketplace squidcode/timebook-claude-plugin
```

## What's inside

| Part | What it does |
|---|---|
| MCP connector (`.mcp.json`) | Remote MCP server at `https://usetimebook.com/mcp` (Streamable HTTP, OAuth 2.0 sign-in). 25 tools for time entries, timers, clients, projects, invoices, bank transactions, categories, rules and profit & loss. |
| `timebook-time-tracking` skill | Log time, run timers, fix entries, set up clients and projects. |
| `timebook-bookkeeping` skill | Catch up uncategorized transactions (preview → approve → apply), vendor rules, chase overdue invoices, match payments, bill unbilled time, P&L. |

Full tool reference: <https://usetimebook.com/docs/mcp>

## You stay in control

- Bulk changes start with a dry-run preview that saves nothing.
- Every write is its own tool call, so Claude asks before it runs.
- Each change Claude makes is recorded in your Timebook audit log with a
  Change ID and the assistant that made it.
- Invoices are created as drafts and never sent; the connector never moves
  money. Closed books and invoiced entries are protected on the server.

## Data handling

The plugin runs no code on your machine. Claude talks only to
`https://usetimebook.com/mcp`, authenticated as you via OAuth 2.0, and every
tool reads or writes only your own Timebook data (time entries, clients,
projects, invoices, bank transactions and categories). Timebook does not
receive your Claude conversations or files. See the
[privacy policy](https://usetimebook.com/privacy) and
[terms](https://usetimebook.com/terms).

## Plans

Time tracking is free. Invoicing and bookkeeping need Timebook Pro
($29.99/month, 14-day trial, no card).

## Support

[usetimebook.com/support](https://usetimebook.com/support) · support@usetimebook.com · Timebook is operated by Squidcode LLC.
