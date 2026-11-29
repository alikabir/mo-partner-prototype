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

## Real AI reading

Upload a photo or PDF of a bill on the **Supplier bills** screen. The page resizes the photo, then `api/read.js` (a Vercel function) sends it to **Gemini Flash**, which returns the fields as structured data (supplier, BRN, VAT number, dates, amounts, document type, fields it wasn't sure about).

Simple rules in the page then decide the VAT treatment, each with a reason:

- credit note → amounts reversed (negative input VAT)
- no VAT number and no VAT amount → no VAT to claim
- foreign supplier or currency → no Mauritian VAT to claim
- excluding VAT + VAT must equal the total; VAT should be 15%
- BRN and VAT number format checks; unsure fields are highlighted

**Use fictional or anonymised bills only.** The page asks for confirmation before each upload. Files aren't stored, and nothing is sent to MRA. Fictional sample photos are in `samples/` for testing.

## How it's built

- `index.html`: the whole front end (HTML, CSS, vanilla JavaScript)
- `api/read.js`: the bill-reading function (AI SDK). Uses a free Google AI Studio key if `GEMINI_API_KEY` is set in Vercel (no card needed), otherwise Vercel AI Gateway
- `samples/`: fictional bill photos to try the upload with

Five built-in sample bills still play instantly without an upload. AI only reads and classifies; the VAT arithmetic and deadlines are plain rules, and a person confirms every bill before it counts.

## Team

Git Happens · NPCC National AI Startups Lab 2026
