---
name: get-started
description: "How to begin with Skyline Nexus ERP: who is connected, what this person may do, and a first useful question. Use when someone has just connected Nexus or asks what it can do."
---

# Getting started with Skyline Nexus ERP

1. Call `whoami`. It returns the business, the user, the role and the branches. Tell the user in one sentence who they are connected as.
2. If the tools that save data are not in the list, the connection is set to Read only. The user can change this at any time in Nexus: menu under their name, AI assistants, then choose Read and work next to this assistant. After that, start a new chat.
3. Ask what they want to do, or offer three things that fit the tools they have. Examples:
   - Send me a photo of a supplier bill and I enter it.
   - Make a quotation for a customer.
   - How were sales today?
   - Which customers owe us money, and since when? (`customers_suppliers_report`, `list_invoices`)
   - Does last month's trial balance agree? (`trial_balance`)
   - Which products are running low in each branch? (`check_stock`)
4. Long lists arrive in pages. Use `page` and `per_page`, or narrow the dates or the branch.

## Rules that always apply

- Work out names and ids with the look-up tools. Never guess an id.
- Send prices without VAT. Nexus calculates the VAT. Expenses are the exception: their amount includes VAT.
- Before anything that posts to the books, issues an invoice, records a payment, approves, cancels, changes a status or sends an e-mail, show the user what will happen and wait for a clear yes.
- If a tool is not in the list, the user's role, branch or subscription does not allow it. Say so. Do not look for a way around it.
- Report figures exactly as Nexus returns them. If something is missing, say it is missing.

## What to tell the user about limits

- There is no function for deleting records. Some functions change or replace existing values, and some cancel or reverse a document.
- Payments are entries in the books. There is no function that sends money through a bank.
- Personal ID numbers are removed from the answers, and patient records and safety incident reports are not offered.
