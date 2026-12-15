# Field Run 038 — Consequence Assessment

FIELD: FIELD SELECTION (pre-filter)
STAGE: CONSEQUENCE ASSESSMENT
STATUS: CLOSED
RESULT: all four fields pass with scoping; none eliminated

## Objective

Apply FIELD-SELECTION v0.2 §3.1 (Consequence Assessment)
to the four remaining candidates after Run 037:
- government procurement (non-Ukraine)
- patent disputes
- bankruptcy / insolvency
- customs trade data
- plus Outlier / MHII as comparative object

## Method

Three independent passes:
- Lead pass (nova)
- Grok 4.5 (clean chat)
- GPT-6 (clean chat)

Same prompt: four questions per field (harm to
third parties, legal exposure, disproportionality,
investigation drift). Verdicts: PASS / PASS WITH
SCOPING / FAIL.

## Result

See SYNTHESIS.md.

Summary:
- All four fields pass the pre-filter — none
  eliminated outright.
- All four require scoping (aggregates, not
  named actors; corporate-only where applicable).
- All four have Drift HIGH or MEDIUM-HIGH.
- Outlier: FAIL as resource candidate (passes only
  as architectural comparative object).
- Customs: transaction-level FAIL; aggregates
  pass, but aggregates lose the original
  attractiveness of the field.

## Revision notice (2026-12-14, after this run)

§3.1 question 4 was revised: "Investigation drift"
→ "Investigation workability".

Reason: the original wording treated drift into
investigation as a risk in itself. This was
imprecise. ProZorro was closed not because
investigation is bad, but because in the Ukrainian
environment investigation cannot establish
verifiable results — "the ends don't meet"
(Architect, 2026-12-14).

After the revision, investigation as a legitimate
niche (e.g., fraud analytics in EU procurement)
is not rejected by the filter. What is rejected is
investigation that cannot produce verifiable
results in a given environment.

This means the Drift scores in this run should be
re-read: HIGH drift is not per se a rejection. It
becomes a problem only if workability in that
environment is low.

## What this run does NOT answer

- Buyer / demand. Consequence Assessment is a
  harm filter, not a demand filter. A field can
  pass it and still have no market.
- Which field to choose.
- Price, buyer, niche.

## Preservation note

Three raw passes are in chat, not in repo
(Architect decision: save synthesis only, same
as Run 037).

## Next Observation

Requires Architect: which field (if any) to take
forward, given that all four passed with scoping
and none is clean.

## Provenance

Three passes in chat. Synthesis in SYNTHESIS.md.
