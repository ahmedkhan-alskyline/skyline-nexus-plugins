---
name: import-journals
description: "Bring journal entries, a chart of accounts or opening balances from a spreadsheet into Skyline Nexus ERP, with a trial run first. Use when someone has an Excel or CSV file to load."
---

# Import from a spreadsheet

1. Read the file and find the columns: reference, date, description, account, debit, credit, cost centre, branch. Arabic titles are fine.
2. Call `list_accounts` and match every account in the file. List the accounts that do not exist and ask what to do with them. Do not invent an account.
3. Check that debit and credit agree in every journal. Name the journals that do not.
4. Call the import with `dry_run` set to true:
   - `import_journal_entries` for journals, at most 200 journals or 2,000 lines in one call
   - `import_chart_of_accounts` for accounts
   - `set_opening_balances` for opening balances
5. Show the result: how many journals, the totals, and every row with a problem.
6. Only after the user agrees, call it again with `dry_run` set to false. Leave the journals as drafts unless the user asks to submit or post them.

The import is all or nothing. When one row is wrong, nothing is saved.

## Rules that always apply

- Work out names and ids with the look-up tools. Never guess an id.
- Send prices without VAT. Nexus calculates the VAT. Expenses are the exception: their amount includes VAT.
- Before anything that posts to the books, issues an invoice, records a payment, approves, cancels, changes a status or sends an e-mail, show the user what will happen and wait for a clear yes.
- If a tool is not in the list, the user's role, branch or subscription does not allow it. Say so. Do not look for a way around it.
- Report figures exactly as Nexus returns them. If something is missing, say it is missing.
