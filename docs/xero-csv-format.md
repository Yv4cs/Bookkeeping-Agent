# Xero bank statement CSV: the format we must produce

Source: Xero's own template `../asset/StatementImportTemplate.en-NZ.csv`, sent by the accountant on 2026-12-06, plus their notes. Status: **header confirmed by the accountant; sign rule still to be confirmed by a test import in the Demo Company (AU).**

## Header (exact, do not change)

```
*Date,*Amount,Payee,Description,Reference,Cheque Number
```

| Column | Required | Notes |
|---|---|---|
| `*Date` | yes | Day/month/year for an AU or NZ organisation (to confirm in the test import: `dd/mm/yyyy`) |
| `*Amount` | yes | One signed column. See the sign rule below |
| `Payee` | no | Merchant name as cleaned by us |
| `Description` | no | Bank's raw description, plus our tags (e.g. `[FX FEE]`, `[REFUND]`, `[SPOILAGE]`) |
| `Reference` | no | Statement reference / card last 4 digits if useful |
| `Cheque Number` | no | Empty for card statements |

The accountant's rules: **columns marked `*` are mandatory and their names cannot be changed. Positive amounts are debits, negative amounts are credits.** The file is UTF-8 / ASCII with CRLF line endings; we write the same.

## The sign trap (the main reason imports go wrong)

"Debit" means opposite things on the two sides:

| Event on the card | Printed bank statement (bank's view) | In Xero (the business's books) | `*Amount` |
|---|---|---|---|
| Purchase at a merchant | often **DR** / debit (you owe the bank more) | money **spent** from the card account = **credit** to the card account | **negative** |
| Foreign transaction fee, interest, annual fee | DR | spent | **negative** |
| Payment to the card | **CR** / credit | money **received** = **debit** to the card account | **positive** |
| Refund from a merchant | CR | received | **positive** |

The accountant's rule ("positive = debit") is from **the books' side**. A model that copies the printed "DR" as a positive debit gets every purchase backwards. Therefore:

1. The model extracts each line as `{kind: purchase | fee | interest | payment | refund, amount: always positive}`. It never chooses the sign.
2. Code maps `kind` to the sign using the table above (`purchase/fee/interest → −`, `payment/refund → +`).
3. Self-check: opening balance + purchases + fees − payments − refunds = closing balance on the statement, to the cent.

## What this file cannot carry

The statement import has **no account code and no tax rate (GST) columns**. Those are chosen later in Xero when each line is reconciled (or by Xero bank rules). So for problem A our product gives two outputs:

1. The statement CSV above (works in any Xero organisation).
2. A **coding suggestion per line** (account code + tax rate + reason, e.g. foreign transaction fee → no GST credit, Xero rate `Input Taxed` by default) shown in the review queue, and later optionally sent through the Xero API as spend-money transactions instead of a CSV.

## Answered

- The organisation is **Australian** (GST 10%, ATO); `en-NZ` is only the template's language (confirmed 2026-12-06).
- Refunds and FX fees: **separate lines**, one CSV line per printed statement line. Reasons in [`gst-rules-research.md`](gst-rules-research.md).
- Tax codes for FX fees and spoilage: decided from ATO sources in [`gst_au.yaml`](../rules/gst_au.yaml) (section A, card statement lines); the Xero tax-rate names are a per-client setting the accountant can change later.
