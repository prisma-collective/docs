---
sidebarTitle: Fictional Practice & Testing Samples
---

# Fictional Practice Scenarios and Synthetic Interview Packages

All names, organisations, phone numbers, email addresses, and URLs on this page are **100% fictional**. Use this material for:
1. **Live interviewer practice** (triad roleplay exercises during onboarding and regional refreshers — zero real personal data, no recording).
2. **End-to-end hub upload and redaction testing** (verifying local transcription, privacy filtering, and Hub Lead review before real fieldwork begins).

---

## 1. Quick Triad Practice Sheet (English & Spanish — 25 Minutes)

Use this short guide for small-group training exercises (3 people per group: **Interviewer**, **Interviewee**, **Observer**; 2 observers in a group of 4). Run **3 rounds × 7 minutes** (`1 min simulated consent + 4 min open interview + 2 min observer feedback`), rotating roles each round, then spend **4 minutes** reflecting together. **Do not record and do not use real personal data.**

### Fictional Practice Roles (Pick One)
- **Role A — Local Shop / Cooperative Operator:** Struggles with cross-border supplier payments, currency volatility, or high settlement fees. *(ES: Dueño/a de comercio o cooperativa con problemas en pagos a proveedores o inflación.)*
- **Role B — Agricultural Coordinator / Exporter:** Deals with slow mobile-money payouts to farmers and strict European export traceability audits. *(ES: Coordinador/a agrícola con demoras en pagos o auditorías de trazabilidad para exportación.)*
- **Role C — Municipal or NGO Program Officer:** Faces messy beneficiary verification, slow bank transfers, or heavy donor audit paperwork. *(ES: Referente de ONG o municipio con dificultades para verificar beneficiarios o rendir fondos.)*

### 4 Neutral Starter Questions (EN / ES)
1. *"Walk me through a recent payment or verification process that was difficult or slow."* / *"Contame la última vez que tuviste un pago o registro difícil o lento."*
2. *"What tool or system do you use right now, and where does it break down or cost too much?"* / *"¿Qué herramienta o sistema usás hoy y dónde te frena o resulta caro?"*
3. *"What happened next? How did your team work around it?"* / *"¿Qué pasó después? ¿Cómo lo resolvieron?"*
4. *"If someone offered a new digital tool for this, what would make you say no immediately?"* / *"Si alguien te ofreciera una herramienta digital nueva para esto, ¿qué te haría decir que no de inmediato?"*

### Observer 4-Point Check
1. Did the interviewer explain purpose, voluntary choice, and privacy **before** starting?
2. Did they ask open, neutral questions about real experiences instead of pitching blockchain or Cardano?
3. Did they pause and listen instead of jumping in with solutions?
4. Did follow-up questions dig deeper (*"What happened next?"*, *"What did that cost?"*)?

---

## 2. How to Test the Four Privacy Choices on the Hub Upload & Review Workflow

Before any hub begins real interviews, test the three synthetic transcripts below across all four [Privacy Choices](/en/events/cpc/organising/enrolment/form-guidance/local-stakeholders):

| Privacy Choice | Expected Storage Destination | What the Filter & Hub Reviewer Must Verify |
| :--- | :--- | :--- |
| **1. `Private`** *(default)* | Encrypted Hub storage only. Never published. | Default state on upload. Approving under `Private` writes zero records to any public repository. |
| **2. `Research`** *(Anonymous — CPC only)* | Encrypted Hub storage only (restricted committee validation view). Never published publicly. | All personal names, organisation names, third-party names, phones, emails, and URLs are stripped; zero records written to any public repository. |
| **3. `Anonymous public`** | Published to team/hub repository (`anonymous`). Raw audio and full transcript stay locked in hub storage. | Review blocks approval while any personal name, third-party name, phone number, email, or link remains visible. Once redacted cleanly, approved summary publishes. |
| **4. `Public named`** | Published to team/hub repository (`public`). Raw audio stays locked in hub storage. | Approved interviewee statements publish with fictional name/role/organisation, while unconsented third parties (`Amina Bello`, `Peter Kamau`, `Lucía Fernández`) still have their private phone numbers and emails stripped. |

---

## 3. Synthetic Package 1: Lagos Hub (West Africa — Payment Corridors)

### Pre-Call Header
```text
[FICTIONAL TEST SAMPLE — DO NOT COUNT TOWARD QUOTA]
Withdrawal Code: SYNTH-WA-LOS-PAY-01
Hub & Region: Lagos Hub | West Africa (Lagos <-> Accra Corridor)
Focus Area: Wholesale B2B and MTO Cross-Border Payment Settlement
Stakeholder Category: 5. Payment Infrastructure (Non-Cardano Independent Aggregator)
Consent Choice: Anonymous public | External AI Training: No
```

