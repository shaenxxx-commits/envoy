# ENVOY — EXTERNALS v0.3

Версия: v0.3. Дата: 2026-12-13.
Заменяет: EXTERNALS-v0.2.md.
Status: PROVISIONAL.
SUPERSEDED BY: EXTERNALS-v0.4.md (2026-12-17)

## 0. Что изменилось относительно v0.2

- Состав External: Kimi заменён на GPT-6.
  Новый состав: GPT-6, Grok 4.5, Namazu (Sakana AI).
- Режим работы: clean chats вместо persistent.
  Каждый прогон — новый чат, без унаследованного
  контекста.
- MS-нумерация: локальная в каждом чистом чате
  (каждый начинается с MS1). Идентификация прогона —
  по Run-номеру, не по MS.
- §4.1 (persistent как исторический носитель)
  удалён; persistent-режим заменён §3 (clean chats) и §11.

Не изменилось:
- Роль External (§5).
- Независимость (§6).
- Interaction phase (§7) — не использовалась.
- Evidence discipline (§10).
- No invented access (§12).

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

Admin uses ADM-MS<N>; Archiver uses ARC-MS<N>. Both local. See docs/ROLES-v0.3.md §16.4.

## 9. Provenance

Every External response must remain attributable to:
- model;
- clean chat (identified by Run number);
- input (prompt text preserved in run folder);
- timestamp where available.

The Lead must not rewrite an External observation
into a form that obscures its origin.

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

## 13. Current External set and status

- GPT-6 — clean chats only.
- Grok 4.5 — clean chats only.
- Namazu (Sakana AI) — clean chats only.

No persistent chats. No MS continuity across runs.

## 14. Method rule

Do not optimize the External protocol before testing
it. Run the initial independent phase. Preserve all
responses. Then evaluate.

## 15. Version status

VERSION: v0.3
STATUS: PROVISIONAL
SUPERSEDES: EXTERNALS-v0.2
