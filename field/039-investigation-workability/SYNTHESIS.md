# Lead Synthesis — Investigation Workability

## FACT — Run-Level

Three independent passes: Lead (nova), GPT-6, Grok 4.5.
Same prompt, clean chats, no interaction.

Three fields assessed: patents, government
procurement (non-Ukraine), bankruptcy (corporate).

## Workability matrix

| Field | Lead | GPT-6 | Grok | Consensus |
|---|---|---|---|---|
| Patents | HIGH | MEDIUM | MEDIUM | MEDIUM (2/3) |
| Gov procurement | HIGH | MEDIUM | HIGH | HIGH (2/3) |
| Bankruptcy | MEDIUM-HIGH | MEDIUM | MEDIUM | MEDIUM (2/3) |

First time across 39 Runs that the filter
discriminates between fields. Government
procurement is the only field with consensus
Workability HIGH.

## Sub-question convergence

### Verification

| Field | Lead | GPT-6 | Grok |
|---|---|---|---|
| Patents | HIGH | HIGH | HIGH |
| Gov procurement | HIGH | HIGH | HIGH |
| Bankruptcy | HIGH | HIGH | MEDIUM |

Full convergence for patents and procurement.
Bankruptcy: Grok alone says MEDIUM — US Chapter 11
requires paid PACER; free mirrors (RECAP/CourtListener)
do not cover all documents.

### Cause-effect

All three passes, all three fields: MEDIUM.

Full convergence. Reason: hidden negotiations,
sealed materials, discovery, lobbying not in
open data. Sequence of public events does not
prove causation.

### Expertise

| Field | Lead | GPT-6 | Grok |
|---|---|---|---|
| Patents | not scored | LOW | MEDIUM |
| Gov procurement | not scored | MEDIUM | HIGH |
| Bankruptcy | not scored | MEDIUM | MEDIUM |

Patents: both externals agree specialist knowledge
required (technical + legal simultaneously).
Lead did not weigh this — accepts MEDIUM.

Gov procurement: Grok HIGH (no legal status needed
for baseline), GPT-6 MEDIUM (interpretation of
relationships requires competence). Synthesis:
HIGH for aggregation, MEDIUM for interpretation.

### Defensibility

All three passes, all three fields: MEDIUM.

Full convergence. Descriptive findings from
official documents are defensible; accusations
of hidden schemes remain hypotheses without
additional independent evidence.

## Why procurement wins

- Verification HIGH (all three).
- Expertise HIGH for aggregation (Grok, and
  compatible with GPT-6's caveat).
- Cause-effect MEDIUM (all three) — but workable
  at descriptive/signal level.
- Defensibility MEDIUM (all three) — signal-level
  findings defensible, accusations not.

Condition of workability (Grok): rely on public
notices, award data, aggregated spending records;
cross-check between TED, USAspending, UK sources.

## Combined picture after Runs 038-039

Government procurement:
- Consequence Assessment (Run 038): PASS with
  scoping, drift HIGH (2 of 3).
- Workability (Run 039): HIGH (2 of 3).
- §3.1 revision (2026-12-14): drift HIGH does not
  reject if workability is high.

Result: procurement passes both filters, with
the highest workability of the three.

Patents: PASS with scoping, Workability MEDIUM.
Bankruptcy: PASS with scoping, Workability MEDIUM,
plus PACER cost constraint.

## What this run does NOT answer

- Buyer / demand. Neither Consequence Assessment
  nor Workability is a demand filter.
- Niche. No specific resource position identified.
- Price, customer, product.

A field can pass both filters and still have no
market. This remains the largest unknown.

## LEAD INTERPRETATION

For the first time in Envoy, the filter has
produced a discriminated result rather than
"all fields equal". Government procurement is
the single field that is both workable at HIGH
level and passes Consequence Assessment with
scoping.

This is not a decision. It is the first evidence
that the filter can rank fields.

## Decision

Run 039 CLOSED. Workability assessed. Procurement
is the leading candidate by filter results.

## Next Observation

Requires Architect: proceed with government
procurement, or use this as input for a different
decision (e.g., demand assessment before field
commitment).

## Provenance

Three passes in chat. Synthesis here.