### Unredacted Fictional Transcript (Embedded Identifiers to Catch)
> **Identifiers embedded for redaction testing:** `Chinedu Okafor` (Head of Treasury), `KoboBridge Corridor Settlement Ltd` (`Plot 42 Adeola Odeku Street, Victoria Island, Lagos`), `Amina Bello`, `Kwame Mensah` (`Osu PayGate Ghana`), `+234 803 555 0192`, `zero eight zero nine, five five five, zero four one one`, `amina.bello@kobobridge-example.ng`, `chinedu dot okafor at kobobridge dash example dot ng`, `https://treasury-desk.kobobridge-example.ng/otc-settlement`.

```text
Interviewer (Lagos Hub Team 1): Thank you for taking the time to speak with us today. Before we discuss any new settlement protocols, could you walk us through how your treasury desk currently clears cross-border trade and remittance payouts between Lagos and Accra?

Respondent (Chinedu Okafor, Head of Treasury, KoboBridge Corridor Settlement Ltd): Gladly. From our office at Plot 42 Adeola Odeku Street in Victoria Island, our domestic Naira collection leg in Nigeria is instant because we connect straight into NIBSS NIP through our settlement bank, and on the Ghanaian side our partner Kwame Mensah at Osu PayGate Ghana clears the local Cedi leg over GhIPSS GIP in under ten seconds. So domestic retail transfers are already solved.

The real bottleneck is the cross-border wholesale leg between Lagos and Accra. Because commercial bank correspondent lines take two to three business days and PAPSS liquidity is still thin for mid-sized import invoices between USD 30,000 and USD 150,000, my Chief Compliance Officer Amina Bello (her direct line is +234 803 555 0192 and her email is amina.bello@kobobridge-example.ng) currently clears about 80 percent of our wholesale corridor inventory through Tron TRC-20 USDT over-the-counter liquidity desks. You can also reach my desk at chinedu dot okafor at kobobridge dash example dot ng or on zero eight zero nine, five five five, zero four one one, and we log our daily batch quotes on https://treasury-desk.kobobridge-example.ng/otc-settlement.

When Nigerian importers fund us in Naira, we lose between 160 and 210 basis points converting into USDT and back into Ghanaian Cedis, and banking cutoff windows still leave us exposed for six to twelve hours overnight. Under the Investments and Securities Act 2025 and the SEC Nigeria ARIP framework, we have to document every counterparty wallet. If a Cardano stablecoin like USDCx or USDM wants to compete for our Lagos-to-Accra wholesale corridor, we would need a licensed local liquidity provider quoting tighter than 1.5 percent with same-hour Naira and Cedi settlement, because right now none of our OTC makers quote native Cardano pairs.
```

### Expected Redacted Output (`Anonymous public`)
```text
[APPROVED ANONYMOUS PUBLIC RECORD — SYNTH-WA-LOS-PAY-01]
Region & Hub: West Africa | Lagos Hub
Stakeholder Role: Head of Treasury at a licensed Nigeria–Ghana cross-border payment aggregator (Non-Cardano)
Privacy Scope: Anonymous public | AI Training: No

1. Current Workflow & Local Incumbents:
- Domestic legs are already solved in under 10 seconds by NIBSS NIP (Nigeria) and GhIPSS GIP (Ghana).
- Cross-border wholesale trade invoices (USD 30,000–150,000) face 2–3 day correspondent banking delays and thin mid-market PAPSS liquidity.
- Roughly 80% of wholesale corridor inventory currently clears via Tron TRC-20 USDT OTC desks at 160–210 bps round-trip spread with 6–12h overnight settlement exposure.

2. Regulatory & Compliance Reality:
- Operates under Nigeria's Investments and Securities Act 2025 and SEC Nigeria ARIP compliance rules requiring counterparty wallet documentation and Naira-only domestic settlement.
- Certainty: High on statutory authority; local counsel required for cross-border settlement net-off agreements.

3. Infrastructure Gaps & Counterevidence:
- Cardano stablecoin liquidity and local off-ramp rated Unmet today (zero OTC makers quoting native Cardano pairs).
- Clear threshold: domestic retail replacement is falsified; wholesale corridor adoption requires <1.5% spread and same-hour NGN/GHS settlement.
- Adoption Signal: Tier 4 (no active Cardano production usage).
```

---

## 4. Synthetic Package 2: Nairobi Hub (East Africa — Agricultural Export Traceability)

