# REVISION NOTICES — ENVOY

## RN-001 — External prompts not preserved (clean-chat Runs)

DATE: 2026-12-17
RAISED BY: Admin (ADM-MS29), audit ARC-MS33 §E
SCOPE: Runs 034, 037, 038, 039, 040

FACT: No REQUEST.md or equivalent prompt record exists in the
repository for any clean-chat Run. Verified by full-repository
audit ARC-MS33 on HEAD c005118. Run 040 additionally confirmed by
the predecessor session transfer report (files transferred: RUN,
SYNTHESIS, three external responses; no prompt file).

CONSEQUENCE: The input given to each External is unknown. For
Run 040 the three responses differ in volume by a factor of 8.6
(GPT-6 75.6K, Namazu 17.7K, Grok 8.8K). Whether this reflects
different reasoning or different input cannot be determined.
The consensus reported in Run 040 SYNTHESIS §2 is therefore
attributable but not fully verifiable as independent agreement.

NOT DONE: Prompts are not reconstructed. FIELD-LOG §3.1 forbids
substituting Lead reconstruction for lost artifacts. These Runs
record UNKNOWN — PROMPT NOT PRESERVED.

CORRECTIVE ACTION: EXTERNALS-v0.4 §9.1 makes REQUEST.md a required
Run artifact, preserved before responses are archived.

STATUS: OPEN — applies to future Runs; historical Runs unchanged.
