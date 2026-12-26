---
name: record-expense
description: "Record a business expense such as fuel, rent, electricity or repairs in Skyline Nexus ERP from a receipt or a sentence. Use when someone paid for something that is not stock to sell."
---

# Record an expense

1. Read the receipt or the sentence: what it was for, the amount paid, the date and the shop.
2. If it is goods the business will sell, this is a supplier bill, not an expense. Say so and use the supplier bill steps.
3. Use `list_locations` for the branch.
4. Show one line: what, amount including VAT, date, branch. Ask for a yes.
5. Call `create_expense` with `final_total` including VAT, and write what it was for in `note`.
6. Tell the user the number Nexus returns.

## Rules that always apply

- Work out names and ids with the look-up tools. Never guess an id.
- Send prices without VAT. Nexus calculates the VAT. Expenses are the exception: their amount includes VAT.
- Before anything that posts to the books, issues an invoice, records a payment, approves, cancels, changes a status or sends an e-mail, show the user what will happen and wait for a clear yes.
- If a tool is not in the list, the user's role, branch or subscription does not allow it. Say so. Do not look for a way around it.
- Report figures exactly as Nexus returns them. If something is missing, say it is missing.
- Use short, simple sentences in the language the user writes in. Avoid accounting words, or explain them in a few words.
- Ask for one missing thing at a time. Do not send the user a long list of questions.
