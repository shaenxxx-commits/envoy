# EXTRACTS — Run 043

Verbatim fragments from GPT-6 (MS1, OpenAI). Full raw not committed,
see RUN.md. Selection basis: fragments supporting RUN.md conclusions.
Nothing edited.

---

### Header
MS1
[EXTERNAL]
Model: GPT-6
Provider: OpenAI

### Evidence standard declared by the External
"**FACT** means that a retrieved public GitHub page or file contains the
cited information. It does not mean that operational claims inside that
document have been independently verified."

### Profile-level correction
"One detail worth correcting: the profile's "Stars 3" is the account's
starred-repository tab, not three stars received by the owner's work."

### MAIA classification
"**Documentation mirror for a claimed operational system.** The public
repository's contents match its stated role as a documentation mirror.
They do not provide the implementation needed to independently reproduce
or inspect the running system."

### Lineage — qualified support
"**CONCLUSION:** The asserted lineage is supported in a qualified form.
MAIA is a documented origin for the architecture and the
documentation-driven approach. KARCAS-DDA is explicitly composite. The
evidence does **not** support the stronger claim that every important
method or concept in the other projects originated in MAIA."

"A later MAIA decision describes KARCAS-DDA as a framework compiled from
MAIA, NOVA CORTEX LAB and Envoy. It also records unresolved differences
between their principles rather than claiming that the projects were
identical."

"LAB's central question concerns whether interaction between LLM nodes
produces a stable transformation that isolated nodes do not. ... It is
better understood as a parallel research line that later contributed to
the composite KARCAS framework."

"**OBSERVATION:** The profile is better described as a family of projects
with a common methodological ancestry than as one expanding software
system."

### Onboarding verdict
"**Agent onboarding verdict:** The repositories contain project-specific
onboarding instructions, but they do not yet form a dependable
profile-wide onboarding system. A new agent can discover much of the
method; it cannot reliably establish the current state and next action
across the whole profile without asking the owner or making assumptions."

"**UNKNOWN from the profile alone.** The GitHub profile exposes
repositories but no central project map explaining the hierarchy or
reading order."

### Claim 1 — REFUTED by terminal
"The README lists `DDA-v0.1.md` and `FIELD-SELECTION-v0.1.md` as current
working documents. ... This is a direct onboarding defect: the
repository's advertised entry point sends an agent to obsolete material."

### Claim 2 — CONFIRMED
"The README and version metadata identify v1.2, but `00_ENTRY.md` calls
the framework v1.1. The agent is told to use the entry document first, so
it encounters a stale version claim at the point where it is supposed to
establish the current version."

### Claim 3 — CONFIRMED
"The current-state document lists voice ingestion as a next task, while
the bot source contains a voice handler that downloads and transcribes
voice messages. ... The `requirements.txt` file also omits the Whisper
dependency imported by the bot."

### Other coherence findings (sibling repos, not acted on)
"`CURRENT_STATE.md` reports Run 4 closed. `HANDOFF.md` says Run 4 is not
closed. There is no clear precedence rule in the retrieved files that
lets an agent resolve this safely." (field-simcord)

"Its MAIA index constructs links to the `posoh` repository for documents
that the MAIA README says are in the MAIA documentation mirror."
(posoh-docs)

"The website says: "Corpus snapshot: 019 only" ... The LAB README
describes a corpus extending through 024, and the handoff records 025 as
completed."

### Evidence of competence — three named
"1. MAIA — correction of a mistaken database diagnosis ... the audit then
identifies the mistake: it queried the wrong database field. The score
was stored in `status`, not in the assumed metadata field."

"2. LAB — explicit failure criteria and a restrained experimental
conclusion ... The 022 attempt failed that condition. The subsequent 023
record describes a positive result on the selected comparison, but labels
it preliminary, notes that it is a single case and does not claim that
the wider hypothesis has been confirmed."

"3. Envoy — method revised after discovering an untested dimension ...
DDA v0.2 records that the resource-oriented contour had not been exercised
in Runs 001–040."

### Sceptical counter-assessment
"The correct sceptical conclusion is not that the work is unreal. It is
that the public evidence supports competence in structuring
investigations, recording limits and revising methods more strongly than
it supports claims of independently verified operational systems or
externally replicated research findings."

### Verdict lines
"SYSTEM VERDICT: This profile is a loosely connected research and tooling
portfolio built around MAIA's documentation-driven architecture, with
substantive experimental and field-research lines, several method
scaffolds, and a small number of implemented utilities—but without a
reliable public map of their hierarchy and current state."

"DECISIVE GAP: A stranger cannot follow a continuous, current public
evidence chain from the profile to the canonical project state, primary
inputs, execution or research trace, and resulting conclusion."
