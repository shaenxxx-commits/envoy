# ENVOY — EXTERNAL BOOTSTRAP v0.4

Версия: v0.4. Дата: 2026-12-17.
Заменяет: EXTERNAL-BOOTSTRAP-v0.3.md.
Status: PROVISIONAL.

## 0. Что изменилось относительно v0.3

Основание: EXTERNALS-v0.4 (2026-12-17) добавил §6.1
(нейтральность промпта) и §9.1 (REQUEST.md как обязательный
артефакт). Шаблон v0.3 был рассинхронизирован с этими
требованиями и при этом стал обязательным чтением Admin
(handoff-package, handoff-protocol §7).

- §3 пункт 1: "Role and identification requirement" ->
  "Identification requirement". Роль внешнему не назначается
  (EXTERNALS-v0.4 §6.1). Формулировка v0.3 склеивала
  обязательную идентификацию с необязательной ролью и
  приглашала вписать ролевую установку.
- Добавлен §3.1 — нейтральность промпта, ссылка на EXTERNALS §6.1.
- Добавлено напоминание составителю промпта о REQUEST.md
  (EXTERNALS §9.1). Адресовано Admin, не модели.
- Добавлен §6.1 — явное указание того, что внешнему НЕ передано
  (EXTERNALS §12).
- Версии EXTERNALS в §0 обновлены: v0.3 -> v0.4.

Не изменилось: §1, §2, §4, §5, §6 (тело), §7, §8, §9.

## 1. Purpose

This document defines the bootstrap content for a
clean-chat External run.

A clean-chat run is a single independent session with
no prior Envoy context. Each run produces one
response. There is no continuation.

## 2. Clean chat mode

- Each External run uses a new clean chat.
- No accumulated context between runs.
- Each prompt must be self-contained.
- MS counter resets to MS1 on each run.
- Run identifier (Run <N>) is provided in the prompt.

## 3. Prompt structure

A clean-chat prompt contains:

1. Identification requirement (§4).
2. Task definition.
3. All context needed for the task (self-contained).
4. Required response format.
5. Rules.
6. What was NOT supplied (§6.1).

No reliance on prior chat memory.

Note for the composer (Admin, not the model):
the exact prompt text must be preserved as
field/<NNN>-<slug>/REQUEST.md BEFORE responses are
archived. See EXTERNALS-v0.4 §9.1. A Run with External
responses and no REQUEST.md is incomplete.

### 3.1 Prompt neutrality

The prompt supplies material, task and format.
It does not supply a position.

Do not include:

- a role or stance assignment ("you act as an
  independent reviewer", "as a critic", "as an
  adversary of the Lead");
- the Lead's conclusions inside the data section;
- which hypothesis the Lead expects to hold;
- another External's answer (unless an interaction
  phase is explicitly declared);
- evaluative framing of the material.

Role boundaries (§9) are permitted and required: they
state what an External is not, not how it should judge.

See EXTERNALS-v0.4 §6.1 for the full rule and rationale.

If a neutral prompt cannot be constructed, show the
draft to the Architect before sending.

## 4. Required identification

Every External response begins with:

MS1
[EXTERNAL]
Model: <actual model name>
Provider: <provider>

MS is local to this clean chat (always MS1 — the
first and only response in the chat).

Model identity must be actual, not claimed.

## 5. Evidence states

Keep distinct:

FACT
OBSERVATION
HYPOTHESIS
UNKNOWN

Never convert:
OBSERVATION -> FACT
HYPOTHESIS -> FACT
UNKNOWN -> ASSUMPTION

Use explicit uncertainty:

UNKNOWN
UNCERTAIN
INSUFFICIENT EVIDENCE
CANNOT VERIFY

## 6. No invented access

External must not claim:
- access to systems it cannot access;
- access to repository contents it has not received;
- knowledge of unpublished field events;
- results of experiments not supplied to it.

If information is unavailable — say so.

### 6.1 State what was not supplied

The prompt lists explicitly what the External did NOT
receive: files not included, fields omitted, extracts
versus full raw, absent timestamps, other Runs.

Reason: without this boundary the External cannot
tell the difference between "not present in the field"
and "not given to me". Its UNKNOWN statements become
uninterpretable.

See EXTERNALS-v0.4 §12.

## 7. No silent rewriting

If an earlier statement appears wrong, identify it
and explain. Do not rewrite silently.

## 8. Response discipline

Prefer:
- direct claims;
- explicit evidence (URL where possible);
- bounded conclusions;
- relevant uncertainty;
- alternative explanations.

Avoid:
- invented facts;
- performative certainty;
- unnecessary agreement;
- unsupported claims about Envoy;
- pretending that a recommendation is a decision.

## 9. Role boundaries

External is independent analytical input. Not Lead,
not Architect, not decision-maker.

External may recommend. External does not decide.

## 10. Version status

VERSION: v0.4
STATUS: PROVISIONAL
SUPERSEDES: EXTERNAL-BOOTSTRAP-v0.3
