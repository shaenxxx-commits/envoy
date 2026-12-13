# Field Run 037 — Sellers of Analytics over Public Data

FIELD: PUBLIC ECONOMIC DATA
STAGE: SELLER MAPPING
STATUS: CLOSED
RESULT: all three fields occupied; no empty niche visible

## Objective

Answer the question from Run 036: who extracts value from
public economic data? Not users (free), not sources
(registries) — sellers of derived products.

Three fields: government procurement, US medical
payments, UK real estate.

## Method

Five clean-chat External runs, same prompt, independently:
- Gemini 4 Hydrogen (Google)
- GPT-6 (OpenAI)
- Namazu (Sakana AI)
- Grok 4 (xAI)
- Perplexity (model not confirmed)

Prompt included mandatory self-identification.
All five responded. Model identity confirmed for four;
Perplexity said "not confirmed".

## Preservation note

Per FIELD-LOG v0.2 §2, raw External outputs should be
preserved. In this run they are not: five artifacts,
high overlap, Architect decision to save synthesis only.

Raw outputs remain in chat. This is recorded as a
deviation, not an oversight. If future verification of
exact wording is needed, it is not in the repository.

## Result

See SYNTHESIS.md for full table and analysis.

Summary:
- Government procurement: 15+ sellers, every price model
  from $0.03/query to enterprise.
- US medical payments: 8+ sellers, focused on compliance.
- UK real estate: 10+ sellers, API layer saturated.

Key finding: all three fields are occupied. No empty
field. The hypothesis "everyone sells data, nobody
sells interpretation" is NOT confirmed — several
sellers (PropertyData, Searchland, LandTech) sell
interpretation, not raw data.

## Unknown

- Where the gap is. Not visible from this run.
- OCP as a source is not monetized as a standalone
  product (GPT-6 and Grok both noted this independently).
  Why: unknown.
- Micro-API layer (pay-per-query, $0.03-0.20) is new
  and growing (GovSpendPulse, BRAINIAC, Apify). Whether
  it is a niche or a race to the bottom: unknown.

## Decision

Run 037 CLOSED. Seller map complete at reconnaissance
level.

## Next Observation

Requires Architect interpretation: what does "field
occupied by many sellers" mean for resource lens?
Options not chosen by Lead.

## Provenance

Five artifacts in chat (not repo). Synthesis in
SYNTHESIS.md.
