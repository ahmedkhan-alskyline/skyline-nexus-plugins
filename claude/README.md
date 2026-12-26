# Skyline Nexus ERP

Do daily office work in Skyline Nexus ERP by asking Claude in simple words. Send a photo of a supplier bill, ask for an invoice, or ask how sales were today. It works as you: Claude sees and does only what your own Nexus role and branches allow.

## What you can say

- "Here is a photo of the supplier bill. Please enter it."
- "Make a quotation for Al Noor Trading: 10 office chairs."
- "I paid 230 riyals for fuel today."
- "How were sales today, and what is running low?"
- "Which customers owe us money, and since when?"
- "Check the books for last month before we close it."

You can write in English, Arabic, Urdu, Hindi, Bengali, Malayalam or any other language Claude knows.

## Skills

| Skill | What it does |
|---|---|
| get-started | Shows who you are signed in as and what you can do |
| enter-supplier-bill | Reads a bill, compares the total, enters it and adds the stock |
| make-invoice-or-quotation | Shows the total first, then makes the document |
| record-expense | Records fuel, rent, repairs and similar costs |
| today-at-a-glance | Short daily summary for the owner |
| collect-overdue | Who owes what, how old it is, and the follow-up |
| import-journals | Loads journals, accounts and opening balances from a spreadsheet, with a trial run first |
| month-end-check | Trial balance, open journals, VAT and ZATCA before closing |

## Data and access

The plugin uses one connector, Skyline Nexus, which is part of this plugin and declared in its `.mcp.json`. It is run by Skyline Industrial Solution. The plugin has no scripts, no hooks and no other servers. Your requests go to your own company's Nexus account after you sign in with your Nexus user.

When you sign in you choose Read only or Read and work. You can change this, or disconnect, at any time in Nexus: menu under your name, then AI assistants.

## Safety

Claude shows you the amounts and asks before it saves, issues, pays, approves, cancels or sends anything. Records are never deleted for good. No money is moved at a bank: payments are only written in the books. Patient records and government identity numbers are not available.

## If something does not work

- **Claude can read but not save:** your access is set to Read only. Change it in Nexus on the AI assistants page and start a new chat.
- **Something is missing:** your Nexus role or branch does not include it. Ask your company administrator.
- **You are asked to sign in again:** the access lasts one year, or it was disconnected in Nexus.

You need a Skyline Nexus subscription and a staff user.

[Help](https://nexus.alskyline.com/contact) | [Privacy](https://alskyline.com/privacy-policy) | [Terms](https://alskyline.com/terms)
