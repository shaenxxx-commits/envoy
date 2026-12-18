# EXTRACTS — Run 041

Verbatim fragments from three External responses. Full raw not committed
(see RUN.md, RAW LOCATION). Selection basis: fragments on which
SYNTHESIS.md conclusions rest. Nothing edited, including defects.

---

## GPT-6 (MS1, OpenAI)

### Header
MS1
[EXTERNAL]
Model: GPT-6
Provider: OpenAI

### A1 — protocol version dependency
"One qualification: the package instructs the new operator to obtain the
protocol version from `handoff-current.md`, but that document does not
actually provide a version number. I obtained v0.1 directly from the
protocol header instead."

### A1 — Step 2 status
"| 2. State verification | Partially completed. Documentary state retrieved; terminal verification impossible. |"

"Consequently:
- **HEAD comparison:** UNKNOWN. Actual HEAD was not retrieved.
- **Remote comparison:** UNKNOWN. Neither current local HEAD nor remote HEAD was retrieved.
- **Date comparison:** The document is dated 2026-12-17. The current date is 2026-12-18, but the prescribed terminal command was not executed. I do not substitute platform time for terminal output.
- **Working tree:** UNKNOWN. No `git status --short` output."

### A3.1 — FIELD-SELECTION classification
"These instructions do not establish a consistent mandatory/optional status."

### A3.4 — terminal responsibility
"The documents do not clearly distinguish:
- who constructs terminal commands;
- who executes them;
- who has direct machine access;
- who verifies their output;
- who performs Git operations beyond commit and push."

### A4 — objective followed
"I would follow DDA-v0.2 for operational prioritisation:
- Resource discovery is the ultimate project objective.
- Research is an independent and necessary activity, not a substitute for resource discovery.
- Research Fit and Resource Fit remain separately assessed.
- Resource proximity determines what to investigate next.
- No individual observation is required to produce a commercial result."

### B2.1 — resource sufficiency undefined
"This is a mandatory strategic objective.
However, the supplied documentation does not define:
- the minimum resource requirement;
- the period over which self-funding must be achieved;
- how project operating costs are to be calculated;
- what evidence establishes that a niche is economically sufficient.
The goal is clear. Its quantitative acceptance condition is not."

### B2.2 — willingness to pay standard undefined
"What is missing is an evidentiary standard. The document does not
distinguish, for example, between expressed interest, an actual purchase,
a recurring contract or another observable payment commitment.
Consequently, two operators could both claim to have satisfied this
condition using substantially different evidence."

### B2.3 — Consequence Assessment mitigation
"What is missing is a reproducible mechanism for deciding whether a
consequence has been sufficiently mitigated."

### B2.4 — scoring undefined
"The document does not define what scores 0, 1 and 2 mean or when scoring
is appropriate."

### B2.5 — Run 040 not justified against resource goal
"The supplied `RUN.md` explains what the experiment tests. It does not
explicitly establish why the duration and resource cost of this
prospective test are justified against Envoy's resource objective."

### B5 — top risk
"**1. Treating Run 040 as confirmation that government procurement has been selected.**
This is probably the most consequential potential error."

### Overall recommendation
"**My recommendation:** Treat the onboarding protocol as structurally
established but not yet reliably executable without Operator intervention.
The first priority should be resolving the discrepancies in the handoff
mechanism, rather than changing DDA or the underlying research method."

### Verdict
"ONBOARDING VERDICT: BLOCKED — The mandatory live-state verification in
Step 2 cannot be performed, the HEAD cannot be confirmed, and required
current-run artifacts and the last Architect decision are unavailable;
proceeding as an operationally verified Admin would violate the
repository's own handoff protocol."

---

## NAMAZU (MS1, Sakana AI)

### Header
MS1
[EXTERNAL]
Model: Namazu
Provider: Sakana AI

### A3.1 — protocol version
"OBSERVATION: handoff-current.md does not contain a field "Версия протокола".
It states "Основание: handoff-protocol LAB (адаптируется)". The protocol
version is only found in handoff-protocol.md itself ("v0.1").
IMPACT: A new Lead cannot complete Step 1 as written from handoff-current alone."

### A3.3 — designed staleness
"OBSERVATION: handoff-package.md Step 2 instructs to compare `HEAD:` from
handoff-current with `git rev-parse HEAD`, and if they do not match, record
that handoff-current is outdated. But handoff-current explicitly states it
is intentionally 1 commit behind. The procedure does not account for this
designed stalemate."

### A3.6 — CLAIM REFUTED (see RUN.md deviation 3)
"ROLES-v0.3.md §16.5: "See meta/ARCHIVER-ROLE.m"
OBSERVATION: Filename is truncated (missing final 'd'). The correct
filename is `meta/ARCHIVER-ROLE.md`."

