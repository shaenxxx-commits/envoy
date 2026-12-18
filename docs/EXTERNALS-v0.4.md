# ENVOY — EXTERNALS v0.4

Версия: v0.4. Дата: 2026-12-17.
Заменяет: EXTERNALS-v0.3.md.
Status: PROVISIONAL.

## 0. Что изменилось относительно v0.3

Основание — два наблюдаемых сбоя, не спекуляция (handoff-protocol §15):

1. Аудит ARC-MS33 (2026-12-17) установил: ни один clean-chat Run
   (034, 037, 038, 039, 040) не имеет сохранённого текста промпта.
   Требование §9 v0.3 ("prompt text preserved in run folder") осталось
   текстом без механизма исполнения. Переход на clean chats (v0.3,
   2026-12-13) сделал прогоны невоспроизводимыми: вход неизвестен,
   объём данных, полученных каждым внешним, неустановим.
   Добавлен §9.1 — промпт как обязательный артефакт Run.

2. Зафиксировано отклонение: в промпт внешнего была включена ролевая
   установка ("Ты выступаешь как независимый аналитический рецензент..."),
   задающая позицию оценки до предъявления материала. Это нарушает
   §6 (независимость) и ROLES-v0.3 §6 (Lead не формирует ответ внешнего
   заранее). Добавлен §6.1 — запрет ролевых и позиционных установок.

Не изменилось: состав External (§2), clean chats (§3), отделение от
других проектов (§4), роль External (§5), interaction phase (§7),
нумерация (§8), provenance (§9), uncertainty (§10), история Kimi (§11),
no invented access (§12), method rule (§14).

## 1. Purpose

External nodes are independent analytical nodes
used by Envoy for field reconnaissance and
controlled cross-analysis.

They are instruments of the Envoy method. They do
not own the project, define its field, or replace
the Lead.

## 2. External configuration

Envoy uses three External nodes:

1. GPT-6
2. Grok 4.5
3. Namazu (Sakana AI)

## 3. Clean chat initialization

Each External run uses a new clean chat. No prior
Envoy context is assumed.

Consequence:
- no accumulated context between runs;
- each prompt must be self-contained;
- no reliance on persistent chat memory;
- no cross-run carryover unless explicitly supplied.

## 4. Separation from previous projects

Previous conversations with the same models in
other projects are not Envoy External sessions.
Historical material may be consulted later if
explicitly designated as a source, but must not be
silently mixed with a clean External response.

Envoy provenance remains separate.

## 5. External role

An External node is asked to:
- inspect the supplied material;
- identify relevant structures;
- state uncertainties;
- identify alternative explanations;
- flag methodological problems;
- identify potentially useful observations.

An External is not asked to:
- decide what Envoy ultimately does;
- invent field facts;
- claim access to unavailable information;
- present hypotheses as established facts;
- conceal uncertainty.

## 6. Independent phase

Each clean-chat run is independent by construction.
External A cannot see B or C, because each runs in
its own new chat.

### 6.1 Prompt neutrality (added v0.4)

The prompt supplies material, task, and required
output format. It does not supply a position.

Forbidden in an External prompt:

