# HANDOFF CURRENT — ENVOY

**Дата:** 2026-12-18
**Статус:** актуальный
**Основание:** handoff-protocol LAB (адаптируется)

Снимок текущего состояния Envoy. Передаётся новому
ведущему при смене чата.

## ROLE STATE (since 2026-12-15)

    LEAD: split into two chats
      Admin    — operational (R&D, commands, external prompts,
                 content: RUN.md, SYNTHESIS.md, interpretation)
      Archiver — documentation (repo, changelog, handoff-current,
                 raw archive, structure checks)
    Admin chat:    active (ADM-MS<N>)
    Archiver chat: active (ARC-MS<N>, aistudio.google.com)
    Pre-split Lead chat: closed at window limit
    Cross-reference: ADM-MS<N> / ARC-MS<N>
    See docs/ROLES-v0.3.md §16, meta/ARCHIVER-ROLE.md

## CURRENT STATE

    HEAD: 32a7c27 (main = origin/main)
      Порядок: сначала коммит содержательных изменений, затем отдельный
      коммит обновления этого файла с указанием SHA первого. Значение
      HEAD здесь всегда соответствует реально существующему коммиту.
      Расхождение с текущим HEAD допустимо и означает, что после записи
      были новые коммиты — сверять по handoff-package §Шаг 2.
    ACTIVE PHASE: field-selection
    STATUS: open (Run 029 & Run 040 IN PROGRESS)
    LAST COMPLETED: Run 043 (profile coherence audit, single External); last closed field cycle: Run 028 (Kleros CLOSED, monitoring scheduled)
    IN PROGRESS: Run 029 (field selection; C1 complete,
      C2 partial; synthesis pending)
    IN PROGRESS: Run 040 (UK FTS prospective T0->T1; T0 locked
      2026-12-16, 3 external audits archived in
      field/040-uk-procurement-t0/, T1 scheduled 2027-01-30)
    CLOSED: Run 030 (domain grey zone map, 13 activities)
    CLOSED: Run 031 (darknet adjacency — no separate domain field)
    CLOSED: Run 032 (intermediary nodes — no single node sees all flows)
    CLOSED: Run 034 (multi-run pilot — fragment synthesis confirmed,
      economic layer closed, Lead errors caught)
    CLOSED: Run 035 (domain field closure — economics not accessible)
    CLOSED: Run 036 (sources for public-economics fields, 5 runs)
    CLOSED: Run 037 (sellers of analytics — all fields occupied)
    CLOSED: Run 038 (consequence assessment — all fields pass with scoping)
    CLOSED: Run 039 (investigation workability — procurement HIGH, others MEDIUM)
    CLOSED: Run 041 (repository & onboarding audit — 3/3 BLOCKED, objective per DDA-v0.2 §4)
    CLOSED: Run 042 (unmonetized source scan — negative, source-level axis closed)
    CLOSED: Run 043 (profile coherence audit — single External, scope deviation recorded)
    WORKING HYPOTHESES:
      - On-chain sensor V2 рабочий из nova (Runs 005-020).
      - 300 disputes через DisputeResolver.
      - Court 34: parent 33 → 1, верхний court.
      - Weak H1 (SUPPORTED): policyURI шаблоны
        переиспользуются между courts 29, 32, 34.
      - Strong H1 (REFUTED, Run 020): нет EOA,
        работающего во всех трёх courts.
      - Минимум две независимые программы:
        0xd0d5fad9 (courts 29+32),
        0xe66f7f8a (court 34).
    KNOWN UNKNOWNs:
      - Идентичность 0xe66f7f8a (доминирующий, критично).
      - Идентичность 0x6687c671 (21 dispute, все unique).
      - Что такое Qmassb4g (16 disputes).
      - Что за 72 OTHER у 0xe66f7f8a.
      - Off-chain идентичность 0xd0d5fad9.
      - Другие arbitrable-контракты на Arbitrum V2.
      - Триггеры двух burst-периодов (2025-05, 2026-08/09).
      - Связь с Milei/Sociedades Automatizadas.
      - Расхождение MS-нумерации Grok: baseline MS5
        в чате vs grok-MS4.md в репо. Причина UNKNOWN.
      - Phase 4 (filter assessment) не оформлена.
      - docs/ROLES-v0.3.md §16 — STATUS: PROVISIONAL.
      - field/021* и field/036* не коммитились в git history (UNKNOWN: 021 не в репо; 036 — 5 raw in chat).
      - Run 041: полные raw внешних не в репо (выдержки в EXTRACTS.md); при утрате чатов невосстановимы.
      - Run 042: полные raw внешних не в репо (выдержки в EXTRACTS.md); при утрате чатов невосстановимы.
      - Ось поиска незанятых источников закрыта; третья ось не сформулирована.
      - Run 043: полный raw внешнего не в репо (выдержки в EXTRACTS.md).
    PENDING DECISION:
      - Run 039: решение Architect — идти в госзакупки
        (единственное поле с Workability HIGH) ИЛИ
        делать demand assessment (buyer/niche не
        проверены ни одним фильтром).
      - Kleros revisit: 2027-02 / 2027-05.
      - Run 041 SYNTHESIS §8: пункты 1-6 (группа А) исполнены 2026-12-18.
        Открыты пункты 7-10 (группа Б): статус Run 029 и одновременные
        IN PROGRESS; пороги ресурсной цели DDA §4/§9; обоснование Run 040
        против ресурсной цели и судьба T1; RN-002 по ссылке DDA §9
        в Runs 028/035. Admin готовит предложения, решение Architect.
      - Run 042 SYNTHESIS §7: обе испробованные оси поиска закрыты
        (незанятый источник, отсутствующий тип продукта). Требуется решение
        Architect о направлении дальнейшего поиска.
      - Ресурсный вопрос открыт: две оси поиска ниши закрыты (Runs 037, 042),
        третья не сформулирована. Run 043 его не адресует.
    LAST RESPONSE NUMBER: MS453 — pre-split Lead chat, CLOSED.
      Историческая запись, НЕ точка старта. Каждый новый чат начинает
      собственный счётчик с 1: Admin — ADM-MS1, Archiver — ARC-MS1
      (ROLES-v0.3 §16.4). Продолжать с MS454 запрещено.

