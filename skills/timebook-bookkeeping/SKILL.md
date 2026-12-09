---
name: timebook-bookkeeping
description: Catch up a Timebook account's books (categorize bank transactions, add auto-categorization rules, match payments to invoices) and bill uninvoiced time. Use when the user asks to clean up, categorize or reconcile transactions, chase or record invoice payments, or invoice their tracked time.
---

# Timebook bookkeeping and billing

The user approves every change. Read freely; before any write, show what will
change and wait for an explicit yes. Every write is recorded in the user's
Timebook audit log with a change ID; mention it after saving.

## Catch up the books

1. `list_categories` and `list_category_rules` to learn how this business
   classifies money.
2. `list_transactions` with `uncategorized: true` (add a date range for big
   backlogs).
3. Propose a category per transaction. Use the description, amount sign
   (positive = income, negative = expense) and how similar transactions were
   categorized before (`list_transactions` with `category`). Use the
   `transfer` type only for moves between the user's own accounts. When
   unsure, ask instead of guessing.
4. `preview_categorizations` with the proposals. Show the preview as a
   table (date, description, amount, current → proposed) and ask the user to
   approve, edit or drop rows.
5. `categorize_transactions` with only the approved rows (max 100 per call).
   Report what was skipped and why.
6. When the same merchant keeps landing in the same category, offer a rule.
   Call `create_category_rule` only after the user approves that exact rule
   (match text + category); offer `applyToExisting` for the backlog.

## Get paid

1. `list_invoices` with `overdueOnly: true` to see who is late and by how
   many days. Draft a polite reminder for the user to send; Timebook does not
   send it from here.
2. To mark an invoice paid: `list_payment_candidates` for the invoice, pick
   incoming transactions whose amounts add up to the invoice total, confirm
   the match with the user, then `record_invoice_payment`.

## Bill tracked time

1. `get_uninvoiced_time` for the client; summarize hours and amount by project.
2. After the user agrees, `create_invoice` (all uninvoiced entries unless
   they pick some). It creates a draft; the user reviews and sends it in
   Timebook.

## Check the numbers

`get_profit_loss` for a year. If `uncategorizedCount` is above zero, say the
report is incomplete and offer to catch up the books first.

## Notes

- Closed periods (books closed through a date) cannot be changed; tell the
  user to reopen books in Timebook if they really need to.
- Amounts are in the account's currency; never round them in tables.