- assigning a role or stance ("you act as an
  independent reviewer", "as a critic of this
  experiment", "as an adversary of the Lead");
- stating the Lead's conclusions inside the data
  section;
- indicating which hypothesis the Lead expects to
  hold;
- indicating another External's answer, unless an
  interaction phase is explicitly declared (§7);
- evaluative framing of the material ("this design
  is promising", "this cohort is weak").

Permitted:

- the field question and its boundary;
- the raw material, unedited, with its provenance;
- the list of questions to address;
- the required response header (§8.1) and the
  required evidence labels;
- explicit statement of what the External has NOT
  been given (§12).

Rationale: a role assignment sets the evaluative
frame before the External sees the data. Agreement
obtained under a supplied frame is not independent
agreement (ROLES-v0.3 §6, §9).

If the Lead cannot construct a neutral prompt, it
shows the draft to the Architect before sending.

## 7. Interaction phase

Not used in current configuration. If introduced,
each step must be recorded: which External received
which material, in what order, at what stage.

## 8. Required identification

### 8.1 Message numbering

Each External response begins with MS<number> on
the first separate line.

MS is local to the clean chat. Each new chat starts
at MS1. MS does not identify the run — the Run
number does (e.g. Run 034, Grok, MS1).

Every External response begins with:

MS<number>
[EXTERNAL]
Model: <model name>
Provider: <provider>

Only the model and provider identities are required.

### 8.2 Lead numbering

Admin uses ADM-MS<N>; Archiver uses ARC-MS<N>.
Both local. See docs/ROLES-v0.3.md §16.4.

## 9. Provenance

Every External response must remain attributable to:
- model;
- clean chat (identified by Run number);
- input (prompt text preserved in run folder);
- timestamp where available.

The Lead must not rewrite an External observation
into a form that obscures its origin.

### 9.1 Prompt preservation is mandatory (added v0.4)

The exact prompt text sent to each External is a
required Run artifact, equal in status to the raw
response.

File: field/<NNN>-<slug>/REQUEST.md

Minimum content:

    # REQUEST — Run <NNN>
    DATE SENT: <ISO date, from terminal `date`>
    MODELS: <list of models receiving this prompt>
    IDENTICAL INPUT: yes | no (if no — per-model diff below)

    ## Prompt (verbatim)
    <full text as sent, unedited>

    ## Attachments supplied
    <file names, sizes, and what was extracted from them>

    ## Not supplied
    <what the External did NOT receive>

Rules:

- One REQUEST.md per Run if the prompt was identical
  for all models; otherwise one file per model
  (REQUEST-<model>.md) with the difference stated.
- The prompt is preserved BEFORE the responses are
  archived, not reconstructed afterwards.
- If the prompt was lost, the Run records
  UNKNOWN — PROMPT NOT PRESERVED. Reconstruction
  from memory is forbidden (FIELD-LOG §3.1).
- Admin produces REQUEST.md content; Archiver places
  it in the repo (ROLES-v0.3 §16).
- A Run with External responses but no REQUEST.md has an
  incomplete provenance record. This does NOT block the next Run
  if the gap is explicitly marked in the Run record as
  UNKNOWN — PROMPT NOT PRESERVED, with a reference to a revision
  notice. Marking is the resolution available for historical Runs;
  reconstruction is forbidden (FIELD-LOG §3.1).
  For NEW Runs the requirement is strict: REQUEST.md must exist
  before responses are archived. An unmarked absence blocks the
  next Run per FIELD-LOG §2.

Reason this is a hard requirement: without the input,
an External response cannot be interpreted. Differences
between models may come from different inputs rather
than different reasoning, and this is undetectable
after the fact.

## 10. Unknown and uncertainty

External nodes must be allowed to state:
UNKNOWN
UNCERTAIN
INSUFFICIENT EVIDENCE
CANNOT VERIFY

These states are valid outputs.

## 11. Configuration change

The change from v0.2 (Kimi, persistent) to v0.3
(GPT-6, clean) is explicit and versioned.

Kimi responses from Runs 001-004, 015, 019, 021
remain in the repository as historical External
artifacts. They are not used in new runs.

## 12. No invented access

External nodes must not claim:
- access to private systems they cannot access;
- access to repository contents they have not
  actually received or inspected;
- knowledge of unpublished field events;
- results of experiments not supplied to them.

The prompt should state explicitly what was not
supplied, so that this boundary is checkable.

## 13. Current External set and status

- GPT-6 — clean chats only.
- Grok 4.5 — clean chats only.
- Namazu (Sakana AI) — clean chats only.

No persistent chats. No MS continuity across runs.

## 14. Method rule

Do not optimize the External protocol before testing
it. Run the initial independent phase. Preserve all
responses. Then evaluate.

Note (v0.4): §6.1 and §9.1 are not optimizations.
They restore conditions that v0.3 assumed but did not
enforce, after the absence was observed in five Runs.

## 15. Version status

VERSION: v0.4
STATUS: PROVISIONAL
SUPERSEDES: EXTERNALS-v0.3