## Repository

- Envoy: 32a7c27 (main = origin/main)
- LAB (external source, метод координации):
  3abc90b (main-working)

## Run history

- 001 — Kleros field selection — CLOSED — только RUN.md
- 002 — Kleros reconnaissance — CLOSED — только RUN.md
- 003 — Baseline sensor — CLOSED — RUN + SYNTHESIS + RAW + 3 External
- 004 — On-chain sensor — CLOSED — RUN + SYNTHESIS + RAW + 3 External
- 005 — On-chain verification (local nova) — CLOSED — RUN + SYNTHESIS + COMMANDS — GREEN
- 006 — Corpus expansion — CLOSED — RUN + SYNTHESIS + COMMANDS + DISPUTES — 178 disputes — GREEN
- 007 — Arbitrable probe — CLOSED — RUN + SYNTHESIS + COMMANDS — single arbitrable in range
- 008 — Range probe — CLOSED — RUN + SYNTHESIS + COMMANDS + DISPUTES — 296 disputes, IDs 0..295
- 009 — Full corpus — CLOSED — RUN + SYNTHESIS + COMMANDS + DISPUTES — ID->block map, start block 274 289 504
- 010 — Descriptive summary — CLOSED — RUN + SYNTHESIS + COMMANDS — span ~697 days, 0.42/day
- 011 — Arbitrable identity — CLOSED — RUN + SYNTHESIS + COMMANDS + COURTS — DisputeResolver, 7 courts
- 012 — Court x time — CLOSED — RUN + SYNTHESIS — three product waves, court 34 spike
- 013 — Court 34 identity — CLOSED — RUN + SYNTHESIS + SAMPLES — general-purpose court
- 014 — Court 34 MetaEvidence — CLOSED — RUN + SYNTHESIS — 46 policyURIs, 2 dominant consumer templates (revision notice)
- 015 — External review — CLOSED — RUN + SYNTHESIS + REQUEST + RAW (3 responses) — court 34 label revised
- 016 — Court 34 structure — CLOSED — RUN + SYNTHESIS — parent 33, top court, all 300 resolved
- 017 — Filter assessment — CLOSED — RUN + SYNTHESIS — filter retained, A1-A3 candidates
- 018 — Consumer wave hypothesis — CLOSED — RUN + SYNTHESIS + raw — H1 supported (revision notice)
- 019 — External review of H1 — CLOSED — RUN + SYNTHESIS + REQUEST + RAW (3 responses) — H1 downgraded to weak
- 020 — Operator extraction — CLOSED — RUN + SYNTHESIS + raw — strong H1 refuted, two programs
- 021 — External review of direction — CLOSED — UNKNOWN (not in repo / never committed)
- 022 — Verify external claims — CLOSED — RUN + SYNTHESIS + SOURCES + lemon-policy.pdf — 6/6 verified, Lemon confirmed
- 023 — Second policy URI — CLOSED — RUN + SYNTHESIS + general-consumer-policy.pdf — generic consumer policy, not Lemon
- 024 — not a closed Run (discussion only)
- 025 — Operator × template mapping — CLOSED — RUN + SYNTHESIS + raw — 342 disputes, 11 senders, 51% retail
- 026 — Temporal dynamics — CLOSED — RUN + SYNTHESIS + COMMANDS — burst-driven, single-operator campaign
- 027 — External search 0xe66f7f8a — CLOSED — RUN + SYNTHESIS + COMMANDS — UNKNOWN (negative result)
- 028 — Kleros field closure — CLOSED — RUN + SYNTHESIS + REVISIT-PLAN — field closed, monitoring
- 029 — Field selection — IN PROGRESS — RUN + C1 + C2 + LESSONS + CANDIDATE-NOTE — C1 complete, C2 partial
- 030 — Domain grey zone — CLOSED — RUN + ACTIVITY-MAP + VERIFICATION — 13 activities, 6/6 verified
- 031 — Darknet adjacency — CLOSED — RUN + SOURCES — no separate field, criminal segment
- 032 — Intermediary nodes — CLOSED — RUN + NODES + VERIFICATION — 16 nodes, no single view
- 033 — single domain pilot, not archived (Architect decision)
- 034 — Multi-run pilot — CLOSED — RUN + SYNTHESIS + VERIFICATION — 2 domains, 3 envs, Lead errors caught
- 035 — Domain field closure — CLOSED — RUN — economics not accessible
- 036 — Sources for public-economics fields — CLOSED — 5 raw in chat (no folder in repo / not committed) — OCP, TED/CPV, CMS as core
- 037 — Sellers of analytics — CLOSED — RUN + SYNTHESIS — all fields occupied
- 038 — Consequence assessment — CLOSED — RUN + SYNTHESIS — all fields pass with scoping
- 039 — Investigation workability — CLOSED — RUN + SYNTHESIS — procurement HIGH, first discrimination
- 040 — UK FTS prospective T0->T1 — OPEN (T0 locked 2026-12-16) — RUN + SYNTHESIS + t0-snapshot.json + 3 External (Grok 4.5, Namazu, GPT-6) — T1 scheduled 2027-01-30
- 041 — Repository & onboarding audit — CLOSED — REQUEST + RUN + EXTRACTS + SYNTHESIS + 3 External (raw not committed, Architect decision 2026-12-18)
- 042 — Unmonetized source scan — CLOSED (negative) — REQUEST + RUN + EXTRACTS + SYNTHESIS + 3 External (raw not committed, Architect decision)
- 043 — Profile coherence & onboarding audit — CLOSED — REQUEST + RUN + EXTRACTS + 1 External (GPT-6; raw not committed; scope deviation recorded)

