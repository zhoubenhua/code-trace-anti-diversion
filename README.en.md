# One Code Per Item · Anti-Diversion & Traceability · 码迹云

Issue codes to a batch of goods, then see where the goods actually go: which city the first scan came from, who scanned it, and whether it left the authorised territory. When something goes wrong, enter one code, one batch or one dealer — 30 seconds to a verdict and an exportable recall list.

One code base, two labelling modes: one code per item, or one code per case. No packaging change, no hardware, no dealer training.

> This repository documents the method and the business boundaries. **No source code, no customer data.** How to work with us is at the end.

[中文版](README.md)

---

## The two problems this solves

**Diversion.** A manufacturer assigns territories to dealers; the goods turn up discounted in a different city. The usual answer is salespeople walking markets, photographing shelves and reading through invoices. Here, goods are bound to a dealer by batch at dispatch, and the first scan records the city. Compare the two: outside the territory is diversion, and nobody has to drive there.

**Traceability.** Regulators ask, customers ask, and a recall has to be scoped. One code, one record — the scan page carries production date, shelf life, material origin and whether it has been reported to the regulator. That page is evidence, not marketing.

Both are two faces of the same anxiety: where is the goods, who is selling it, and if it goes wrong how much can we circle.

---

## Two labelling modes, customer picks

| | One code per item | One code per case |
|---|---|---|
| Applied to | Every unit | Carton, pallet, packing list |
| Label cost | Per-unit printing + per-unit labour | One carton label, close to zero |
| What it enables | Unit-level authenticity, consumer rewards, recall down to a single unit | Code assignment and reporting, case-level trace and recall |
| Fits | Anti-counterfeit, marketing, higher-value goods | Tight budget, few hands, compliance first |

The point: **this is not two systems.** Same code base, same switch. Start case-level today; move to item-level tomorrow for anti-counterfeit or consumer campaigns — the history stays. Vendors usually sell case-level as a separate product line, sometimes with different hardware.

Recall scope is arithmetic: one code on the whole batch means the whole batch is recalled. Code per case cuts "5,000 units" down to "100 units per case" at almost no extra label cost.

---

## How diversion is detected

Not with handheld scanners, not with a dealer app, not with manually entered distribution data. Three things:

1. **Bind at dispatch.** Goods are attached to a dealer by batch, one record per batch.
2. **First-scan geolocation.** The first scan of a code records city and time. That is where the goods physically arrived first.
3. **Compare.** First-scan city outside the authorised territory is diversion. If one batch scatters across several cities, units are counted per city — the over-territory city is obvious.

Why first scan and not every scan: consumers, staff and inspectors all scan, and later scans can happen anywhere. Only the first one says where the goods went.

---

## What the console looks like

Real screens from a running system. Sample data, not mock-ups. UI labels were translated to English for this page; the console itself runs in Chinese.

**Overview** — scan trend for the last 7 days, location source (GPS and IP estimate counted separately), top scan cities, recent alerts. Before calling diversion, check whether GPS is present: IP-only location is not used as evidence.

![Overview](screenshots/en-01-dashboard.jpg)

**Scan records** — one row per code: visitor, city, IP, timestamp. GPS and IP estimate are distinguished by a tag in the same field. Export from here too.

![Scan records](screenshots/en-02-scan-records.jpg)

**Regulatory reporting** — connects to the Shanghai food-safety traceability platform. With appKey/appSecret configured, batches are reported on schedule; the pending queue below shows how many hours are left before the 24-hour deadline, so nobody counts by hand.

![Regulatory reporting](screenshots/en-03-gov-report.jpg)

**Dealer receipt page** — a dealer scans once and that is the proof of delivery. No app, no sign-up. Received quantity is recorded, the handler is traceable, and a shipped-versus-received mismatch is visible on the spot.

![Dealer receipt](screenshots/en-04-dealer-receipt.jpg)

---

## When something goes wrong

Open Traceability → Incident locate, enter the code, the batch number or the dealer name. One page returns:

