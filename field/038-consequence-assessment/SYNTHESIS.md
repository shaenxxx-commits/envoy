# Lead Synthesis — Consequence Assessment

## FACT — Run-Level

Three independent passes (Lead, Grok 4.5, GPT-6).
Same prompt, clean chats, no interaction.

Four fields assessed + Outlier as comparative.

## Convergence

All three passes agree on final verdicts for four
of five objects:

| Field | Consensus verdict |
|---|---|
| Patents | PASS WITH SCOPING |
| Bankruptcy | PASS WITH SCOPING (corporate only) |
| Customs | FAIL transaction / PASS aggregates |
| Outlier | FAIL as resource candidate |

Government procurement: 2 of 3 (Lead, GPT-6) say
PASS WITH SCOPING, drift HIGH. Grok says PASS
without scoping, drift LOW — the single dissenting
assessment.

## Key observations across passes

### 1. No field is clean

All four require scoping. None is acceptable in
its broad form. Drift is HIGH or MEDIUM-HIGH in
every field.

### 2. Patents — lowest risk overall

No HIGH scores in any pass. Drift MEDIUM-HIGH
(Lead was lowest, GPT-6 highest, Grok between).
Texts of decisions contain details of party
behaviour — drift from landscape to actor analysis
is real.

Scoping: aggregate statistics (technology centers,
outcomes, time-to-decision), no case-level narrative,
no named actors in output.

### 3. Government procurement — 2 vs 1

Lead and GPT-6: drift HIGH (analysis of violations
leads to investigation of actors).
Grok: drift LOW (aggregates without PII; case-by-case
requires conscious transition beyond bulk sources).

Lead corrected position (MS421): the ProZorro closure
was not about investigation being bad. It was about
investigation being *unworkable* in that environment.
After the §3.1 revision (2026-12-14), drift HIGH is
not per se a rejection.

This means the 2-vs-1 split is not about the field
being "unsafe". It is about how likely the research
is to drift into investigative mode — and whether
that mode is workable in EU/US/UK environments.
[НЕИЗВЕСТНО] whether it is workable: not assessed in
this run.

### 4. Bankruptcy — strictest is GPT-6

Lead: MEDIUM (drift HIGH).
Grok: MEDIUM/HIGH.
GPT-6: HIGH on all four dimensions.

GPT-6's argument: Federal Rule 9037 places redaction
responsibility on the filing party, not the court —
public documents are not guaranteed clean of PII.

Consensus: corporate-only scoping. Individual
insolvency excluded entirely.

### 5. Customs — transaction-level FAIL

All three agree: named shipper/consignee records
are HIGH harm, HIGH drift.

Grok added specific legal facts:
- India Section 135AA Customs Act — criminal
  liability for unauthorized publication of
  quantity/value/classification data.
- US Census: aggregates public, microdata
  restricted-use.

Lead position (MS404): customs data "реальные цены
сделок" — was wrong. Manifests give shipper,
consignee, weight, port — but not price. Panjiva
estimates are derived, not actual.

After scoping to aggregates, customs loses the
property that made it interesting. Field effectively
drops out as a resource candidate.

### 6. Outlier — FAIL as resource

All three passes: FAIL as resource candidate.
Grok and GPT-6: comparative object only.
Lead: same.

GPT-6 added: ToS of Outlier prohibit disclosure of
confidential materials, projects, clients, work
materials. Worker-facing analysis risks drifting
into investigation of employment relationships.

## What this run does NOT answer

- Buyer / demand. Consequence Assessment is a harm
  filter, not a demand filter. A field can pass and
  have no market.
- Which field to choose.
- Price, buyer, niche.

## LEAD INTERPRETATION

The pre-filter did its job: it narrowed the field
list by identifying what each field requires to be
workable. It did not eliminate any field outright,
because all four can be scoped.

The most "clean" field by aggregate score is
patents: no HIGH, drift MEDIUM-HIGH.
The most contested is government procurement:
2 vs 1, but the split is about workability of
investigation, not about whether investigation
is allowed.

After the §3.1 revision (2026-12-14), investigation
workability is the operative question. On that
question, this run has no data — nobody assessed
whether investigation is workable in EU/US/UK
environments. That is a gap.

## Decision

Run 038 CLOSED. Pre-filter applied. All four
fields pass with scoping. None eliminated.

## Next Observation

Requires Architect: which field to take forward,
or whether to run a supplementary assessment on
investigation workability for the remaining
candidates.

## Provenance

Three passes in chat (Lead, Grok, GPT-6).
Synthesis here.