## Documentation

- docs/: DDA-v0.1 (superseded), DDA-v0.2, FIELD-SELECTION-v0.1 (superseded),
  FIELD-SELECTION-v0.2,
  ROLES-v0.1 (superseded), ROLES-v0.2 (superseded),
  ROLES-v0.3, ROADMAP-v0.1 (superseded), ROADMAP-v0.2,
  EXTERNAL-BOOTSTRAP-v0.1 (superseded),
  EXTERNAL-BOOTSTRAP-v0.2 (superseded),
  EXTERNAL-BOOTSTRAP-v0.3 (superseded),
  EXTERNAL-BOOTSTRAP-v0.4,
  EXTERNALS-v0.1 (superseded), EXTERNALS-v0.2 (superseded),
  EXTERNALS-v0.3 (superseded),
  EXTERNALS-v0.4,
  FIELD-LOG-v0.1 (superseded), FIELD-LOG-v0.2 (superseded),
  FIELD-LOG-v0.3,
  KLEROS-CONTEXT-v0.1 (superseded),
  KLEROS-CONTEXT-v0.2 (working context),
  KLEROS-FIGURES-v0.1 (figures registry)
- meta/: handoff-current.md, handoff-package.md,
  operator-preferences.md, handoff-protocol.md,
  changelog.md, ARCHIVER-ROLE.md, REVISION-NOTICES.md
- field/: Runs 001..043 (см. Run history; последний — 043-profile-coherence-audit/)

## Роли

- Architect: shaen (Оператор)
- Lead: Admin (операционный) + Archiver (документация) — docs/ROLES-v0.3.md §16
- External: GPT-6, Grok 4.5, Namazu (= Sakana AI)

## Что не сделано

- Новое поле не выбрано (Run 029).
- 0xe66f7f8a не идентифицирован (Kleros, UNKNOWN).
- field/003 — расхождение MS-нумерации Grok
  зафиксировано, но причина UNKNOWN.

## Где смотреть

- docs/DDA-v0.2.md — метод
- docs/FIELD-LOG-v0.3.md — правила ведения Run
- docs/ROADMAP-v0.2.md — рабочий roadmap
- docs/ROLES-v0.3.md — роли
- docs/EXTERNALS-v0.4.md — конфигурация внешних
- docs/EXTERNAL-BOOTSTRAP-v0.4.md — шаблон промпта External
- docs/FIELD-SELECTION-v0.2.md — фильтр выбора поля
- meta/ARCHIVER-ROLE.md — роль и процедура Archiver
- meta/handoff-package.md — краткая инструкция для чистого чата
- meta/handoff-protocol.md — протокол передачи ведущего
- meta/operator-preferences.md — правила работы с Оператором
- meta/changelog.md — история версий
- field/ — прогоны
- LAB (/home/shaen/nova-cortex-lab) — источник метода координации
