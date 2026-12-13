# Lead Synthesis — Sellers of Analytics over Public Data

## FACT — Run-Level

Five independent External runs. Model identity:
Gemini 4 Hydrogen, GPT-6, Namazu, Grok 4, Perplexity
(unconfirmed).

Three fields queried. Sellers found in all three.

## Field 1 — Government procurement

### Sellers named by 2+ runs (stable core)

| Seller | Runs | What sells | Price |
|---|---|---|---|
| TED-DATA | all 5 | BI dashboards over TED | €279-449/mo |
| HigherGov | Gemini, GPT-6 | US govcon intelligence | $500-2500/yr |
| Tussell | Gemini, GPT-6 | UK public sector intelligence | enterprise |
| Spend Network / OpenOpps | Gemini, Namazu | Global procurement SaaS+API | £120-396/mo |
| MakeGov / Tango | Namazu, Grok | Unified US API | free-$500/mo |

### Sellers named by 1 run

Gemini: GovTribe, Deltek GovWin IQ, TenderWolf,
subimpact network.
GPT-6: GovSpend/Fedmine.
Namazu: Tenderlake, Fodda, TenderAlpha, GovSpendPulse,
BRAINIAC, GovSpend.
Grok: Apify Actors (TED scrapers).
Perplexity: GovTenderIQ, EU Tenders (initask),
TenderAlerts.

### Price models observed

- Pay-per-query micro-API: $0.03-0.20 (GovSpendPulse,
  BRAINIAC)
- Pay-per-result: $0.45-3.00 per 1000 (subimpact,
  Apify, Proofhouse)
- Small SaaS: €19-99/mo (GovTenderIQ, EU Tenders)
- Mid SaaS: €279-450/mo (TED-DATA, Tenderlake,
  Spend Network)
- Enterprise: negotiated (Deltek, Tussell, TenderAlpha,
  GovSpend)

## Field 2 — US medical payments (Open Payments)

### Sellers named by 2+ runs

| Seller | Runs | What sells |
|---|---|---|
| Alanda Software | Gemini, GPT-6, Namazu | Open Payments analytics |
| qordata | Gemini, Namazu, Grok | Compliance analytics |
| Definitive Healthcare | Gemini, GPT-6 | Physician data incl. Open Payments |

### Sellers named by 1 run

Gemini: Alpha Sophia ($14,800/yr Max), AcuityMD,
MedaRep.
Namazu: Pharmagin (nGauge), VectorHealth, MDDetails,
Cresen Solutions.
Grok: SunshineSpend.
Perplexity: Civly (Snowflake dataset).

### Observation

All sellers focus on **compliance and targeting**, not
on "what does this payment pattern mean". No one sells
predictive or interpretive products over Open Payments
in the observed set.

Price: mostly enterprise / not public. Only Alpha Sophia
has published price ($14,800/yr).

## Field 3 — UK real estate

### Sellers named by 2+ runs

| Seller | Runs | What sells | Price |
|---|---|---|---|
| PropertyData | Gemini, GPT-6, Perplexity | SaaS + API over Price Paid | £15-60/mo, API £30-800/mo |
| Property Insights | Namazu, Grok | API (prices, titles) | from £25/mo |

### Sellers named by 1 run

Gemini: Searchland, LandTech, LSL Acadata, Proofhouse
Ventures (API, $20/1000).
GPT-6: Hometrack.
Namazu: SoldLens, Home Price Hub, REalyse, Logica
Properties (£399/mo), PropertyTruth.
Grok: Homedata.
Perplexity: G-Cloud 14 listing (unclear).

### Observation

API layer saturated. All sellers sell data or
interpretation (valuation, yield, comparables). The
hypothesis "data only, no interpretation" fails here.

## Cross-field findings

### 1. All three fields occupied

No empty field. Every field has 7-15+ sellers.

### 2. Government procurement most saturated

15+ sellers. Every price model from $0.03/query to
enterprise. Micro-API layer (pay-per-query) is new
and growing.

### 3. Medical is compliance-focused

Not "analytics in general" but "who paid whom" for
regulatory compliance. Narrower than the field allows.

### 4. Real estate is API-first

Most sellers sell API access, not dashboards. Price
range lowest (£15-60/mo for basic, £399/mo for high-
volume API).

### 5. OCP not monetized (independently noted)

GPT-6 and Grok both noted: no seller confirmed using
OCP as primary source. TED is monetized heavily; OCP
is not. Reason unknown.

### 6. Hypothesis "nobody sells interpretation" — refuted

PropertyData, Searchland, LandTech sell interpretation
(valuation, yield, investment screening), not just
data. Gap is not "interpretation vs data".

## LEAD INTERPRETATION

The seller map answers the question "who profits" —
many do, in all three fields. It does not answer
"where is the niche" — no empty segment is visible.

Two structural observations:
- The micro-API layer (pay-per-query) is the newest
  and lowest-priced segment. Whether it is a niche
  or a race to the bottom is not determinable from
  this run.
- Medical field is narrower than its data allows:
  compliance only, not interpretation. This is a
  gap in the field, not a gap in the market.

## Decision

Run 037 CLOSED. Seller map complete. No niche
identified.

## Next Observation

Requires Architect: what does "field occupied by
many sellers" mean for resource lens? Options not
chosen by Lead.

## Provenance

Five artifacts in chat. Synthesis here.