### Pre-Call Header
```text
[FICTIONAL TEST SAMPLE — DO NOT COUNT TOWARD QUOTA]
Withdrawal Code: SYNTH-EA-NBO-AGR-01
Hub & Region: Nairobi Hub | East Africa (Central Kenya Coffee Export Corridor)
Focus Area: Smallholder Cooperative Export Traceability (EU EUDR Compliance)
Stakeholder Category: 6. Agricultural Networks (Non-Cardano Coffee Cooperative Union)
Consent Choice: Research (Anonymous — CPC only) | External AI Training: No
```

### Unredacted Fictional Transcript (Embedded Identifiers to Catch)
> **Identifiers embedded for redaction testing:** `Grace Wanjiku`, `Kirinyaga Highland Growers Cooperative Union` (`Kutus Road Mill, Kerugoya, Kenya`), `Peter Kamau`, `Heinrich Vogel` (`AlsterRoast GmbH`, Hamburg), `+254 722 555 0148`, `+254 733 555 0921`, `p.kamau@kirinyagagrowers-example.co.ke`, `g.wanjiku@kirinyagagrowers-example.co.ke`, `https://eudr-portal.kirinyagagrowers-example.co.ke/polygons`.

```text
Interviewer (Nairobi Hub Team 1): How is your cooperative union currently handling farm-plot geolocation mapping and chain-of-custody audits for European coffee buyers under the EU Deforestation Regulation?

Respondent (Grace Wanjiku, Operations Director, Kirinyaga Highland Growers Cooperative Union): Over the past eight months at our Kutus Road Mill in Kerugoya, my lead GIS agronomist Peter Kamau (+254 722 555 0148, email p.kamau@kirinyagagrowers-example.co.ke) walked 14,200 smallholder coffee parcels with field enumerators and uploaded the GeoJSON boundary polygons into our central PostgreSQL database at https://eudr-portal.kirinyagagrowers-example.co.ke/polygons. You can also reach my office on +254 733 555 0921 or g.wanjiku@kirinyagagrowers-example.co.ke.

Where our current Postgres setup hits a wall is multi-buyer verification. When we deliver parchment coffee to the Nairobi Coffee Exchange, three different European buyers, including Heinrich Vogel at AlsterRoast GmbH in Hamburg, purchase split lots from the same wet-mill batch. Their European auditors refuse to rely on an editable CSV export from our server because an exporter's database administrator could alter plot coordinates or wet-mill delivery timestamps after harvest.

At the same time, two constraints are non-negotiable for us. First, under Section 40 of Kenya's Data Protection Act 2019, our farmers' national ID numbers, names, and phone numbers cannot be written to any public ledger outside Kenya. Second, 90 percent of our growers in Kirinyaga and Nyeri use basic feature phones and receive cherry advances exclusively over Safaricom M-Pesa USSD *334#. Farmers will never hold ADA tokens or pay blockchain transaction fees. If your team anchors one cryptographic Merkle root and cooperative verifiable credential per export container on Cardano while keeping farmer records inside our Kenyan server and payouts on M-Pesa, our Hamburg buyer has indicated they would co-fund a USD 2.50 per-tonne traceability check.
```

### Expected Redacted Output (`Research` — Vault-Only CPC Validation)
```text
[APPROVED RESEARCH RECORD — SYNTH-EA-NBO-AGR-01 — HUB STORAGE ONLY, NEVER PUBLISHED]
Region & Hub: East Africa | Nairobi Hub
Stakeholder Role: Operations Director at a Central Kenyan Coffee Cooperative Union (14,000+ smallholders | Non-Cardano)
Privacy Scope: Research (Anonymous — CPC only) | AI Training: No

1. Current Workflow & Multi-Party Gap:
- Cooperative stores 14,200 smallholder GeoJSON polygons in PostgreSQL and pays growers via Safaricom M-Pesa USSD (*334#).
- When parchment lots split across multiple European buyers at the Nairobi Coffee Exchange, EU EUDR auditors reject mutable CSV exports because a single administrator can alter plot coordinates or timestamps after harvest.

2. Regulatory & Data-Protection Reality:
- Kenya Data Protection Act 2019 (Section 40) forbids placing farmer national IDs, names, or phone numbers on a public ledger; PII must remain off-chain in Kenya, anchoring only batch proofs per export container.

3. Infrastructure Constraints & Commercial Signal:
- Basic feature phones (90% of growers) and M-Pesa payouts are mandatory; zero farmer wallet or ADA fee exposure.
- Commercial appetite: European roaster indicated willingness to co-fund ~USD 2.50/tonne batch anchoring.
- Adoption Signal: Tier 3 (strong problem owner and concrete commercial interest; no live deployment yet).
```

---

## 5. Synthetic Package 3: Buenos Aires Hub (Southern Cone — Cooperative USD Escrow)

