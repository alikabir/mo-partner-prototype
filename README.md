# Mo Partner · Prototype

Clickable prototype of **Mo Partner**, a tool that reads and checks supplier bills so small businesses in Mauritius get their VAT right and see how much VAT they will owe MRA before the deadline.

**Live:** https://mo-partner.vercel.app

> All data in this prototype is fictional. It does not read real files and is not connected to MRA.

## What the demo shows

1. **What it is**: a one-page intro to the problem and the four steps.
2. **Supplier bills**: pick one of five fictional sample bills:
   - a credit note (amounts must be reversed)
   - a handwritten receipt from a supplier that isn't VAT-registered
   - a foreign invoice in euros
   - a standard tax invoice
   - an invoice in French (facture)
3. **Check a bill**: watch the bill being read, see the fields, the detected document type and the flags with their reasons, then confirm it. For risky bills it shows how far the VAT return would be off if the bill were typed in by hand.
4. **VAT calendar**: output VAT minus confirmed input VAT gives the VAT owed and its due date, plus the cash gap from customer invoices not yet paid.
5. **Same month, two ways**: on the VAT calendar, toggle between *Typed by hand* and *Checked by Mo Partner* to see the same month's return both ways, how much VAT the hand-typed version under-declares, and the penalty risk.

## How it's built

A single static `index.html` (HTML, CSS and vanilla JavaScript, no build step). Open it in a browser to run it locally.

The bill reading in this prototype is scripted. In the real product, AI reads and classifies each bill, simple rules do the VAT arithmetic and deadlines, and a person confirms every bill before it counts.

## Team

Git Happens · NPCC National AI Startups Lab 2026
