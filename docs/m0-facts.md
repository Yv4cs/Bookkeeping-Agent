# M0 domain facts (AU GST, state duties, Xero)

Purpose: close the open items in `docs/gst-rules-research.md` before building. Research date: 2026-12-11 (all "accessed 2026-12-11").

Method and honesty note: legislation.gov.au, state revenue sites and `xero.com` pages were fetched directly where possible. Three limits applied:

- `developer.xero.com` and `central.xero.com` pages are rendered by JavaScript. The fetch tool returned only page titles for most of them. For those, the fact below comes from the page's search-result summary (the owner's own domain, still primary) and is marked "(search summary)". Treat those as medium confidence until read in a browser.
- `ato.gov.au` returned HTTP 403 to the fetch tool. ATO claims are therefore "(search summary)" only.
- Anything I could not trace to a page is under "Not confirmed".

---

## 1. GST Regulations 2019, reg 81-15; CTP; rego notices

Source: [GST Regulations 2019 compilation](https://www.legislation.gov.au/F2019L00417/2025-11-01/2025-11-01/text/original/epub/OEBPS/document_1/document_1.html), accessed 2026-12-11 (compilation dated 2025-11-01; the "latest" link was not usable).

Finding:

| Point | Result | Confidence |
|---|---|---|
| Structure | Div 81: reg 81-10.01 (fees that ARE consideration, so taxable), reg 81-15.01 (fees that are NOT consideration), reg 81-15.02 (overlap rule). Rego is not named in either list. | high (read) |
| 81-10.01 examples | Parking in a ticketed/metered space; road tolls; facility use; waste disposal; pre-lodgement advice; some non-regulatory government supplies. | high (read) |
| 81-15.01 examples | Kerbside waste collection; natural-resource royalties; industry levies; regulatory cost-recovery charges; court-related fees; national park entry. Text includes a "supply of a regulatory nature" limb. | high (read, summarised) |
| Vehicle registration, number plates, transfer fees | NOT named in reg 81-10.01 / 81-15.01 (the fetch tool confirmed the sections do not mention them). So their outside-GST status rests on (a) taxes/fees not being consideration under GST Act s 81-5/81-10 and (b) the regulatory-supply limb. The ATO's taxi-industry issues register reportedly lists motor vehicle registration fees and number-plate charges in QLD, TAS and ACT as GST-exempt ([ATO register](https://www.ato.gov.au/law/view/print?DocID=GIR/taxi-industry-ch7), search summary only). | medium |
| Registration fee itself | Outside GST (government fee/tax). Consistent with TAS fee schedule already cited and with VIC: VicRoads form says the GST shown on the TAC charge is "the only GST" in the total ([VicRoads form](https://www.vicroads.vic.gov.au/-/media/files/formsandpublications/registration/vehicle_registration_form.ashx), search summary). | medium |
| CTP | GST Regs have a whole Division 79 "Compulsory third party schemes" (reg 79-35.01 lists CTP ancillary payments). CTP premium is a taxable (GST-inclusive) supply; credit claimable by GST-registered business with business use. | high for GST-inclusive (QLD/SA pages) |
| QLD CTP | [MAIC](https://maic.qld.gov.au/for-drivers/ctp-insurance-premiums/gst/): "you may be able to claim back the GST on your CTP premium as an Input Tax Credit Entitlement (ITCE)"; private-only use cannot claim. CTP "is part of the total vehicle registration cost" and is shown on the DTMR renewal notice. MAIC publishes separate premiums for ITCE vs non-ITCE owners. | high |
| SA CTP | [SA CTP Regulator](https://www.ctp.sa.gov.au/vehicle-owners/ctp-premiums/input-tax-credits): "Premiums are higher for motor vehicle owners who are entitled to an ITC"; the rego form asks "Is anyone entitled to claim an input tax credit on this vehicle?". | high |
| WA CTP (MII) | [WA Transport](https://www.transport.wa.gov.au/licensing/vehicle/license-vehicle/motor-injury-insurance): premium collected with licensing (2026/27 private car $520.50). ICWA premium schedule: GST 10% charged on premiums; insurance duty "10 per cent of premium plus GST" ([ICWA schedule](https://www.icwa.wa.gov.au/__data/assets/pdf_file/0019/110593/Premium-Schedule-24-25.pdf), search summary). | medium |
| VIC TAC | [VicRoads](https://www.vicroads.vic.gov.au/registrations/fees-and-charges/vehicle-fees): renewal = registration fee + TAC charge; first registration adds motor vehicle duty and plate fee. TAC says GST and insurance duty are included in the charge ([TAC](https://www.tac.vic.gov.au/about-the-tac/our-organisation/transport-accident-charge), search summary). | medium |
| NSW | Service NSW: CTP is included in the registration renewal ([Service NSW](https://www.service.nsw.gov.au/transaction/renew-a-vehicle-registration)). No page found stating GST split on the NSW notice. | NOT CONFIRMED for GST wording |
| Stamp duty on CTP | VIC: TAC charge includes insurance duty (above). QLD: [QRO rates](https://qro.qld.gov.au/duties/insurance-duty/rates/) returned "a flat rate of 10 cents applies to the premium" for CTP (wording odd; read the page before coding). Others: not found. | low |

Design consequence: on QLD and SA the CTP amount on the notice already differs depending on whether the owner is GST-entitled. The extractor must ask the setting "is this vehicle ITC-entitled?" and not assume 1/11 of every CTP line.

---

## 2. Motor/general insurance: GST and state duty (VIC, QLD, SA, WA)

| State | GST on premium | Duty rate | Duty base | Source |
|---|---|---|---|---|
| VIC | Yes (premium is GST-inclusive) | Non-business 10%. Business insurance 7% for contracts effected/renewed 1 Jul 2026 to 30 Jun 2027; falls 1% per year, abolished from 1 Jul 2033. Mixed policies: apportion, other part 10%. Motor-vehicle classification (business vs non-business): NOT CONFIRMED | "calculated as a percentage of the premium, including GST and commissions" | [SRO understanding](https://www.sro.vic.gov.au/businesses-and-organisations/insurance-duty/understanding-insurance-duty), [SRO rates](https://www.sro.vic.gov.au/about-us/rates-and-statistics/current-rates/insurance-policies-current-rates) |
| QLD | Yes | Class 1 and Class 2 general (Class 2 includes motor vehicle other than CTP): 9% | "9% of the premium paid (including GST)"; GST "considered part of the premium" | [QRO rates](https://qro.qld.gov.au/duties/insurance-duty/rates/) |
| SA | Yes | General insurance 11% of premium subject to duty | GST-inclusive per RevenueSA summary; the fetched rates page itself did not say so | [RevenueSA rates](https://revenuesa.sa.gov.au/stamp-duty-insurance/rates) (search summary for GST point) |
| WA | Yes | 10% of total premium; motor vehicle is general insurance | "amount paid to the insurer, and any GST that applies is included" | [WA Dept of Finance](https://www.wa.gov.au/organisation/department-of-finance/insurance-duty) |

Duty on top of GST (GST-inclusive base): confirmed for VIC, QLD, WA by the pages above; SA by search summary. Same shape as NSW, so the `gst_au.yaml` note is correct for all five.

Is duty itself outside GST? Taxes (stamp duty, payroll tax, rates) are not consideration under Div 81. ATO Div 81 page says taxes are GST-exempt ([ATO](https://www.ato.gov.au/businesses-and-organisations/corporate-tax-measures-and-assurance/government-entities/gst-for-government/payments-to-government-agencies-under-division-81), search summary; page itself 403). Confidence medium-high. Practical effect: GST = 1/11 of (premium + GST), duty line carries no GST.

Fire/emergency services levy on insurance: VIC removed it from premiums from 1 Jul 2013 and collects via council rates; the Emergency Services and Volunteers Fund replaced the Fire Services Property Levy from 1 Jul 2025 ([SRO ESVF](https://www.sro.vic.gov.au/owning-property/emergency-services-and-volunteers-fund)). So VIC policies carry no levy line. QLD, SA, WA: no insurance-based levy found, but NOT CONFIRMED by a direct page.

---

## 3. Xero AU tax rates and Accounting API TaxType codes

Source: [Accounting API Types and Codes](https://developer.xero.com/documentation/api/accounting/types), [Tax Rates](https://developer.xero.com/documentation/api/accounting/taxrates), [Simpler BAS dev blog](https://devblog.xero.com/making-bas-simple-australia-only-be87da67654c) (all search summaries; tables not rendered by the fetch tool).

| Display name | TaxType | Rate | Note |
|---|---|---|---|
| GST on Income | OUTPUT | 10% | |
| GST on Expenses | INPUT | 10% | |
| GST Free Income | EXEMPTOUTPUT | 0% | |
| GST Free Expenses | EXEMPTEXPENSES | 0% | not usable on revenue accounts |
| BAS Excluded | BASEXCLUDED | 0% | |
| GST on Imports | GSTONIMPORTS | 0% | system rate, returned on GET only (cannot be created) |
| Input Taxed | INPUTTAXED | 0% | create/update type per docs |
| GST on Capital | CAPEXINPUT | 10% | |
| GST Free Capital | EXEMPTCAPITAL | 0% | system |
| GST on Capital Imports | GSTONCAPITALIMPORTS | | system |
| GST Free Exports | EXEMPTEXPORT | 0% | system |

CAPEXINPUT, GST on Capital: the summaries disagree on whether it is a system-only or creatable type; confirm by calling `GET /TaxRates` on the Demo Company.

**Contradiction with the yaml (important):** the Simpler BAS dev blog says that for customers on basic tax rates five system rates are set to ARCHIVED: GST on Capital, GST on Capital Imports, GST Free Capital, Input Taxed, GST Free Exports. New customers get basic rates by default. Creating a transaction with an archived rate returns HTTP 400. GST on Expenses, GST on Income, GST Free Expenses, BAS Excluded, GST on Imports stay ACTIVE. So `Input Taxed` may not exist or may be archived in a client's org. The blog is several years old; verify in the Demo Company.

---

## 4. Xero bill import CSV and Invoices API

Import CSV: [Import bills and credit notes (AU)](https://central.xero.com/0/article/Import-bills-and-credit-notes-AU) exists, but its content was not retrievable (JS-rendered, empty fetch). Column names, per-line tax-rate and currency columns, and row/file limits: **NOT CONFIRMED**. Action: download the template from a Demo Company once (Business > Bills to pay > Import) and record it. The related Xero help page for bank statement CSV says mandatory columns carry an asterisk and the header must be row 1 (search summary).

Accounting API Invoices ([page](https://developer.xero.com/documentation/api/accounting/invoices), [Creating Invoices guide](https://developer.xero.com/documentation/best-practices/data-integrity/creating-invoices/), search summaries):

| Field | Rule |
|---|---|
| Type | `ACCPAY` = bill (supplier invoice) |
| Status | `DRAFT` accepted on create (guide examples use Status DRAFT) |
| LineAmountTypes | `Exclusive` (default if omitted), `Inclusive`, `NoTax` |
| LineItems[].TaxType | Set per line. Guide: specify TaxType per line item and do not post TaxAmount; check totals match. |
| LineItems[].AccountCode / Quantity / UnitAmount | as in guide examples |
| CurrencyCode / CurrencyRate | only for foreign currency; if CurrencyRate omitted, Xero applies the XE rate for the day. Units are [foreign] PER [base] (AUD); integrations commonly invert it ([Multicurrency guide](https://developer.xero.com/documentation/best-practices/data-integrity/multicurrency/)). Bad rates only produce warnings, the request still succeeds. |
| Currency lock after payment | The multicurrency guide has a section "changing a currency after a payment has been made", but its text was not retrievable. **NOT CONFIRMED**; plan on "cannot change once a payment is applied" and set currency correctly at draft time. |

---

## 5. Multi-currency: plans and Demo Company

AU plans (prices AUD incl GST, Xero says "reserves the right to change pricing at any time"): [xero.com/au/pricing-plans](https://www.xero.com/au/pricing-plans/) and [multi-currency page](https://www.xero.com/au/accounting-software/use-multiple-currencies/).

| Plan | Multi-currency | Evidence |
|---|---|---|
| Comprehensive ($107/mo after intro) | Yes | pricing page table + multi-currency page |
| Ultimate 10 / 20 / 50 | Yes | pricing page table (Ultimate 100 page exists; inclusion not read) |
| Ultra | Yes | [Ultra page](https://www.xero.com/au/pricing-plans/ultra/): invoice and accept payments in multiple currencies |
| Grow ($78/mo) | No | not in feature list on the multi-currency page |
| Ledger, Cashbook, Ignite | NOT CONFIRMED (not listed) | |

Page quote: "If you have a trial organisation or pricing plan with multi-currency, you can add a foreign currency in Xero." Currencies cannot be removed once added ([Multicurrency guide](https://developer.xero.com/documentation/best-practices/data-integrity/multicurrency/), search summary).

Demo Company (AU) multi-currency: **NOT CONFIRMED**. The docs mention multi-currency system accounts for AU demo companies, but no official page says foreign currencies are enabled. Check Settings > Currencies in the Demo Company.

---

## 6. Xero API access

| Topic | Finding | Source |
|---|---|---|
| Flow | Web app: standard authorization code flow with client secret; PKCE flow exists for apps that cannot hold a secret (no client secret; refresh sends client id only). Auth code is single-use, expires after 5 minutes. | [auth-flow](https://developer.xero.com/documentation/guides/oauth2/auth-flow/), [PKCE](https://developer.xero.com/documentation/guides/oauth2/pkce-flow/) (search summary) |
| Token lifetimes | access_token 30 min; id_token 5 min; refresh_token 60 days (only returned with `offline_access`). Each refresh returns a new refresh token and the old one stops working; a 30-minute grace period allows retry if the response was lost. | [token types](https://developer.xero.com/documentation/guides/oauth2/token-types/) (search summary) |
| Granular scopes | Apps created on or after 2 Mar 2026 use granular scopes by default; apps created before can request them from April 2026. `accounting.transactions` splits into `accounting.invoices`, `accounting.payments`, `accounting.banktransactions`, `accounting.manualjournals`. FAQ example: replace `accounting.transactions` with `accounting.invoices`. Missing scope returns 401 with `WWW-Authenticate: insufficient_scope`. Existing tokens are not upgraded; users must reauthorise. | [FAQ](https://developer.xero.com/faq/granular-scopes) (fetched), [changelog](https://developer.xero.com/changelog) (fetched) |
| Deprecation date | Existing apps must migrate by 13 September 2027 (changelog entry of 6 Aug 2026); FAQ says only "September 2027". | changelog, FAQ |
| Scopes to create a draft bill | `accounting.invoices` is confirmed for invoices/bills. Reading contacts, accounts and tax rates likely needs `accounting.contacts` (or read variant) and `accounting.settings.read`; exact names NOT CONFIRMED (scope page not rendered). Add `offline_access`. Journals now need Advanced tier + certification (changelog 4 Mar 2026), not needed here. | |
| Rate limits (per tenant) | 60 calls/minute; 5 concurrent; daily 1,000 (free) or 5,000 (paid) per org; app-wide 10,000/minute. 429 with `Retry-After`. | [rate limits](https://developer.xero.com/documentation/best-practices/api-call-efficiencies/rate-limits/) (search summary) |
| Developer tiers (AUD ex tax/month) | Starter free: 5 connections, 1,000 calls/day per org. Core $35: 50 connections, 10 GB egress, 5,000/day. Plus $245: 1,000 connections. Advanced $1,445: 10,000 connections. Enterprise: on application. Overage $2.40/GB. No effective date stated on the page. | [developer.xero.com/pricing](https://developer.xero.com/pricing) (fetched) |
| Demo Company | Connect through the normal auth flow and choose "Demo Company" at the consent screen. Whether a Demo connection counts against the Starter 5-connection cap: NOT CONFIRMED. | |

For this project (portfolio demo, a few orgs): Starter tier is enough.

---

## 7. GST Act Division 69, entertainment

Correction to the premise: section 69-10 is **not** the entertainment rule. Contents of [GST Act compilation](https://www.legislation.gov.au/C2004A00446/2026-01-01/2026-01-01/text/original/epub/OEBPS/document_1/document_1.html): s 69-5 "Non-deductible expenses do not give rise to creditable acquisitions or creditable importations"; s 69-10 "Amounts of input tax credits for ... certain cars" (the car limit); Subdivision 69-B ss 69-15 to 69-55 are the meal entertainment and entertainment facility elections.

- Rule: the GST credit is denied to the extent the expense is not deductible for income tax (ITAA 1997 Div 32 denies deduction for entertainment), via s 69-5.
- Exception: where entertainment is provided as a fringe benefit (FBT-liable), Div 32 does not deny the deduction, so the credit stands. Entertaining clients: no credit. Staff entertainment: credit only if it is a fringe benefit and creditable ([GSTR 2001/3](https://www.ato.gov.au/law/view/print?DocID=GST%2FGSTR20013%2FNAT%2FATO%2F00001&PiT=99991231235958), search summary).
- Meal entertainment under an FBT exemption (s 57A FBTAA) is not a fringe benefit, so the credit can still be denied ([CR 2016/43](https://www.ato.gov.au/law/view/document?docid=CLR%2FCR201643%2FNAT%2FATO%2F00001), search summary).
- Subdivision 69-B: an entity may elect the 50/50 or 12-week-sample method for meal entertainment; credit then matches the FBT election. Without election, credit is limited to the deductible portion.
- Rule of thumb for the tool: restaurant/entertainment lines are "check", never auto full credit.

---

## Impact on gst_au.yaml / ROADMAP (recommendations, not applied)

1. `xero_tax_rate_defaults.input_taxed_purchase`: do not hard-code `"Input Taxed"`. Per the Simpler BAS blog it is ARCHIVED on basic-rate orgs and creating with it returns 400. Make the sync step read `GET /TaxRates`, and fall back to `GST Free Expenses` (INPUTTAXED unavailable) or `BAS Excluded`; add TaxType codes next to names (INPUT, EXEMPTEXPENSES, BASEXCLUDED, GSTONIMPORTS) and store codes, not names.
2. Add an `itc_entitled` vehicle setting. QLD and SA CTP premiums on the notice already differ for ITC-entitled owners (premium is higher). `ctp_premium` note should say "GST included only if the notice/premium class is ITCE", not "1/11 always".
3. `insurance_duty` base: raise confidence for VIC, QLD, WA (confirmed GST-inclusive). Add rate table: VIC 10% non-business / 7% business (2026-27, falling to nil by 2033); QLD 9%; SA 11%; WA 10%. Split `stamp_duty` into insurance duty and motor vehicle (transfer) duty.
4. `rego_registration_fee` and `rego_plates`: rewrite sources: reg 81-15.01 does not name them; rely on GST Act Div 81 (taxes/fees not consideration) plus the ATO register. Keep medium confidence; keep `rego_plates` as `check` for custom plates.
5. `insurance_esl`: VIC has no levy on insurance since 2013. Keep `insurance_esl` for NSW only; mark other states "none found".
6. `card_purchase_local` flag: replace "Entertainment: GST credit may be denied" with the actual rule: s 69-5 via ITAA Div 32; client entertainment denied; staff entertainment depends on FBT; add meal entertainment election to client settings.
7. ROADMAP M0/M1: request scopes `accounting.invoices`, `accounting.contacts`, `accounting.settings.read`, `offline_access` (verify names in the Developer portal), register as a post-2 March 2026 app (granular by default); store the rotating refresh token atomically; respect 60/min and 5 concurrent; Starter tier (free, 5 connections) is sufficient.
8. Draft-bill payload: `Type=ACCPAY`, `Status=DRAFT`, `LineAmountTypes` Exclusive or Inclusive per document, per-line `TaxType`, no `TaxAmount`, `CurrencyCode` plus `CurrencyRate` (foreign per AUD) for FX bills; omit rate to use XE rate. FX bills need a multi-currency org (Comprehensive or higher, or Ultra/Ultimate); the Demo Company needs a manual check.

## Not confirmed

- Xero bill import CSV: column names, per-line tax and currency columns, limits.
- Whether a bill's currency is locked once a payment is applied (doc section exists, text not read).
- Whether the AU Demo Company has multi-currency enabled.
- Multi-currency on Ledger, Cashbook, Ignite, Ultimate 100.
- Exact granular scope names for contacts, accounts and tax rates; whether a Demo Company counts toward the 5-connection Starter cap.
- Xero TaxType table verified only through search summaries; CAPEXINPUT creatable vs system-only; current archived status of Input Taxed (blog is old).
- Direct ATO pages (403): Div 81 guidance, taxi register (rego and number-plate GST-exempt), GSTR 2001/3 paragraphs. Verify in a browser.
- Verbatim reg 81-15.01 limb that covers registration and number plates; transfer fee treatment.
- GST wording on NSW rego/CTP notices; stamp duty on CTP in QLD ("10 cents"), SA, WA, NSW.
- Whether VIC motor policies for businesses fall under the 7% business rate.
- SA duty base wording on the SRO page itself; any insurance-based emergency levy in QLD, SA, WA.
