# Field Run 041 — Repository and Onboarding Audit

FIELD: ENVOY ITSELF (documentation and onboarding mechanism)
STAGE: INDEPENDENT EXTERNAL AUDIT
STATUS: CLOSED (synthesis complete; corrections pending Architect decisions)
RESULT: Three independent clean-chat audits at commit fd0fb22. All three
returned ONBOARDING VERDICT: BLOCKED. Objective understood correctly by
all three per DDA-v0.2 §4. One header defect (Grok 4.5). Two External
claims checked and refuted.

## Objective

Test whether the documentation produced on 2026-12-17 (DDA-v0.2,
EXTERNALS-v0.4, EXTERNAL-BOOTSTRAP-v0.4, RN-001, synced reading lists)
allows a newly arrived agent to onboard without manual clarification,
and whether the documents are internally coherent.

This Run audits the project's own documentation, not an external field.
Research contour only. No resource claim is made or implied.

## Provenance

- COMMIT UNDER AUDIT: fd0fb22e917606838e84ca546f5e204fe4df2208
- HEAD verified by Operator terminal before dispatch: fd0fb22
- DATE SENT: 2026-12-18T02:18:37+02:00
- PROMPT RECORD: REQUEST.md, preserved BEFORE dispatch
  (first clean-chat Run to satisfy EXTERNALS-v0.4 §9.1)
- IDENTICAL INPUT: yes — same prompt text to all three models
- MODE: three separate clean chats, no cross-visibility

## RAW LOCATION — EXPLICIT LIMITATION

FULL RAW NOT COMMITTED (Architect decision 2026-12-18).
Full responses exist only in the Operator's chat sessions with each
External model (three separate clean chats, 2026-12-18). They were NOT
transmitted to the Archiver session and are NOT held there.
The repository preserves verbatim extracts only (EXTRACTS.md), selected
as the evidentiary basis for SYNTHESIS.md.

This is NOT reconstruction. Extracts are quoted verbatim with model and
section attribution. What is deliberately not preserved is the full text,
including passages not relied upon in the synthesis.

Consequence: verification is partial and single-custodian. If the
Operator's chat sessions are lost, extracts become the sole surviving
evidence and non-extracted passages are unrecoverable. There is no second
holder of the full raw. This limitation is accepted explicitly, following
the precedent of Runs 036 and 039 (raw in chat by Architect decision), but
is stricter than those Runs because verbatim extracts are retained.

Correction record: the initial draft of this section (ADM-MS58) stated
that full raw was also held in the Archiver session. That was false —
ADM-MS54 was cancelled before transmission and only extracts were sent.
Flagged by Archiver (ARC-MS46), corrected by Admin before commit.

## Input boundary (stated in the prompt)

Supplied: 13 raw file URLs pinned to commit fd0fb22.
NOT supplied: directory listings (GitHub API browsing unavailable),
terminal access, git commands, live HEAD verification, changelog.md,
ARCHIVER-ROLE.md, ROADMAP-v0.2.md, Run 040 SYNTHESIS.md, t0-snapshot.json,
Run 040 external responses, prior External prompts, operator-Lead
conversation history, other models' answers in this Run.

Interpretation constraint: BLOCKED verdicts are partly an artifact of
the audit design — no terminal was given, by design. They establish that
the start procedure requires an Operator and does not describe how to
request one. They do not establish that the documentation is unusable.

## External passes

- GPT-6 (MS1, OpenAI, clean chat) — header correct
- Namazu (MS1, Sakana AI, clean chat) — header correct
- Grok 4.5 (MS1, xAI, clean chat) — HEADER DEFECT, see below

Model identity for Grok 4.5 established by the Operator, not by the
response itself.

## Recorded deviations

1. Grok 4.5 returned unfilled placeholders in the required header
   ("Model: <actual model name>", "Provider: <provider>").
   Violates EXTERNALS-v0.4 §8.1 and EXTERNAL-BOOTSTRAP-v0.4 §4.
   Extract preserved verbatim; header NOT corrected retroactively.

2. Prompt design defect (Admin): handoff-package.md prescribes Russian
   and ADM-MS numbering for Admin, while the audit required the
   MS1 / [EXTERNAL] header. Grok 4.5 flagged the incompatibility and
   resolved it by assumption. The conflict originates in the prompt,
   not in the repository.

3. Two External claims checked against the repository and REFUTED
   (Operator terminal at fd0fb22, Admin ADM-MS53):
   - Namazu: truncated filename "meta/ARCHIVER-ROLE.m" in ROLES §16.5.
     grep shows all 12 occurrences carry ".md". Not a defect.
   - Namazu: EXTERNALS-v0.4 §9.1 unconditionally blocks the next Run when
     REQUEST.md is absent. Verbatim text includes "or explicitly marked
     UNKNOWN"; Run 040 carries that marker. Grok 4.5 read it correctly.
     Not a blocking contradiction, but the wording invites misreading.

## Files

- REQUEST.md — prompt, preserved before dispatch
- EXTRACTS.md — verbatim extracts from the three responses
- SYNTHESIS.md — Admin compilation per handoff-protocol §12

## Next observation

Corrections arising from this audit require Architect decisions and are
a separate step. None applied here. Open items are listed in SYNTHESIS.md.
