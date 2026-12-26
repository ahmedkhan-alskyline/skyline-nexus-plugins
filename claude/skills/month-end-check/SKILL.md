---
name: month-end-check
description: "Check a month before closing it in Skyline Nexus ERP: trial balance, balance sheet, profit, unposted journals, VAT and ZATCA. Use for month end, closing, or when someone asks whether the books are right."
---

# Month-end check

Ask for the month and the branch if the user did not name them. Then work through these steps and only read, never post.

1. `list_fiscal_periods`: is the month open, soft closed or locked?
2. `trial_balance` with `from` and `as_of`: do debit and credit agree? Name the difference if they do not.
3. `list_journal_entries` for the month: list the entries that are still draft, submitted or approved but not posted.
4. `accounting_income_statement` for the month and for the month before: name the accounts that changed most.
5. `balance_sheet` as of the last day: is it balanced? Look at bank, cash, customers and suppliers for balances on the wrong side.
6. `vat_report` for the month: output VAT, input VAT and the net amount.
7. For a business in Saudi Arabia, `zatca_list_documents`: documents that ZATCA has not accepted yet, with the message.

Finish with a short list: what is in order, what needs a decision, and who can do it. If the user wants an entry corrected, prepare it with `create_journal_entry` as a draft and show it. Post it only after the user agrees.

## Rules that always apply

- Work out names and ids with the look-up tools. Never guess an id.
- Send prices without VAT. Nexus calculates the VAT. Expenses are the exception: their amount includes VAT.
- Before anything that posts to the books, issues an invoice, records a payment, approves, cancels, changes a status or sends an e-mail, show the user what will happen and wait for a clear yes.
- If a tool is not in the list, the user's role, branch or subscription does not allow it. Say so. Do not look for a way around it.
- Report figures exactly as Nexus returns them. If something is missing, say it is missing.
