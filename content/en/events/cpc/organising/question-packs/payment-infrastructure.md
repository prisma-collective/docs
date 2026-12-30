---
sidebarTitle: Payment Infrastructure
title: "Question Pack 5 — Payment Infrastructure, Mobile-Money Operators & Banks"
---

# Question Pack 5 — Payment Infrastructure, Mobile-Money Operators & Banks

**Target Slots:** **3–5 total** across the cohort (**1–2 per hub**)
**Independence Status:** Non-Cardano (independent PSPs, MMOs, MTOs, banks, and regulated liquidity providers)
**Primary Decision Gates:** Infrastructure · Regulation · Use Cases
**Secondary Gates:** Counterparties · Delivery Model · Adoption · Cross-RFP Handoffs

---

## 1. Milestone 1 Hypotheses Tested by This Pack (`H1–H7`)

*Use this table to keep your probes focused—never read hypothesis statements aloud to the interviewee.*

| Regional Hub | Hypotheses | What This Interview Tests | What Supports vs. Disproves It |
| :--- | :--- | :--- | :--- |
| **Lagos Hub** | **H1** Remittances & Cross-Border Settlement | Whether Nigeria–Ghana and diaspora corridors have a real 12–24 month opening over NIBSS NIP, GhIPSS, PAPSS, and Tron USDT—and what liquidity/spread threshold is required. | **Supports:** Quantified wholesale FX/wire drag plus licensed local LP willingness to quote Cardano stablecoins competitively. **Disproves:** Domestic rails solve retail and zero OTC liquidity exists for Cardano stablecoins. |
| **Nairobi Hub** | **H4** Remittances & P2P Settlement | Whether East African mobile-money density (M-Pesa / Airtel Money) makes a Cardano remittance or B2B settlement leg credible near-term. | **Supports:** Concrete cross-border settlement friction where Cardano rail beats bank switches and Tron/Polygon. **Disproves:** Mobile-money hubs and existing corridors already meet user needs or block crypto off-ramps. |
| **Buenos Aires Hub** | **H6** Stablecoin Payments · **H7** Cross-Border Settlement | Whether Argentina/Uruguay/Paraguay B2B payments and cross-border flows support Cardano stablecoins through CNV-registered PSAVs—vs. Transferencias 3.0, Mercado Pago, and Tron/Polygon. | **Supports:** PSAV/payment desk demand and concrete spread/escrow edge for Cardano stablecoins. **Disproves:** Domestic QR covers retail completely and zero PSAVs intend to list native Cardano stablecoins. |

---

## 2. Who You Should Interview (Concrete Regional Examples)

| Region | Concrete Stakeholder Archetypes & Examples |
| :--- | :--- |
| **Lagos Hub (West Africa)** | Treasury, FX, or settlement leads at licensed Nigerian/Ghanaian payment aggregators and cross-border MTOs, commercial bank digital-banking/PAPSS ops managers, SEC ARIP-registered VASP OTC liquidity desks operating Lagos–Accra or diaspora corridors. |
| **Nairobi Hub (East Africa)** | Mobile-money (M-Pesa / Airtel Money) ecosystem aggregators, commercial bank cross-border treasury desks, East African remittance switches and fintech payment gateways, SACCO digital-banking switch operators across Kenya, Rwanda, and Uganda. |
| **Buenos Aires Hub (Southern Cone)** | CNV-registered PSAV / crypto-fiat ramp treasury & compliance leads, fintech wallet/QR payment operators (Transferencias 3.0 / Mercado Pago ecosystem), cross-border B2B contractor payroll providers, commercial bank FX desk managers in Argentina, Uruguay, or Paraguay. |

### Pre-Call Screener (Confirm Before Booking)
- **Yes:** Directly manages settlement flows, FX/stablecoin liquidity, fiat on/off-ramps, payment compliance, or banking integrations.
- **Skip:** Retail crypto traders with no institutional settlement volume, or junior marketing/sales reps who don't know real spread costs or licensing limits.

---

## 3. Interview Questions (45–60 Minutes)

*Remember: Read the [Pre-Recording Consent Script](/en/events/cpc/organising/enrolment/form-guidance/local-stakeholders) first. Commercial spreads and OTC flows are often sensitive—remind them `Research (Anonymous — CPC only)` keeps details completely off the public web.*

### Block A — Domestic vs. Cross-Border Reality & Real Costs (15–20 min)
1. **Walk me through how your desk settles domestic payments today versus cross-border transfers—what already works fast and cheaply, and where are the real cost, speed, or liquidity bottlenecks?**
   - *Follow-up probes:* *"Which domestic rails (NIBSS NIP, GhIPSS, M-Pesa, Transferencias 3.0) already solve local retail completely so nobody needs a blockchain there?"*
2. **For cross-border trade, SME invoices, or remittances, which rails do you actually route volume through today (correspondent banks, PAPSS, mobile-money hubs, USDT on Tron, USDC on Polygon/Solana)?**
   - *Follow-up probes:* *"Roughly what round-trip spread (in % or basis points) and settlement delay (minutes, hours, or days) do customers or your treasury pay today?"*
