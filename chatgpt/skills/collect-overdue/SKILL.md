---
name: collect-overdue
description: "See who owes money in Skyline Nexus ERP, how old it is, and prepare the follow-up. Use for overdue invoices, customer balances, collections or cash planning."
---

# Collect overdue invoices

1. `list_invoices` with `payment_status` set to overdue. Read all pages.
2. Group by customer. Show the amount, the number of invoices and the age of the oldest one. Put the largest amount first.
3. For the customers the user picks, call `contact_statement` and point out part payments or credit notes that explain a difference.
4. Offer the next step:
   - a reminder in the user's own Nexus list with `create_reminder`
   - a polite message for each customer, written in the language the user asks for, with invoice numbers, dates and amounts
5. If a customer has paid, check the amount and the date with the user before calling `record_payment`.

Do not say that a message was sent. The user sends it.

## Rules that always apply

- Work out names and ids with the look-up tools. Never guess an id.
- Send prices without VAT. Nexus calculates the VAT. Expenses are the exception: their amount includes VAT.
- Before anything that posts to the books, issues an invoice, records a payment, approves, cancels, changes a status or sends an e-mail, show the user what will happen and wait for a clear yes.
- If a tool is not in the list, the user's role, branch or subscription does not allow it. Say so. Do not look for a way around it.
- Report figures exactly as Nexus returns them. If something is missing, say it is missing.
