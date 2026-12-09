---
name: timebook-time-tracking
description: Track billable time in Timebook - log hours after the fact, start and stop timers, fix or delete entries, and set up clients and projects. Use when the user says they worked on something, asks to log, track or start/stop time, asks where their hours went, or wants to add a client or project.
---

# Timebook time tracking

Time tracking is free in Timebook. Read freely; for edits and deletes, say
what will change and get a yes first.

## Log time

1. `list_projects` to find the project. Match loosely ("the Acme site" →
   "Acme – Website Redesign"); if two projects fit, ask which one.
2. `log_time` with the duration (or start/end), project and a short
   description in the user's own words. Pass the rate the user names; if the
   account uses rates and none was named, ask once.
3. Confirm with the project, duration and date. Don't invent a date: default
   to today only when the user implies it.

## Timers

- `get_active_timer` before starting: only one timer runs at a time, and
  `start_timer` stops any running one. Tell the user if that happens.
- `stop_timer` when they say they're done; report the tracked duration.
- If you start a timer by mistake, `delete_entry` it rather than stopping it,
  so no zero-length entry is left behind.

## Review and fix

- `list_entries` with a project and/or date range; summarize hours per
  project or client rather than dumping rows.
- `update_entry` / `delete_entry` only after the user confirms the exact
  entry. Invoiced entries are locked; say so instead of retrying.

## Set up a new account

`list_clients` → `create_client` if missing → `create_project` under it.
A brand-new account can be fully set up from chat.

## Hand-off to billing

When hours are tracked and the user wants to bill them, switch to the
timebook-bookkeeping skill (`get_uninvoiced_time` → `create_invoice`).
Invoicing and bookkeeping need Timebook Pro (14-day trial, no card).