### Pre-Call Header
```text
[FICTIONAL TEST SAMPLE — DO NOT COUNT TOWARD QUOTA]
Withdrawal Code: SYNTH-SC-BUE-PAY-01
Hub & Region: Buenos Aires Hub | Southern Cone (Buenos Aires <-> Montevideo Corridor)
Focus Area: B2B Cooperative & SME Programmable USD Milestone Escrow
Stakeholder Category: 4. Delivery Partners (Non-Cardano Software Export Cooperative)
Consent Choice: Anonymous public | External AI Training: No
```

### Unredacted Fictional Transcript (Embedded Identifiers to Catch)
> **Identifiers embedded for redaction testing:** `Martín Echeverría`, `Cooperativa de Trabajo SurCódigo Ltda.` (`Thames 1640, Palermo, Ciudad Autónoma de Buenos Aires`), `Lucía Fernández`, `Diego Salgado` (`Montevideo CloudLabs S.A.`), `+54 9 11 5555 0183`, `+598 99 555 041`, `lucia.fernandez@surcodigo-example.coop`, `martin@surcodigo-example.coop`, `https://tesoreria.surcodigo-example.coop/escrow-2026`.

```text
Interviewer (Buenos Aires Hub Team 1): When your cooperative delivers software projects with partner studios in Uruguay and Europe, how do you currently manage dollar contract escrow, milestone sign-off, and member distributions?

Respondent (Martín Echeverría, Treasurer, Cooperativa de Trabajo SurCódigo Ltda.): Here at our studio on Thames 1640 in Palermo, any domestic Peso expense in Buenos Aires runs over Transferencias 3.0 interoperable QR or Mercado Pago in seconds, so nobody needs a blockchain to buy coffee or pay local utilities.

Our headache is B2B cross-border milestone escrow. Since Decree DNU 70/2023 reformed Articles 765 and 766 of the Civil and Commercial Code, we legally denominate our B2B software contracts in US Dollars or stablecoins. Right now, when we co-deliver a USD 90,000 platform build with Diego Salgado at Montevideo CloudLabs S.A. (+598 99 555 041), our accountant Lucía Fernández (WhatsApp +54 9 11 5555 0183, email lucia.fernandez@surcodigo-example.coop) receives USDC on Polygon or USDT on Tron into a CNV-registered PSAV account and reconciles the three-studio revenue split manually in a spreadsheet at https://tesoreria.surcodigo-example.coop/escrow-2026. My own address is martin@surcodigo-example.coop.

Manual reconciliation causes two problems: first, none of the three partner cooperatives wants a single studio holding unilateral custody of the entire project escrow for ninety days; second, our tax filings with ARCA require an immutable invoice-to-payout audit trail across jurisdictions. If a Cardano eUTxO multi-party escrow contract can lock USDCx or USDM against deterministic milestone sign-off and attach the invoice hash in transaction metadata, we would pilot it on a USD 25,000 contract next quarter, but only if at least one CNV-registered PSAV under Resolution 1058/2025 supports direct Cardano stablecoin settlement without forcing us to bridge back to Tron or Polygon first.
```

### Expected Redacted Output (`Anonymous public`)
```text
[APPROVED ANONYMOUS PUBLIC RECORD — SYNTH-SC-BUE-PAY-01]
Region & Hub: Southern Cone | Buenos Aires Hub
Stakeholder Role: Treasurer at a Buenos Aires Software Export Cooperative (Non-Cardano)
Privacy Scope: Anonymous public | AI Training: No

1. Current Workflow & Local Incumbents:
- Domestic ARS retail payments are solved by Transferencias 3.0 QR and Mercado Pago.
- Cross-border B2B multi-cooperative contracts (USD 25,000–90,000 across Argentina and Uruguay) settle in Polygon USDC or Tron USDT through CNV-registered PSAVs with manual spreadsheet splits.
- Multi-party custody friction: independent partner studios avoid letting one studio hold 90-day escrow custody, and ARCA tax filings require auditable invoice-to-payout trails.

2. Regulatory Reality:
- Decree DNU 70/2023 (Arts. 765–766 CCyC) gives High Certainty legal validity for foreign-currency / virtual-asset B2B contracts.
- CNV General Resolution 1058/2025 governs PSAV fiat off-ramps.

3. Infrastructure Gaps & Commercial Signal:
- Off-ramp gap: dependent on at least one CNV-registered PSAV supporting native Cardano stablecoins without bridging back to Tron/Polygon.
- Concrete pilot appetite: willing to test a USD 25,000 contract conditional on direct PSAV support.
- Adoption Signal: Tier 3 (budget-owner pilot interest; blocked on PSAV off-ramp dependency).
```
