# Field Run 043 — Profile Coherence and Onboarding Audit

FIELD: OPERATOR'S PUBLIC GITHUB PROFILE (all repositories)
STAGE: SINGLE EXTERNAL EXPLORATORY PASS
STATUS: CLOSED (scope deviation recorded; no corrections applied)
RESULT: One clean-chat audit of github.com/shaenxxx-commits. Lineage from
MAIA supported in qualified form. Agent onboarding across the profile is
not dependable. Three checkable claims verified by terminal: one refuted,
two confirmed.

## Scope deviation — recorded, not concealed

The Operator requested a comparison of the overall picture across the
profile. Admin expanded the subject without sanction to include
"fitness as a showcase for strangers" and "evidence of competence for
monetization". Two of six tasks served a question the Operator had not
asked. Admin then proposed corrections in POSOH, which the Operator had
explicitly placed outside the priority hierarchy. The Operator stopped
this twice. Recorded as an Admin process failure.

Second Admin failure: the lineage task was framed as "MAIA is the origin
from which everything grew architecturally". The Operator's actual
statement was that MAIA is his first and main project, a working system
with software, on which he learned and whose principles he reused.
Admin substituted a stronger claim and had the External test it. The
External partially refuted the substituted claim, not the Operator's.

Third Admin failure: prompt written in English by template inertia;
response returned in English, which the Operator is not obliged to read.

## Provenance

- DATE SENT: 2026-12-18T04:55:49+02:00 (Operator terminal `date -Is`)
- PROMPT RECORD: REQUEST.md, preserved BEFORE dispatch (EXTERNALS-v0.4 §9.1)
- MODEL: GPT-6 (OpenAI), single External, clean chat
- IDENTICAL INPUT: n/a (one model)
- Envoy HEAD at dispatch: eae07090bcc44dcd2f1ce3abd281bf0338fc63c0

## RAW LOCATION — EXPLICIT LIMITATION

FULL RAW NOT COMMITTED (Architect decision, same as Runs 041/042).
Full response exists only in the Operator's chat session with GPT-6
(2026-12-18). NOT transmitted to the Archiver session, NOT held there.
Repository preserves verbatim extracts only (EXTRACTS.md).
Not reconstruction: extracts quoted verbatim with section attribution.
Verification is partial and single-custodian. If the chat is lost,
non-extracted passages are unrecoverable.

## Input boundary

Supplied: profile URL, 14 repo names, verified local inventory, entry
points, raw URL pattern, asserted context about the owner.
NOT supplied: conversations with previous agents, private repos, local
filesystem, terminal, prior audits, other models' answers.

## Verification of External claims (Operator terminal, ADM-MS122)

1. REFUTED — "Envoy README points to superseded DDA-v0.1 and
   FIELD-SELECTION-v0.1". Local README lists DDA-v0.2,
   FIELD-SELECTION-v0.2, ROLES-v0.3, EXTERNALS-v0.4,
   EXTERNAL-BOOTSTRAP-v0.4, FIELD-LOG-v0.3, ROADMAP-v0.2.
   The stale listing came from an indexed cache, not the repository.

2. CONFIRMED — karcas-dda/00_ENTRY.md line 5 states
   "DDA Framework v1.1, pilot"; README states v1.2.
   The mandatory entry document misstates the version.
   Not corrected in this Run: different repository, requires its own
   decision. Recorded here as an observation about a sibling project.

3. CONFIRMED AND EXTENDED — posoh/CURRENT_STATE.md line 19 lists voice
   ingest as a pending task; src/bot.py contains `import whisper`,
   `whisper.load_model("small")`, a full handle_voice handler and its
   registration. requirements.txt has no whisper entry.
   Three divergences: state behind code, undeclared dependency,
   blocking model load at import. Not corrected: POSOH is outside the
   Operator's stated priority hierarchy.

## What this Run establishes

- MAIA is a documented origin for the documentation-driven principle and
  append-only memory. KARCAS-DDA is explicitly composite (MAIA + LAB +
  Envoy) per MAIA DECISIONS.md. LAB is a parallel research line.
  Envoy asserts independence. The profile is a family of projects with
  shared methodological ancestry, not one expanding system.
- Per-repository onboarding instructions exist; a profile-wide dependable
  onboarding path does not.
- Strongest evidence of competence identified by the External consists of
  recorded self-corrections, not framework volume.

## What this Run does not establish

- Nothing about resource potential or monetization. Tasks touching that
  were out of scope and their output is not treated as a finding.
- No assessment of MAIA's live operational state: server not accessible.
- No independent replication of any project's results.

## Files

- REQUEST.md — prompt, preserved before dispatch
- EXTRACTS.md — verbatim extracts
- RUN.md — this record. No SYNTHESIS.md: single External, exploratory
  pass, compilation would add interpretation without independent input.

## Next observation

None proposed. Resource question remains open and is not addressed by
this Run. Corrections in sibling repositories require their own decisions.
