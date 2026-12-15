# Field Run 039 — Investigation Workability Assessment

FIELD: FIELD SELECTION (pre-filter, revised §3.1 Q4)
STAGE: INVESTIGATION WORKABILITY
STATUS: CLOSED
RESULT: government procurement — only field with Workability HIGH

## Objective

Close the gap left by Run 038: after the §3.1
revision (Investigation drift -> Investigation
workability, 2026-12-14), nobody had assessed
whether investigation is *workable* in the
remaining three fields.

Three fields (customs dropped in Run 038, Outlier
is comparative only):
- patent disputes (PTAB, district court)
- government procurement (EU/TED, US/USAspending, UK)
- bankruptcy / insolvency (Chapter 11 corporate, UK corporate)

## Method

Three independent passes: Lead (nova), GPT-6,
Grok 4.5. Clean chats, same prompt, no interaction.

Prompt: four sub-questions per field
(verification, cause-effect, expertise,
defensibility) plus Workability verdict and
condition of workability.

## Result

See SYNTHESIS.md.

Summary:
- Government procurement: Workability HIGH
  (Lead HIGH, Grok HIGH, GPT-6 MEDIUM — 2 of 3).
- Patents: Workability MEDIUM (GPT-6 MEDIUM,
  Grok MEDIUM, Lead HIGH — 2 of 3).
- Bankruptcy: Workability MEDIUM (GPT-6 MEDIUM,
  Grok MEDIUM, Lead MEDIUM-HIGH).

Key finding: for the first time across 39 Runs,
the filter *discriminates* between fields.
Government procurement is the only field with
consensus Workability HIGH.

## Why procurement wins

- Verification HIGH in all three passes.
- Expertise: HIGH for aggregation and baseline
  analysis (Grok), MEDIUM for interpretation of
  relationships (GPT-6). Both agree no legal status
  needed for baseline.
- Defensibility: MEDIUM in all three — descriptive
  findings defensible, accusatory findings require
  more evidence.
- Cause-effect MEDIUM in all three: hidden links
  and lobbying not in open data.

## Gap closed

After §3.1 revision, investigation drift (HIGH in
Run 038) is not a rejection by itself. Workability
is the operative question. Run 039 assessed
workability.

Combined:
- Consequence Assessment (Run 038): PASS with
  scoping, drift HIGH (2 of 3).
- Workability (Run 039): HIGH (2 of 3).
- §3.1 revision: drift HIGH does not reject if
  workability is high.

Result: government procurement passes both filters,
with the highest workability among the three.

## What this run does NOT answer

- Buyer / demand. Neither Consequence Assessment
  nor Workability is a demand filter.
- Niche. No specific resource position identified.
- Price, customer, product.

## Preservation note

Three raw passes in chat, not in repo (Architect
decision: synthesis only, same as Runs 037, 038).

## Next Observation

Requires Architect: proceed with government
procurement as the field, or use this as input
for a different decision.

## Provenance

Three passes in chat. Synthesis in SYNTHESIS.md.
