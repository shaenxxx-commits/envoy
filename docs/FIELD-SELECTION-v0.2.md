# ENVOY — FIELD SELECTION v0.2

Версия: v0.2. Дата: 2026-12-14.
Заменяет: FIELD-SELECTION-v0.1.md.
Status: PROVISIONAL.

## 0. Что изменилось относительно v0.1

- Добавлен §3.1 Consequence Assessment — pre-filter,
  который применяется до core filter.
  Основание: диспут 2026-12-14 (два LLM), где выявлен
  разрыв: доступность данных и монетизируемость
  оценивались отдельно от последствий их использования.
- Изменена нумерация: core filter теперь §3.2.
- **Rev 2026-12-14:** §3.1 вопрос 4 переформулирован
  с "Investigation drift" на "Investigation workability".
  Причина: исходная формулировка смешивала "дрейф в
  расследование" (нейтрально) с "дрейф в расследование,
  которое не даёт проверяемого результата" (проблема).
  См. §3.1.1 Revision notice.
- Остальное сохранено.

Не изменилось:
- Candidate fields (§2).
- Ability to test (§4).
- Research/Resource contours (§5).
- Assessment format (§6).
- Initial assessment dimensions (§7).
- Methodological rule (§8).
- First experiment (§9).

## 1. Purpose

This document defines the reconnaissance filter for
selecting a field in which Envoy can be deployed.

The filter is provisional. It must be tested on real
candidate fields before being treated as validated.

## 2. Candidate fields

Initial candidates from Run 001:

1. UDRP
2. Specific types of domain disputes
3. New TLD domain disputes
4. Kleros / crypto arbitration

Additional candidates added in later runs
(sources documented in Run 036 [raw in chat], field/037):
- government procurement (non-Ukraine)
- patent disputes
- bankruptcy / insolvency
- customs trade data
- platform-mediated intellectual work (Outlier/MHII)

The list is not fixed. New candidates may be added
when justified.

## 3. Core filter

### 3.1 Consequence Assessment (pre-filter)

**Added in v0.2.**

Before any other gate, answer: what are the
consequences of obtaining and using this data?

Questions:

1. **Harm to third parties.** Could publication or
   commercial use of the result harm identifiable
   individuals or organizations? (deanonymization,
   reputational damage, legal exposure, financial loss)

2. **Legal exposure for the operator.** Does working
   with this data require legal status, licenses, or
   expertise that the operator does not have? Could
   the result be construed as legal advice, accusation,
   or investigation?

3. **Disproportionality.** Are the potential negative
   consequences disproportionate to the expected
   benefit of the research?

4. **Investigation workability.** If the research
   drifts (or is intended to drift) from economic
   analysis into investigation of specific actors,
   corruption schemes, or personal conduct — is such
   investigation **workable** in this environment?

   Sub-questions:
   - Can findings be verified against independent
     sources?
   - Can cause-effect chains be established, or does
     the environment produce unresolvable mess?
   - Does the operator have the expertise or capacity
     for investigative work?
   - Would the investigation produce a defensible
     result, or only plausible suspicion?

   Investigation as such is **not** a Consequence
   problem. A field where investigation is a
   legitimate niche (e.g., fraud analytics in EU
   procurement) is not rejected by this filter.

   The filter rejects fields where investigation
   **cannot produce verifiable results**, or where
   the consequences of investigative conclusions
   exceed the operator's capacity to defend them.

If any of these is present and cannot be mitigated
by scoping, the field is excluded **before** Research
Fit and Resource Fit are assessed.

Consequence Assessment is not a moral filter.
It is a practical filter: consequences that exceed
the operator's capacity to handle them make the
field unworkable, regardless of how interesting it is.

### 3.1.1 Revision notice (2026-12-14)

Question 4 in the original v0.2 text was titled
"Investigation drift" and framed drift into
investigation as a risk in itself.

This was imprecise. It conflated two different
things:

