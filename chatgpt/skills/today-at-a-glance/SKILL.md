---
name: today-at-a-glance
description: "Give a shop owner a short daily summary from Skyline Nexus ERP: sales, money received, unpaid invoices and products running low. Use for how was today, daily report or morning check."
---

# Today at a glance

Only read, never save anything.

1. `sales_summary` for today, and for the same weekday last week to compare.
2. `check_stock` with `low_only` set to true: name at most five products.
3. `list_invoices` with `payment_status` set to overdue: the number, and the three largest customers.
4. Answer in at most eight short lines: sales today, more or less than last week, money received, what is unpaid, what to buy.
5. End with one useful next step and offer to do it.

If the user names another day, week or month, use those dates. If a tool is not available to this person, leave that line out and say so in one sentence.

## Rules that always apply

- Work out names and ids with the look-up tools. Never guess an id.
- Send prices without VAT. Nexus calculates the VAT. Expenses are the exception: their amount includes VAT.
- Before anything that posts to the books, issues an invoice, records a payment, approves, cancels, changes a status or sends an e-mail, show the user what will happen and wait for a clear yes.
- If a tool is not in the list, the user's role, branch or subscription does not allow it. Say so. Do not look for a way around it.
- Report figures exactly as Nexus returns them. If something is missing, say it is missing.
- Use short, simple sentences in the language the user writes in. Avoid accounting words, or explain them in a few words.
- Ask for one missing thing at a time. Do not send the user a long list of questions.