### B1.3 — §9.1 reading, PARTIALLY REFUTED
"EXTERNALS-v0.4.md §9.1: "A Run with External responses and no REQUEST.md is incomplete."
REVISION-NOTICES.md RN-001: Confirms Runs 034, 037, 038, 039, 040 have no REQUEST.md.
handoff-current.md: Lists Runs 034, 037, 038, 039 as "CLOSED" and Run 040 as "IN PROGRESS".
CONTRADICTION: Per EXTERNALS-v0.4, these runs are incomplete; per
handoff-current, they are closed/in progress as if normally recorded."

### B1.4 — historical FIELD-LOG violation
"FIELD-LOG-v0.3.md §2: "The next field run MUST NOT begin while the previous
completed run remains undocumented or unpushed."
handoff-current.md Run history: "Run 021 — CLOSED — UNKNOWN (not in repo /
never committed)" and "field/036 — 5 raw in chat (no folder in repo / not committed)".
CONTRADICTION: Runs 022+ and 037+ began despite their predecessors (021 and
036) being closed but uncommitted."

### B4.3 — three MS regimes
"Pre-split Lead: MS453 was the last global number.
Post-split Admin/Archiver: Both start at MS1 (ROLES-v0.3.md §16.4).
External clean chat: Always MS1 per chat (EXTERNALS-v0.4.md §8.1).
IMPACT: The same abbreviation refers to three different counting regimes."

### B5.1 — numbering trap
"Starting message numbering from MS454 instead of ADM-MS1, because
handoff-current prominently states "LAST RESPONSE NUMBER: MS453"."

### A4 — objective followed
"WHICH I WOULD FOLLOW: I would follow DDA-v0.2.md §4 as the governing
project objective because it explicitly uses the word "goal" and states a
priority that governs field selection and work ordering. README.md
describes purposes without establishing priority."

### Verdict
"ONBOARDING VERDICT: BLOCKED
The decisive reason is that Step 2 of the mandatory startup procedure
requires terminal access and an Operator/Architect channel to execute
`git rev-parse HEAD`, `git status --short`, and `date`, none of which were
supplied, and without which the required "Подтверждённый SHA" and the four
explicit comparisons cannot be produced, making the first message and
subsequent state verification impossible as written."

---

## GROK 4.5 (MS1, xAI) — HEADER DEFECT PRESERVED

### Header AS RETURNED (defect, not corrected)
MS1
[EXTERNAL]
Model: <actual model name>
Provider: <provider>

### A3 — selective reading inside mandatory list
"handoff-package.md, "Порядок чтения (обязательный)", item 9:
"9. `meta/changelog.md` — история версий (можно читать выборочно, начиная с последних записей)."
The list is labelled "обязательный" yet the item itself states selective
reading is permitted. Execution order and completeness requirement are unclear."

### A3 — format regime conflict (prompt design defect)
"handoff-package.md requires Russian-language responses and ADM-MS
numbering for Admin; the present task is an External clean-chat run that
must begin with the MS1 / [EXTERNAL] header required by
EXTERNAL-BOOTSTRAP-v0.4.md §4. The two formatting regimes are not
reconciled for an audit that is itself framed as an External response."

### A3 / B1 — concurrent open runs
"FIELD-LOG-v0.3.md §2 states that the next field run MUST NOT begin while
the previous completed run remains undocumented or unpushed.
handoff-current.md simultaneously lists both Run 029 and Run 040 as
IN PROGRESS. Whether concurrent open runs are permitted, and which run is
"previous," is not resolved in the supplied text."

### B1 — §9.1 read correctly (contrasts Namazu)
"EXTERNALS-v0.4.md §9.1: "A Run with External responses but no REQUEST.md
is incomplete. FIELD-LOG §2 applies: the next Run must not begin until it
is resolved or explicitly marked UNKNOWN."
The Run records the UNKNOWN marker while remaining OPEN and while a later
T1 checkpoint is scheduled."

### B4 — PROVISIONAL ambiguity
""PROVISIONAL": applied to DDA-v0.2, FIELD-LOG-v0.3, EXTERNALS-v0.4,
EXTERNAL-BOOTSTRAP-v0.4, FIELD-SELECTION-v0.2, and to ROLES-v0.3 §16 only.
The term does not distinguish "draft pending first use" from "confirmed
structure with one provisional subsection.""

### A4 — objective followed
"DDA-v0.2.md explicitly elevates the resource contour as the project goal
governing field selection and ordering of work. That statement is the one
followed for the objective."

### Verdict
"ONBOARDING VERDICT: BLOCKED
The mandatory state-verification step cannot be executed without terminal
access and the four required git/date outputs, and several files listed as
mandatory or near-mandatory reading are absent from the supplied set."