- codes involved, units involved, batch, dealer, number of cities
- **how many units have not been reported to the regulator**
- unit count per city
- one-line verdict: contained, or already spread across several cities

Then click Export recall list: an Excel file with code value, type, units, product, batch, dealer, production date, first-scan time, first-scan city, reported status. Send it to dealers and to the regulator.

Most vendors hand you a 30,000-row dump and let you filter it yourself. That is the difference those 30 seconds buy.

---

## Shanghai food traceability platform: how far this actually goes

Since 2024, pre-packaged food produced in Shanghai must carry a code on 100% of outer packaging. That is a hard requirement, not a nice-to-have.

**What is implemented:**

- Every code in the report payload carries code value, code type, units, production date, shelf life, batch number and material origin
- The payload adds a `circulation` block: scan city and scan time per code (max 200 entries per payload, no IP, no device information)
- Successful reports write the status back into the code ledger; failures are flagged and visible in both the ledger and the code record
- Payloads can be previewed, so the customer can see exactly what was sent

**Boundaries that must be stated:**

- The platform's public query page searches by **product barcode**, not by our codes. What a customer sees there is product + batch + quantity + production date + distribution.
- Whether the platform exposes per-code lookup by our code value depends on their API capability and on the appKey/appSecret application; the integration response is the only authority.
- Without appKey/appSecret, reports land in a local failure list and never reach the platform. That is a deployment prerequisite, not a defect.

In one sentence for a customer: every code and every scan trail is reported as the platform requires, we can locate any single code inside our own system, and the batch data on the platform side matches.

---

## What it does, and what it does not

**Does:**

- Item-level or case-level codes on one code base, switchable
- Bind dealers by batch; detect diversion from first-scan location
- Look up one code, one batch; incident locate; recall list export
- Scan page carries production date, shelf life, material origin, reporting status
- Integration with the Shanghai food traceability platform, per-code scan trail included
- Custom packaging units: carton, box, bag, pallet, drum, basket, bundle, pack, bottle, can, roll

**Does not:**

- No full chain at item level (material → line → logistics → store). That means changing packaging, changing the line, and a 3–6 month project only large manufacturers can carry. Material and origin are recorded at batch level.
- No three-level packaging nesting. Pharma and dairy need it; small manufacturers neither understand nor use it. The model here is one code = one packaging unit = N units.
- No hardware. No scanners sold, no collectors installed.
- No packaging structure changes, no chips.

---

## Five differences from typical vendors

1. **Not priced per code.** The market charges per code or in tiers, so volume becomes the customer's problem. Here it is an annual fee; the number of codes issued never shows up on the bill.
2. **Case-level does not require a second system.** One code base, one switch, upgrade to item-level whenever.
3. **Incident located in 30 seconds.** Keyword in, verdict out, recall list exported — no counting rows.
4. **Reporting includes per-code trails.** Not just output volume and batch: every code's scan city and time goes out as `circulation`.
5. **Support staff can use it.** Looking up a code does not need admin rights, so "where did this bottle come from" gets answered on the call.

---

## Demo environment

No credentials in a public repository. Message me and I will issue a read-only account.

It is the running production database, not a purpose-built demo page. Four places to look: product management, code generation rules, code ledger, traceability (one code / one batch / incident locate).

---

## Licence and contact

Documentation: CC BY-NC-ND 4.0 (share with attribution, no commercial modification).
「码迹云」and this design are owned by Shanghai Mazhi Software Co., Ltd. (上海码知软件有限公司).

- Zhou Benhua, Shanghai, China (UTC+8)
- WeChat / phone: +86 136 7195 4865
- Email: zhoubenhua@163.com

**Three kinds of partner we are looking for:**

1. **Brands** — you have dealers, you fear diversion, or a regulator requires codes and reporting. Start with one batch.
2. **Printers and label converters** — your customers need item-level coding and you lack the backend.
3. **Peers** — first-scan geolocation, cross-region diversion detection, regulatory payload integration. Happy to compare notes.
