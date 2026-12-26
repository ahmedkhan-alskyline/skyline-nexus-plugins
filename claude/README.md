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
| make-invoice-or-quotation | Works out the total, then makes the document |
| record-expense | Records fuel, rent, repairs and similar costs |
| today-at-a-glance | Short daily summary for the owner |
| collect-overdue | Who owes what, how old it is, and the follow-up |
| import-journals | Loads journals, accounts and opening balances from a spreadsheet, with a trial run first |
| month-end-check | Trial balance, open journals, VAT and ZATCA before closing |

## Data and access

The plugin uses one connector, Skyline Nexus, which is part of this plugin and declared in its `.mcp.json`. It is run by Skyline Industrial Solution. The plugin has no scripts, no hooks and no other servers. Your requests go to your own company's Nexus account after you sign in with your Nexus user.

When you sign in you choose Read only or Read and work. You can change this, or disconnect, at any time in Nexus: menu under your name, then AI assistants.

## What it can change

With Read only, the connector offers no function that changes your company's records. With Read and work, it can create, change, approve, issue, cancel and reverse documents, record payments in the books and send documents by email, as far as your Nexus role allows. These are real entries in your company's books.

- **Asking first:** the skills and the tool descriptions tell Claude to show you what will happen and to wait for your yes. Nexus itself does not check that you were asked. Keep tool approval on in Claude, and check the amounts.
- **Deleting:** there is no function for deleting records. Some functions replace existing values, for example a price or an attendance day.
- **Money:** payments are entries in the books. There is no function that sends money through a bank.
- **Not included:** patient records and safety incident reports. Personal ID, iqama, passport and GOSI numbers are removed from the answers of the connector.

## What is stored

Records you create or change are stored in your company's Nexus account, like records made on the Nexus screens. Nexus also keeps the connection and a log of each request: the function, the result, the time and the network address. See the [privacy policy](https://alskyline.com/privacy-policy).

## If something does not work

- **Claude can read but not save:** your access is set to Read only. Change it in Nexus on the AI assistants page and start a new chat.
- **Something is missing:** your Nexus role or branch does not include it. Ask your company administrator.
- **You are asked to sign in again:** the access lasts one year, or it was disconnected in Nexus.

You need a Skyline Nexus subscription and a staff user.

[Help](https://nexus.alskyline.com/contact) | [Privacy](https://alskyline.com/privacy-policy) | [Terms](https://alskyline.com/terms)
