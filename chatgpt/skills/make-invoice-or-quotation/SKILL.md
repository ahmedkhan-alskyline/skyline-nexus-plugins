---
name: make-invoice-or-quotation
description: "Make a sales invoice or a quotation for a customer in Skyline Nexus ERP from a simple sentence. Use when someone wants to bill a customer, sell something or send a price."
---

# Make an invoice or a quotation

1. Find out which one the user wants. A quotation is only a price offer. An invoice is final and goes into the books. If it is not clear, ask.
2. Find the customer with `search_contacts`. If there is none, offer to add one with `create_contact`.
3. Find the items with `search_products` and the branch with `list_locations`. Use the price from Nexus unless the user names another price. Ask whether a price the user names includes VAT.
4. Call `preview_invoice` and show the items, the VAT and the total. Nothing is saved yet.
5. After a clear yes:
   - quotation: `create_quotation`
   - invoice: `create_invoice` with `status` set to final. Say before that a final invoice gets its number at once and can only be corrected with a credit note.
6. Tell the user the number and the total. When the customer accepts a quotation later, `quotation_to_invoice` turns it into an invoice.

## Rules that always apply

- Work out names and ids with the look-up tools. Never guess an id.
- Send prices without VAT. Nexus calculates the VAT. Expenses are the exception: their amount includes VAT.
- Before anything that posts to the books, issues an invoice, records a payment, approves, cancels, changes a status or sends an e-mail, show the user what will happen and wait for a clear yes.
- If a tool is not in the list, the user's role, branch or subscription does not allow it. Say so. Do not look for a way around it.
- Report figures exactly as Nexus returns them. If something is missing, say it is missing.
- Use short, simple sentences in the language the user writes in. Avoid accounting words, or explain them in a few words.
- Ask for one missing thing at a time. Do not send the user a long list of questions.