3. **If someone wanted to settle meaningful volume using a stablecoin on Cardano (like USDCx or USDM) in your corridor today, is there usable local liquidity and reliable fiat off-ramping at competitive cost?**
   - *Follow-up probes:* *"Do any local OTC liquidity providers or regulated exchanges quote native Cardano stablecoin pairs right now, or would you have to bridge back to Tron/Polygon first?"*

### Block B — Licences, Banking Access & Compliance Red Lines (15 min)
4. **What central-bank, securities, or VASP licences and reporting rules govern stablecoin settlement and local fiat off-ramps here?**
5. **What single regulatory, banking, or KYC/AML issue would force your organisation to refuse a digital-asset partnership immediately—even if the commercial fees looked attractive?**
   - *Follow-up probes:* *"Does existing local KYC/identity infrastructure cover your target SMEs and users cleanly, or is onboarding a major friction point?"*
6. **What wallet or user-experience barriers stop everyday non-crypto merchants or consumers from completing an on-chain payment (gas fees, seed phrases, basic feature phones, intermittent connectivity)?**

### Block C — Decision Rights, Integration Model & Honest Thresholds (10–15 min)
7. **Inside your organisation, who actually signs off on testing a new payment rail—and which external parties (central bank, settlement bank, card scheme, or regulator) must agree before going live?**
8. **If you ever piloted an on-chain settlement rail, would you build the integration in-house, use a local software partner, or require a licensed global infrastructure vendor?**
9. **Be blunt: what exact numbers (spread %, settlement speed, minimum daily liquidity depth, licence status) would a new stablecoin rail have to hit before your desk would even consider switching from Tron/Polygon or bank wires?**

### Block D — Separating Real Volume From PR & Referrals (5–10 min)
10. **What usage metrics would prove to your board that a payment pilot had genuine traction, roughly how many months realistically from first meeting to a signed pilot, and what clear failure sign would make you pull the plug?**
   - *Follow-up:* *"Which announced 'crypto payment' launches in this market turned out to be mostly PR?"*
11. **Which blockers you described are really Cardano-level stablecoin liquidity or product issues rather than local market-entry barriers?**
12. **Closing & referrals:** *"Is there anything crucial about settlement or liquidity here I missed? Which compliance lead, OTC desk, or regional payment operator should we talk to next, and may I mention your name?"*

---

## 4. Distinguishing Strong vs. Weak Evidence

| Weak / Cosmetic Answer (Dig Deeper!) | Strong Evidence (Capture Clearly) |
| :--- | :--- |
| *"Stablecoins are huge here so Cardano could work."* | *"We move ~80% of USD 30k–150k Lagos–Accra trade invoices on Tron TRC-20 USDT at 160–210 bps; zero OTC makers quote Cardano stablecoins today. We won't switch unless a licensed local LP quotes under 1.5% with same-hour Naira/Cedi payout."* |
| *"Banks are open to crypto now."* | *"Our regulator registered VASPs, but Tier-1 correspondent banks still block direct fiat settlement for unregistered stablecoin issuers."* |

---

## 5. Post-Interview Summary Fields

Record these details on the same day using the [Post-Interview Summary](/en/events/cpc/organising/post-interview-summary):

| Capture Field | What to Record |
| :--- | :--- |
| **Participant Code & Date** | e.g., `NG-02` \| `YYYY-MM-DD` \| City \| Language \| Privacy choice |
| **Hypothesis & Per-Interview Signal** | Exact M1 hypothesis (`H1`, `H4`, `H6`, `H7`) + `Supports` / `Revises` / `Contradicts` / `Inconclusive` |
| **Respondent Role & Independence** | Anonymised bank/PSP/MTO/PSAV label + `Non-Cardano` |
| **Incumbent Rails, Spreads & Delays** | Domestic vs. cross-border baseline (NIBSS/M-Pesa/Transferencias 3.0/Tron USDT) + real bps & hours |
| **Cardano Liquidity & Off-Ramp Status** | `Met` / `Partially Met` / `Unmet` + exact switching threshold (spread, liquidity, settlement speed) |
| **Regulatory Certainty & Red Lines** | `High` / `Medium` / `Low` + exact licensing/banking deal-breakers |
| **Time-to-Pilot & Stop Conditions** | Realistic months to signed funded pilot + clear failure sign that halts a pilot |
| **Product / Ecosystem Blockers** | Cardano-wide gaps raised (`Stablecoin Liquidity`, `Local Fiat Off-Ramp`, `Wallet / UX & Dev Tooling`, `Enterprise & Compliance`, etc.) |
| **Adoption Signal (if any)** | Concrete live volume proof + Proposed CASS Tier (`Tier 1–4`) |
| **Referrals & Confidence** | Referrals captured (with permission flag) + Confidence (`Low` / `Medium` / `High`) |