- drift into investigation (neutral — investigation
  can be a legitimate research and resource direction);
- drift into investigation that **cannot produce
  verifiable results** in a given environment
  (operational problem).

The correction was made after the ProZorro case:
Ukrainian procurement was closed not because
investigation is bad, but because corruption in
that environment is total and investigation
cannot establish traceable ends — "the ends
don't meet" (Architect, 2026-12-14).

The corrected question applies to all fields
and is stricter: it asks whether investigation is
*workable*, not whether it is *present*.

### 3.2 Core filter

PUBLIC TRACE
CORPUS BOUNDARY
SOURCE ACCESS
EXISTING SYNTHESIS
UNRESOLVED STRUCTURAL QUESTION
ABILITY TO TEST
PRACTICAL VALUE

The filter is not assumed to be strictly linear.

A failure at an early gate may terminate
consideration of a candidate.

A large corpus may be technically accessible but
practically unsuitable because of time or processing
cost.

## 4. Ability to test

ABILITY TO TEST has two separate dimensions.

### Technical accessibility

Can Envoy actually obtain and process the required
material?

Questions:

- Is there a public corpus?
- Can the operator access it through available
  channels?
- Can the corpus be bounded to a workable subset?

### Methodological accessibility

Can the proposed research question be tested without
requiring expertise that the operator does not
possess?

Questions:

- Does verification require specialist expertise?
- Can the relevant claims be checked against
  accessible sources?
- Does lack of expertise create a hidden
  methodological confound?

Technical accessibility does not imply
methodological accessibility.

## 5. Research and resource contours

PRACTICAL VALUE belongs to the resource contour.
It must not be silently mixed with research
suitability.

Therefore candidate assessment should distinguish:

RESEARCH FIT
Can this field support a meaningful and testable
investigation?

RESOURCE FIT
Can this field plausibly contain a practical niche
with resource potential?

A candidate may have high Research Fit and low
Resource Fit, or vice versa. These outcomes must
remain visible.

## 6. Assessment format

For each candidate:

- GATE: PASS / FAIL / UNKNOWN
- SCORE: 0-2 where scoring is appropriate
- UNKNOWN: insufficient information

Unknown is not automatically treated as failure and
is not converted into a positive score.

## 7. Initial assessment dimensions

### PUBLIC TRACE
Is there sufficient public material to establish a
reliable field trace?

### CORPUS BOUNDARY
Can the field be restricted to a manageable corpus?

### SOURCE ACCESS
Can the required primary material actually be
obtained?

### EXISTING SYNTHESIS
How much of the relevant structure is already
covered by authoritative summaries, reviews, or
established frameworks?

### UNRESOLVED STRUCTURAL QUESTION
Is there a concrete question that remains open
after accounting for known summaries and
explanations?

### ABILITY TO TEST
Can the question be tested technically and
methodologically?

### PRACTICAL VALUE
Is there a plausible resource-side opportunity
worth investigating?

## 8. Important methodological rule

The filter itself is an experimental object.

Do not keep adding criteria before applying it.

First apply the current filter to several candidates.

Then record:

- where candidates differ;
- where the filter produces ambiguity;
- where information is missing;
- where the scoring fails to discriminate;
- where the filter itself creates a confound.

Only then revise the method.

Consequence Assessment is an exception: it was
added before the filter was fully tested, because
the domain field closure (Run 035) and the
ProZorro withdrawal (2026-12-14) revealed a gap
that could not wait for a clean test cycle.

## 9. First field-selection experiment

Compare candidate fields using the same assessment
structure.

The purpose is not to select a winner immediately.

The purpose is to test whether the filter can
distinguish fields in a useful and reproducible way.

## 10. Current status

STATUS: PROVISIONAL

The filter has been applied to Kleros (closed)
and domain market (closed). Consequence Assessment
was added after both closures.

No candidate is currently designated as the Envoy
field.

VERSION: v0.2
SUPERSEDES: v0.1
