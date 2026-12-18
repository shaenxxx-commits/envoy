# REQUEST — Run 043
DATE SENT: 2026-12-18T04:55:49+02:00
MODELS: GPT-6 (single External, exploratory pass)
IDENTICAL INPUT: n/a (one model)

## Prompt (verbatim)

MS1
[EXTERNAL]
Model: <actual model name>
Provider: <provider>

RUN 043 — PROFILE COHERENCE AND ONBOARDING AUDIT

SUBJECT

A public GitHub profile: https://github.com/shaenxxx-commits
14 public repositories. Account created 2026-03-21. Zero stars, zero
followers, no profile bio, no name, no location, no blog link.

The owner states the following, and you should treat it as asserted
context, not as verified fact:

- The central project from which everything grew is MAIA.
- Then, in order of personal importance: nova-cortex-lab, envoy, karcas-dda.
- Other repositories are ideas captured as documentation scaffolds so
  that the essence is not lost and work can resume later.
- The owner is a solo operator, not a professional developer, came from
  an unrelated field, began working with LLMs roughly a year ago from
  zero, and built this without a community or professional network.
- GitHub was originally intended as an entry point for LLM agents, not
  as a portfolio for human readers.


VERIFIED INVENTORY (operator terminal, 2026-12-18T04:55:49+02:00)

GitHub public repos (14): POST, him, nova-cortex-lab, maia, mataly-public,
karcas-dda, field-simcord, envoy, nova-registry, klan,
shaenxxx-commits.github.io, novohalyshchyna-repo, posoh-docs, posoh

Local working copies present for: nova-cortex-lab, envoy, karcas-dda,
posoh, posoh-docs, mataly, mataly-public, him, field-simcord,
nova-registry, novohalyshchyna-repo, shaenxxx-commits.github.io
Local copy ABSENT for: POST, klan
Local maia/ contains only sessions/ and has NO git repository.
The GitHub maia repo is the only copy of MAIA documentation.

Last commits observed locally:
nova-cortex-lab ed4690b README: publication layer updated, 8 POINT, entry points
envoy eae0709 Update handoff-current for Run 042
karcas-dda dab53e4 v1.2 templates/, meta/karcas-version.md, D-20261019-01
posoh 3442b28 feat: Stage 1 ingest text, voice, photo to stream.md
posoh-docs 12ab0f6 Add Sub-0 documentation and finalize all documents
mataly bdbb859 records/012-external-review-kimi.md, D-20261020-01
mataly-public 15d3b5c init public MATALY repo, sanitized
him c6676c0 CURRENT_STATE.md fixes F-001..F-013, D-20261115-04
field-simcord 1c4901c records/run-5/obs-042 Bitbon code architecture
nova-registry f1c5d12 docs: mark GitHub mirror as completed
novohalyshchyna-repo 2b7a2e3 AGENT.md v1.1 evidence hierarchy, OCR rule
github.io 6168e33 post 024 No-default replication: Second Positive Case

Commit messages in several repos are role-tagged, e.g.
"[vedushchiy / DeepSeek]", "[arkhivator / DeepSeek]", "[veduchyi / DeepSeek]"
in Russian and Ukrainian. Treat this as an observation to verify, not
as an established fact about how work was organised.

Start reading from GitHub. Local copies are asserted to be in sync;
minor divergence is possible and is not itself a finding.


ENTRY POINTS (given, not to be guessed)

Origin project: https://github.com/shaenxxx-commits/maia
Then in stated order of importance:
https://github.com/shaenxxx-commits/nova-cortex-lab
https://github.com/shaenxxx-commits/envoy
https://github.com/shaenxxx-commits/karcas-dda
Publication layer: https://github.com/shaenxxx-commits/shaenxxx-commits.github.io
Applied framework instance: https://github.com/shaenxxx-commits/nova-registry
Personal tooling: https://github.com/shaenxxx-commits/posoh

