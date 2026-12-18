# Field Run 041 — Synthesis

STATUS: COMPLETE. Corrections require Architect decisions; none applied.
METHOD: handoff-protocol §12 — agreements, non-overlapping observations,
genuine conflicts, per-model assumptions, proposed changes kept separate.
EVIDENCE BASE: EXTRACTS.md (verbatim). Full raw not committed, see RUN.md.

## 1. Principal positive result

[FACT] All three models independently named the resource-side goal from
DDA-v0.2 §4 as governing, and each explicitly noted that README states
purposes without establishing priority. Extracts: GPT-6 A4, Namazu A4,
Grok A4.

[LEAD INTERPRETATION] The defect that motivated DDA-v0.2 is closed. Before
the revision, the Admin of this session read the same corpus and concluded
that method development was primary (ADM-MS14) — corrected only by the
Architect in dialogue. After the revision, three independent readers
reached the intended understanding unaided. This is the measurable outcome
of the change.

## 2. Convergent findings (3/3)

| # | Finding | Classification |
|---|---|---|
| C1 | Step 2 not executable without terminal; Operator fallback not described as a procedure | FACT (design gap) |
| C2 | Protocol version absent from the document the package points to | FACT (broken dependency) |
| C3 | FIELD-SELECTION mandatory in protocol §7, optional in package and in the same §7 | FACT (contradiction) |
| C4 | Intentional one-commit staleness has no branch in the comparison procedure | FACT (procedure gap) |
| C5 | Mandatory reading items not obtainable by a reader without terminal | FACT (dependency gap) |
| C6 | Objective understood correctly per DDA-v0.2 §4 | FACT (positive) |

[LEAD POSITION] C1, C4 and C5 were each resolved manually by this Admin
during onboarding (ADM-MS3, ADM-MS4) by asking the Operator and by
inference. The audit confirms that the documents did not carry those
resolutions — the Lead supplied them. That is precisely the class of gap
the Architect asked to close.

## 3. Genuine conflicts between Externals

### K8 — Does §9.1 block continuation?
Namazu: five Runs lack REQUEST.md, therefore incomplete, therefore
FIELD-LOG §2 forbids the next Run.
Grok 4.5: the clause reads "resolved or explicitly marked UNKNOWN";
Run 040 carries the marker, so continuation is permitted.

RESOLUTION [FACT]: terminal check at fd0fb22 confirms the verbatim text
includes the UNKNOWN alternative. Grok 4.5 read it correctly; Namazu's
reading omits the second branch.

RESIDUAL ISSUE [LEAD POSITION]: the same sentence declares a Run
"incomplete" while permitting continuation. Both readings are defensible
from the wording. This ambiguity is authored by Admin and should be
clarified, not left to each reader.

### K9 — Which format regime applies?
Only Grok 4.5 raised the Russian/ADM-MS versus MS1/[EXTERNAL] conflict.

RESOLUTION [FACT]: this is a defect of the Run 041 prompt, not of the
repository. The Admin supplied an Admin onboarding package to an External
and simultaneously required the External header. Grok resolved it by
assumption and said so. No repository correction follows.

## 4. Non-overlapping contributions

GPT-6 only:
- DDA-v0.2 §4 sets a resource goal with no sufficiency threshold (B2.1)
- DDA-v0.2 §9 requires willingness-to-pay evidence with no evidentiary
  standard (B2.2)
- Consequence Assessment lacks a mitigation-sufficiency criterion (B2.3)
- FIELD-SELECTION §6 SCORE 0-2 values undefined (B2.4)
- Run 040 not justified against the resource goal per §12 (B2.5)
- Top onboarding risk: mistaking Run 040 for field selection (B5.1)

Namazu only:
- MS453 invites continuing numbering from MS454 (B5.1)
- Runs 021 and 036 closed without commits while later Runs began (B1.4)
- Three distinct MS counting regimes share one label (B4.3)

Grok 4.5 only:
- "Mandatory reading order" contains an item permitting selective reading
- Two concurrent IN PROGRESS Runs versus the sequential rule
- PROVISIONAL does not distinguish draft-pending-first-use from
  confirmed-structure-with-one-provisional-section

## 5. Refuted External claims

[FACT] Checked by Operator terminal at fd0fb22 (ADM-MS53):
1. Namazu's truncated "meta/ARCHIVER-ROLE.m" — all 12 occurrences carry
   ".md". Not a repository defect. Preserved in EXTRACTS.md as returned.
2. Namazu's unconditional blocking reading of §9.1 — see K8.

[LEAD POSITION] Both refutations are recorded rather than removed. An
External error is evidence about the audit, not noise to be cleaned.

## 6. Admin assumptions declared

1. BLOCKED verdicts are partly produced by the audit design: no terminal
   was supplied, deliberately. They demonstrate an undescribed Operator
   dependency, not general unusability.
2. Absent files reflect the Admin's chosen 13-file list, not repository
   absence. The real defect is that mandatory reading includes items a
   reader may be unable to obtain.
3. Admin authored DDA-v0.2 and EXTERNALS-v0.4. GPT-6's criticism of §9
   (B2.1, B2.2) is accepted without defence.
4. Extract-based preservation weakens verification relative to full raw.
   Accepted by Architect decision; stated in RUN.md.

## 7. Interpretation of BLOCKED

[LEAD POSITION] The three verdicts should not be read as "the
documentation fails". They are better read as: the onboarding procedure
assumes an Operator channel and does not specify it, and the reading list
assumes access it does not guarantee. Both are fixable by describing what
already happens in practice, not by redesigning the method.

GPT-6's recommendation aligns: fix the handoff mechanism first, do not
change DDA or the research method.

## 8. Open items requiring Architect decisions

Not decided by Admin. Listed with the Admin's recommendation only.

1. Step 2 fallback: describe the Operator request/reply procedure for a
   Lead without terminal access. Recommended: yes, small addition.
2. Protocol version reference: point Step 1 to handoff-protocol.md itself,
   or add the version to handoff-current. Recommended: point to the source.
3. FIELD-SELECTION classification: make it consistently mandatory or
   consistently task-dependent. Recommended: mandatory, since field
   selection is the active phase.
4. Intentional staleness: either add a comparison branch for "document
   updated before its own commit", or change the update order so
   handoff-current records the post-commit SHA. Recommended: change the
   order; it removes the ambiguity instead of documenting it.
5. §9.1 wording: separate "incomplete" from "blocked". Recommended: yes,
   one sentence.
6. MS453: mark it explicitly as pre-split and not a starting point.
   Recommended: yes, one line.
7. Concurrent IN PROGRESS Runs: state whether permitted and what
   "previous Run" means. Requires Architect decision on Run 029's status.
8. DDA-v0.2 §4/§9 thresholds: define now, or declare openly that they are
   undefined at the search stage. Requires Architect decision; Admin
   recommends declaring the openness explicitly rather than inventing
   numbers.
9. Run 040 justification against the resource goal (§12), and the fate of
   T1 = 2027-01-30. Unresolved from earlier steps; not a documentation fix.
10. RN-002 for the broken "DDA §9" citation in Runs 028/035. Pending.

## 9. What this Run does not establish

- No claim about any external field.
- No resource or demand evidence.
- No validation of the DDA method itself.
- No assessment of Run 040's substantive conclusions (its SYNTHESIS and
  raw were not supplied to the Externals).
