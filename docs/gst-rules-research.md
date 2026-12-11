# GST rules research (Australia), 2026-12-06

Why this file exists: the accountant pointed us to the [ATO GST pages](https://www.ato.gov.au/businesses-and-organisations/gst-excise-and-indirect-taxes/gst) instead of writing rules. This file records what we concluded from public sources, how sure we are, and the two questions we answered without asking. The machine-readable result is [`rules/gst_au.yaml`](../rules/gst_au.yaml).

## The one decision that matters: how much GST credit

Under **Simpler BAS** (GST turnover under $10 million, the default for small business) a business reports only G1 (total sales), 1A (GST on sales) and 1B (GST on purchases). Purchases with no GST are not reported at all ([ATO Simpler BAS guide](https://www.ato.gov.au/businesses-and-organisations/preparing-lodging-and-paying/business-activity-statements-bas/goods-and-services-tax-gst/simpler-bas-gst-bookkeeping-guide)).

So for purchases, a wrong answer to **"is there claimable GST, and how much?"** changes the BAS, while the choice between Xero's no-GST tax rates (`GST Free Expenses`, `Input Taxed`, `BAS Excluded`) does not change the amount lodged. Bookkeepers disagree on that label, even on the [ATO community forum](https://community.ato.gov.au/s/question/a0J9s0000001GPZ/p00039387). Our design:

- **Rule (fixed, sourced):** `gst_credit` = full, none, business-use share, mirror, or check.
- **Setting (per client, editable):** which Xero tax rate name each decision maps to.

The accountant therefore does not need to tell us their tax codes up front. They can change the mapping later without touching the rules.

## Question answered without asking: refunds and FX fees, separate or netted?

(This applies to card statements, which now live in [`restaurant-ops`](../../restaurant-ops/ROADMAP.md). Section A of `gst_au.yaml` is used there.)

**Separate, always: one CSV line per printed statement line.** Reasons:

1. Xero reconciles statement lines one by one, so the imported file should mirror the bank's statement.
2. Our self-check (opening + lines = closing balance, to the cent) only works if no line is merged or dropped.
3. The tax treatment differs: a foreign transaction fee has no GST (bank fee, financial supply), while the purchase it belongs to may have GST. Netting would hide that.
4. Audit trail: a refund should point to the purchase it reverses, not silently shrink it.

## Findings by item

| Item | Conclusion | Confidence | Sources |
|---|---|---|---|
| Bank fees, card fees, interest | No GST, no credit (financial supplies, input taxed) | high | [ATO: when you cannot claim](https://www.ato.gov.au/businesses-and-organisations/gst-excise-and-indirect-taxes/gst/claiming-gst-credits/when-you-cannot-claim-a-gst-credit), [ATO: financial supplies](https://www.ato.gov.au/businesses-and-organisations/gst-excise-and-indirect-taxes/gst/when-to-charge-gst-and-when-not-to/input-taxed-sales/financial-supplies), [ATO BNPL guidance](https://www.ato.gov.au/law/view/pdf/adhoc-sgml/gst-buy-now-pay-later-c1.pdf) |
| International transaction fee | No GST (bank fee / currency exchange); no ATO page names this fee explicitly | medium | same as above |
| Purchase over $82.50 incl. GST | Credit needs a tax invoice; the card statement is not one | high | [ATO: when you cannot claim](https://www.ato.gov.au/businesses-and-organisations/gst-excise-and-indirect-taxes/gst/claiming-gst-credits/when-you-cannot-claim-a-gst-credit) |
| Vehicle registration fee | Outside GST: government fee for an authorisation (Division 81). TAS fee schedule shows GST "No"; VIC notices show GST only on the TAC part | medium (regulation text 81-15 not read yet) | [ATO Division 81](https://www.ato.gov.au/businesses-and-organisations/corporate-tax-measures-and-assurance/government-entities/gst-for-government/payments-to-government-agencies-under-division-81), [TAS fees](https://transport.tas.gov.au/__data/assets/pdf_file/0007/520882/Fees_2024-25.pdf) |
| CTP | GST included and claimable since 1 July 2003 | high | [MAIC QLD](https://maic.qld.gov.au/gst/), [SA CTP](https://www.ctp.sa.gov.au/vehicle-owners/ctp-premiums/input-tax-credits) |
| Insurance premium + emergency services levy | GST = 10% of (premium + levy); stamp duty is then charged on the GST-inclusive total and is not itself subject to GST | high (NSW); other states to check | [Revenue NSW](https://www.revenue.nsw.gov.au/taxes-duties-levies-royalties/insurance-duty), [ATO insurance](https://www.ato.gov.au/business/gst/in-detail/your-industry/financial-services-and-insurance/gst-and-insurance/) |
| Business-use share of a vehicle | GST credits only to the extent of business use | high | [ATO motor vehicles](https://www.ato.gov.au/business/gst/in-detail/your-industry/motor-vehicle-and-transport/gst-and-motor-vehicles/) |
| Overseas services, digital, low value goods | No GST when sold to a GST-registered business that gives its ABN. If charged in error: ask for a refund; a credit needs a valid tax invoice. Reverse charge only if not fully creditable | medium | [ATO cross-border B2B](https://www.ato.gov.au/businesses-and-organisations/international-tax-for-business/in-detail/doing-business-in-australia-or-overseas/gst-cross-border-transactions-between-businesses), [ATO reverse charge](https://www.ato.gov.au/businesses-and-organisations/gst-excise-and-indirect-taxes/gst/in-detail/rules-for-specific-transactions/international-transactions/reverse-charge-gst-on-offshore-goods-and-services-purchases) |
| Imported goods over $1,000 | GST paid at the border, shown on customs/broker papers, not the supplier invoice | medium | [ATO importing](https://www.ato.gov.au/businesses-and-organisations/gst-excise-and-indirect-taxes/gst/in-detail/rules-for-specific-transactions/international-transactions/australian-business-importing-goods-and-services) |
| Spoilage of trading stock | Treated as a tracking tag; GST adjustment on destroyed stock **not confirmed** | low | to check: GSTR 2000/19 (adjustment events) |

## Still open (we check these ourselves, no need to ask)

- [ ] Read GST Regulations 2019, reg. 81-15 (current compilation) for vehicle registration fees.
- [ ] Insurance levy and duty order in VIC, QLD, SA, WA.
- [ ] GSTR 2000/19 for destroyed or spoiled trading stock.
- [ ] Xero AU tax rate names, in the Demo Company.
- [ ] Entertainment purchases (meals): when the GST credit is denied.

## What the accountant reviews later (optional, ~30 min)

The table above and the `xero_tax_rate_defaults` mapping. Their changes go in `CHANGELOG.md`, with the reason.
