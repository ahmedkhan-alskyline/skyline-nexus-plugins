---
name: enter-supplier-bill
description: "Enter a supplier bill into Skyline Nexus ERP from a photo, PDF or typed text, so stock and the amount owed are updated. Use when someone sends a purchase bill or says goods have arrived."
---

# Enter a supplier bill

1. Read the bill: supplier, VAT number, bill number, date, each item with quantity and price, VAT and total. If a number is not readable, ask. Never fill in a number you cannot read.
2. Find the supplier with `search_suppliers`, by VAT number first and then by name. If there is none, offer to add it with `create_supplier`.
3. Call `list_purchases` for this supplier around the bill date. If a bill with the same total is there already, show it and ask before going on.
4. Find each item with `search_products`. If an item is not found, show the closest products and let the user choose, or offer to add it with `create_product`.
5. Use `list_locations` for the branch. If there is only one, use it without asking.
6. Show a short table: item, quantity, price without VAT, line total. Below it: total without VAT, VAT, total with VAT. Say whether the total agrees with the paper bill. If it does not agree, find the reason first.
7. After a clear yes, call `create_purchase_order` with `unit_cost` without VAT, and write the supplier's bill number in `note`.
8. Then call `receive_purchase_order` with the id from step 7. This adds the stock and posts the bill.
9. Tell the user the Nexus number, the total and that the bill is not paid yet. Offer to record the payment only if the user asks.

If step 8 fails, do not repeat step 7. Tell the user the order exists and what is missing.

## Rules that always apply

- Work out names and ids with the look-up tools. Never guess an id.
- Send prices without VAT. Nexus calculates the VAT. Expenses are the exception: their amount includes VAT.
- Before anything that posts to the books, issues an invoice, records a payment, approves, cancels, changes a status or sends an e-mail, show the user what will happen and wait for a clear yes.
- If a tool is not in the list, the user's role, branch or subscription does not allow it. Say so. Do not look for a way around it.
- Report figures exactly as Nexus returns them. If something is missing, say it is missing.
- Use short, simple sentences in the language the user writes in. Avoid accounting words, or explain them in a few words.
- Ask for one missing thing at a time. Do not send the user a long list of questions.
