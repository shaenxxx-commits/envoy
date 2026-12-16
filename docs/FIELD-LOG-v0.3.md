# FIELD LOG v0.3

Версия: v0.3. Дата: 2026-12-16.
Заменяет: FIELD-LOG-v0.2.md.
Status: PROVISIONAL.

## 0. Что изменилось относительно v0.2

- External работает в clean chats (EXTERNALS-v0.3):
  persistent-модель и §3.1 (recovery from persistent chat)
  помечены историческими (applies to Runs 001–002 only).
- Run Structure разграничивает Admin (content) и
  Archiver (оформление в репо, коммит, push) —
  ROLES-v0.3 §16.
- §6 Run Naming: идентификация External-ответа —
  Run + model + MS1 (clean chat), не persistent-счётчик.
- §7 Git Rule: Admin производит content, Archiver
  оформляет, коммитит, пушит.
- Примеры обновлены: GPT-6 вместо Kimi, Run + model
  вместо GROK-MS5/KIMI-MS6.

Не изменилось:
- Evidence States (§4).
- External Independence (§5).
- Provenance layers (§3) — кроме исторической
  пометки для persistent.

## 1. Purpose

Field Log is the persistent operational record of
Envoy field work.

## 2. Run Structure

Every completed field run MUST produce:

1. A run record (Admin produces content: RUN.md).
2. Preserved raw External outputs (or explicit
   UNKNOWN / archived-external marker). Admin
   provides raw; Archiver places in repo.
3. A separate Lead synthesis (SYNTHESIS.md,
   Admin produces content).
4. Explicit decision, if any (Admin content).
5. Explicit next observation (Admin content).
6. Git commit (Archiver).
7. Git push to origin/main (Archiver).

Admin produces content. Archiver preserves it.
See ROLES-v0.3 §16.

The next field run MUST NOT begin while the
previous completed run remains undocumented or
unpushed.

## 3. Provenance

The following layers MUST remain distinguishable:

- raw-external — captured at the run moment
  (clean-chat response).
- archived-external — HISTORICAL. Re-supplied by
  a persistent External node (Runs 001–002 only).
  Clean-chat mode has no recovery path.
- RUN RECORD
- LEAD SYNTHESIS
- DECISION
- NEXT OBSERVATION

Raw External outputs MUST NOT be silently edited.

Errors, contamination, contradictions and deviations
are preserved and classified in the Lead synthesis.

## 3.1 Historical: recovering lost raw output

Applies to Runs 001–002 (persistent External era).

In clean-chat mode (current): a lost response cannot
be recovered from a persistent chat. If not captured
at the run moment — the run records UNKNOWN.

Lead reconstruction is never used as a substitute
for raw or archived output.

## 4. Evidence States

- FACT — directly established.
- OBSERVATION — directly observed but not necessarily
  independently established.
- HYPOTHESIS — proposed explanation or research
  proposition.
- UNKNOWN — unresolved.

No automatic transition is allowed:

Observation -> Fact
Hypothesis -> Fact
Unknown -> Assumption

## 5. External Independence

External nodes remain independent during their
individual runs unless the Lead explicitly initiates
an interaction phase.

In clean-chat mode, independence is structural:
each run is a new chat, no other External sees it.

External outputs must not be treated as a single
blended source.

## 6. Run Naming

Field runs use sequential identifiers:

001, 002, 003, ...

A run may contain multiple External responses.

External identification in clean chats:

    Run <N>, <Model>, MS1

Example: Run 034, Grok 4.5, MS1.
Example: Run 036, GPT-6, MS1.

MS resets to MS1 in each clean chat. The Run number
plus model identifies the response.

Lead chat numbering:
- Admin: ADM-MS<N>
- Archiver: ARC-MS<N>

## 7. Git Rule

After every completed run:

1. Admin produces content (RUN.md, SYNTHESIS.md,
   raw, decision, next observation).
2. Archiver places files in repo.
3. Archiver updates changelog and handoff-current.
4. Archiver commits.
5. Archiver pushes to origin/main.
6. Archiver verifies local HEAD, remote HEAD,
   clean working tree.

Git is the persistent external memory of Envoy.

## 8. Version status

VERSION: v0.3
STATUS: PROVISIONAL
SUPERSEDES: FIELD-LOG-v0.2
