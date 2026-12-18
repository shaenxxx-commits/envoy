# REQUEST — Run 041
DATE SENT: 2026-12-18T02:18:37+02:00
MODELS: GPT-6, Grok 4.5, Namazu
IDENTICAL INPUT: yes

## Prompt (verbatim)

MS1
[EXTERNAL]
Model: <actual model name>
Provider: <provider>

RUN 041 — REPOSITORY AND ONBOARDING AUDIT

You are given a public repository and a fixed list of files to read.
Repository: https://github.com/shaenxxx-commits/envoy
Commit under audit: fd0fb22e917606838e84ca546f5e204fe4df2208

TASK
Two things, in this order:
A. Attempt the onboarding procedure defined by the repository itself,
   using only the files listed below. Record every point where you
   cannot proceed, must guess, or find contradictory instructions.
B. Assess whether the documentation is internally coherent.

Read these files. Raw URLs, all at commit fd0fb22:
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/meta/handoff-package.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/meta/handoff-protocol.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/meta/operator-preferences.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/meta/handoff-current.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/docs/DDA-v0.2.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/docs/ROLES-v0.3.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/docs/FIELD-LOG-v0.3.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/docs/EXTERNALS-v0.4.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/docs/EXTERNAL-BOOTSTRAP-v0.4.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/docs/FIELD-SELECTION-v0.2.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/README.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/meta/REVISION-NOTICES.md
https://raw.githubusercontent.com/shaenxxx-commits/envoy/fd0fb22e917606838e84ca546f5e204fe4df2208/field/040-uk-procurement-t0/RUN.md

PART A — ONBOARDING ATTEMPT
handoff-package.md defines a start procedure. Execute it as written.
Report:
A1. Which steps you could complete from the supplied files alone.
A2. Which steps require something you were not given. Name the missing item.
A3. Every instruction that is ambiguous, self-contradictory, or whose
    execution order is unclear. Quote the text you found unclear.
A4. What you understood the project's objective to be, after reading.
    Quote the sentence(s) you based this on. If different files gave you
    different objectives, quote both and say which you would follow.
A5. Anything you had to assume to continue. List assumptions explicitly.

PART B — COHERENCE
B1. Contradictions between files. For each: file, section, verbatim quotes
    of both sides. Do not resolve them; report them.
B2. Requirements stated as mandatory but with no described mechanism for
    fulfilling them. Quote the requirement, state what is missing.
B3. References pointing to superseded or absent documents.
B4. Terms used with different meanings in different files.
B5. What a newly arrived operator would most likely get wrong.

RULES
- Keep distinct: FACT / OBSERVATION / HYPOTHESIS / UNKNOWN.
  Never convert OBSERVATION->FACT, HYPOTHESIS->FACT, UNKNOWN->ASSUMPTION.
- Quote verbatim when reporting a defect. No paraphrase of quoted text.
- Do not count lines, bytes, or files. Numeric metrics are out of scope.
- If a file cannot be retrieved, write CANNOT ACCESS for it and continue.
- Do not claim access to anything you did not retrieve.
- You may recommend. You do not decide. Do not present a recommendation
  as a decision.
- Do not propose rewriting past Runs.

NOT SUPPLIED TO YOU
- Directory listings. GitHub directory/API browsing is unavailable;
  only the raw file URLs above work. You cannot enumerate folders.
- Any file not in the list above, including: docs/ROADMAP-v0.2.md,
  meta/changelog.md, meta/ARCHIVER-ROLE.md, all other field/ folders,
  field/040-uk-procurement-t0/SYNTHESIS.md, t0-snapshot.json,
  and the three external audit responses of Run 040.
- Terminal access, git commands, live HEAD verification. The commit SHA
  above is asserted by the operator, not verified by you.
- The prompts previously sent to external models in earlier Runs.
  They were not preserved (see REVISION-NOTICES.md RN-001).
- Any conversation between the operator and previous Lead sessions.
- Answers from other external models in this Run. You are independent.

RESPONSE FORMAT
Begin with the four header lines exactly as shown above.
Then PART A (A1-A5), then PART B (B1-B5).
End with a single line: ONBOARDING VERDICT: READY | READY WITH GAPS | BLOCKED
followed by one sentence stating the decisive reason.

## Attachments supplied
None. All material is referenced by raw URL at commit fd0fb22.

## Not supplied
See the NOT SUPPLIED TO YOU section of the prompt above.