Raw file access pattern that works:
https://raw.githubusercontent.com/shaenxxx-commits/<repo>/main/<path>
Directory listing via GitHub API is unavailable. Construct raw URLs from
file names you have seen in README or other documents. If a path cannot
be retrieved, report CANNOT ACCESS for it and continue.

Start with maia. Do not assume the profile page tells you what matters;
it has no bio and no pinned repositories.

TASKS

1. MAP THE SYSTEM
   Read what you can actually retrieve. Establish what each repository
   is, what state it is in, and how it relates to the others. Distinguish:
   - a working system with code and data
   - a method or framework document set
   - a captured idea with little or no implementation
   - a publication or presentation layer
   - abandoned or superseded material
   For each: name, what it claims to be, what it actually contains,
   whether the claim and the content match.
   State explicitly which repositories you could NOT read.

2. TRACE THE LINEAGE
   The owner says MAIA is the origin. Test this against the documents.
   What concepts originate there, where do they reappear, and did they
   change meaning in transit? Name concrete concepts and cite files.
   If the evidence contradicts the stated lineage, say so plainly.

3. AGENT ONBOARDING TEST
   Assume you are a fresh LLM agent told only: "continue work on this
   profile". Attempt to determine, from the repositories alone:
   - where to start reading
   - what is currently active versus dormant
   - what the current state of each active line is
   - what decisions are already made and must not be relitigated
   - what is forbidden
   Report every point where you cannot determine this, must guess, or
   find contradictory instructions. Quote the text you found unclear.
   This is the primary test. Be specific about failure points.

4. HUMAN READER TEST
   Now assume a human stranger arrives at the profile with no context
   and no way to ask questions. They spend five minutes.
   What do they conclude? What would they need in order to conclude
   that this person does serious work? State what is missing, not what
   should be written.

5. EVIDENCE OF COMPETENCE
   Independent of presentation: what in these repositories constitutes
   demonstrable capability? Look for:
   - methods applied more than once, with results
   - recorded failures and their corrections
   - version history showing revision under external criticism
   - separation of verified fact from interpretation
   - anything falsifiable that was actually tested
   Name the strongest three pieces of evidence, with file references.
   Then name what a sceptical reviewer would dismiss and why.

6. GAPS THAT MATTER
   List what is missing, ordered by consequence. For each: what breaks
   without it, and whether it can be fixed by one person with no budget
   and no network. Do not propose marketing. Do not propose features.
   Only what stands between the current state and a stranger being able
   to verify that this work is real.

RULES

- Keep distinct: FACT / OBSERVATION / HYPOTHESIS / UNKNOWN.
  Never convert OBSERVATION->FACT, HYPOTHESIS->FACT, UNKNOWN->ASSUMPTION.
- Every claim about a repository needs a URL you actually retrieved.
  No URL -> mark UNKNOWN, do not assert.
- Directory listing via GitHub API may be unavailable. If so, say so and
  work from raw file URLs you can construct from names you have seen.
- Do not invent access. If a page could not be retrieved, report that.
- Do not count lines, bytes or files. Numeric metrics are out of scope.
- Negative findings are valid. "This repository is an empty scaffold"
  is a useful answer. So is "I could not verify enough to judge".
- You may recommend. You do not decide.
- Do not flatter. The owner has explicitly asked for an assessment that
  can be acted on, not encouragement.

NOT SUPPLIED TO YOU

- Any conversation between the owner and previous agents.
- Any private repository, local filesystem, or terminal access.
- Any prior audit of these repositories.
- The owner's own explanation beyond the asserted context above.
- Answers from other models. You are working alone in this pass.
- Any information about the owner's identity, location, or profession
  beyond what is stated above.

RESPONSE FORMAT

Begin with the four header lines exactly as shown.
Then sections 1-6 in order.
End with two lines:
SYSTEM VERDICT: <one sentence: what this profile actually is>
DECISIVE GAP: <one sentence: the single thing that most blocks verification>

## Attachments supplied
None. All material retrieved by the model from public URLs.

## Not supplied
See NOT SUPPLIED TO YOU section above.
