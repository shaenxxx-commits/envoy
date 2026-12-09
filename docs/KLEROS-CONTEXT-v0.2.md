# Kleros V2 — рабочий контекст

**Версия:** v0.2
**Дата:** 2026-11-14
**Статус:** WORKING CONTEXT — смешанный слой
**Заменяет:** KLEROS-CONTEXT-v0.1.md
**Назначение:** актуальное состояние знания о поле
Kleros V2 на момент закрытия поля (Run 028).

**Предупреждение:** документ содержит слои разной
достоверности. Каждый блок помечен. Смешивать
нельзя. При цитировании — указывать слой.

---

## Слой 1 — НАБЛЮДЕНО (FACT)

Уровень: подтверждено прямыми RPC-запросами с nova
(если не указано иное) или прямыми первичными
источниками (URL/PDF).

### 1.1 Канал

- Единственный arbitrable:
  0xb5526d022962a1fff6ed32c93e8b714c901f4323
  = DisputeResolver (Kleros).
- Сеть: Arbitrum One (chain 42161).
- Период: 2024-11-14 -> 2026-11-14 (24 месяца).

### 1.2 Объём и структура

- **342 disputes**, IDs 0..341, без пропусков.
- Все resolved (period=execution, ruled=true).
- 7 courts: 1 (General), 3 (Non-Technical),
  24 (Humanity), 29 (Consumo y Vecindad),
  31 (Automated Curation), 32 (Defensores del Cliente),
  34 (Agentic Commerce Court, официально).
- Court 34 — верхний (parent 33 -> 1).
- Courts 35+ не существуют.

### 1.3 Операторы (tx.from, EOA)

11 уникальных sender-адресов. Три слоя:

| Sender                          | Total | Роль       |
|---------------------------------|-------|------------|
| 0xe66f7f8a...b5c0a0c5ba225      | 143   | доминирующий |
| 0xd0d5fad9...0f570d0e            | 131   | второй      |
| 0x9e51bbd7...f192d30a            | 30    | средний     |
| 0x6687c671...71558dd6            | 21    | средний (новый в октябре) |
| 0xf1c7c037...a7670c59            | 6     | минорный    |
| 0xdde30f65, 0x40137872, 0x8d8501a6, 0x5ae31b43, 0x87770be0, 0x4b0a9983 | 1-4 каждый | минорные |

**Identity 0xe66f7f8a — UNKNOWN** после внешнего
поиска (Run 027, 7 запросов, 0 результатов).

### 1.4 Шаблоны (MetaEvidence policyURI)

Два доминирующих, оба верифицированы как PDF:

**QmbEs5Ae8Sh5W...**
- Title: "Política de Interpretación de Disputas Lemon"
- Lemon-specific consumer policy.
- 7 принципов аргентинского consumer protection,
  включая "in dubio pro consumidor".
- Использований: 95.
- PDF сохранён: field/022-verify-external-claims/lemon-policy.pdf

**QmUbgqKuUvfsnW...**
- Title: "Política General de Disputas de Consumo
  v2.1.0"
- Generic Argentine consumer policy, не Lemon.
- Ссылки: Ley de Defensa del Consumidor, prepaid
  medicine, credit card law.
- Использований: 74.
- PDF сохранён: field/023-second-policy-uri/general-consumer-policy.pdf

**OTHER:** 173 disputes (51% корпуса) используют
уникальные одноразовые шаблоны.

Оба крупных оператора используют оба доминирующих
шаблона параллельно (Run 025). Разделения
«оператор = шаблон» нет.

### 1.5 Temporal dynamics (Run 026)

Средняя: ~14 disputes/мес. Медиана: ~7.

Два burst-периода:
- **2025-05:** 28 disputes;
- **2026-08..09:** 46 + 96 disputes (пик).

Пост-пиковый спад:
- 2026-10: 40;
- 2026-11: 13 за 9 дней.

Последние 3 месяца доминирует один оператор
(0xe66f7f8a: 84 → 35 → 12). Второй падает
(0xd0d5fad9: 9 → 3 → 1).

### 1.6 Верифицированные внешние источники (Run 022)

6 из 6 priority 1-2 URL подтверждены (HTTP 200,
содержание совпадает):

1. **Lemon blog:** lemon.me/blog/alianza-kleros-justicia-descentralizada
   Title: "Lemon descentraliza la justicia en materia
   de consumo a través de Kleros". Дата запуска:
   12 июня 2024.

2. **Kleros changelog 2026-08-17:**
   docs.kleros.io/changelog/2026-08-17.
   "New Commerce and Agentic Commerce courts on
   Kleros V2".

3. **GitHub PR #2189:**
   github.com/kleros/kleros-v2/pull/2189.
   Title: "New dispute kit gated for Argentinian
   consumer protection lawyers". Merged 2025-10-27.
   Author: jaybuidl.

4. **Mendoza judicial paper (PDF, 3.2 MB):**
   cdn.kleros.link/ipfs/QmUXRov3EQU5PYPZ2p6eP2fFiKCCsgmDnG5McQKYhYRXV4
   Существует; содержание не извлечено.

5. **Poder Judicial Mendoza:**
   jusmendoza.gob.ar/...experiencia-kleros...
   Federico Ast at Merge Buenos Aires.

6. **Derecho en Zapatillas:**
   derechoenzapatillas.com/2025/kleros-y-el-futuro-del-defensor-del-cliente-en-argentina/
   Resolución Nº 893/2025, published 19 August 2025.

### 1.7 Context (verified, aggregated from sources)

- Lemon user base: 5.5M (August 2026), up from 2.5M
  (June 2024).
- Resolución 893/2025 — regulatory basis: Kleros
  rulings binding when consumer accepts.
- Mendoza pilot: Acordada n°31.624, мирового суда
  департамента Lavalle, с августа 2024.

---

## Слой 2 — ОТ ВНЕШНИХ (External-level, НЕ проверено)

Осталось после Run 022:

**Federico Ast о Milei:**
- Публично поддерживает курс Milei.
- Цитата: «Многие идеи Милея — это идеи, о которых
  я говорил давно».
- Источник не проверен прямым fetch.

**План «Sociedades Automatizadas»:**
- Администрация Milei продвигает законопроект о
  легализации ИИ-агентов и автоматизированных
  компаний.
- Прямой связи с Kleros не найдено.

**Borja Martel Seward → Roxom Global:**
- Co-founder Lemon, отошёл от операционного
  управления.
- Не проверено, связано ли это с Kleros.

---

## Слой 3 — ГИПОТЕЗЫ (обновлено)

### H1 — REFUTED

«Три волны (courts 29, 32, 34) = одна мигрирующая
программа». Run 020: нет EOA, работающего во всех
трёх courts. Weak H1 (шаблоны переиспользуются)
подтверждена, strong H1 (одна программа) опровергнута.

### H2 — SUPPORTED (FACT-level)

«Поле Envoy — это Kleros Enterprise + Argentina
consumer protection». Подтверждено:
- Lemon PDF (Run 022);
- 6/6 verified sources;
- Run 012 court distribution + Run 026 temporal.

### H3 — UNKNOWN

«Agentic Commerce Court — отдельный слой, не связанный
с нашим корпусом».
- Court 34 официально Agentic (changelog 2026-08-17),
  но заполнен consumer disputes (Run 014: 46 policyURI,
  61% на 2 шаблонах).
- Где идёт Agentic-активность (если идёт) — UNKNOWN.

### H4 — UNKNOWN

«Мендоса-пилот и Lemon-интеграция — часть одной
государственной программы». Косвенно согласуется
(регуляторный контекст), прямых подтверждений нет.

### H5 — NEW (Run 023)

«Существует автор/мейнтейнер generic template
v2.1.0, не Lemon». Основание: версия документа
(v2.1.0), прямые ссылки на аргентинское право.
Кто именно — UNKNOWN.

---

## Слой 4 — ЧТО ОСТАЛОСЬ ПРОВЕРИТЬ

**Для возможного revisit Kleros (2027-02):**
- Идентичность 0xe66f7f8a (funding analysis, если
  решим).
- Триггеры двух burst-периодов (2025-05, 2026-08/09).
- Автор generic template v2.1.0.
- Прямые связи Ast ↔ федеральное правительство.

**Перед выбором нового поля (Run 029):**
- См. обновлённые критерии field selection с
  уроками Kleros (тренд, концентрация, объём,
  публичность операторов, инфраструктура).

---

## Слой 5 — UNKNOWN (итоговый)

- Идентичность 0xe66f7f8a.
- Что такое Qmassb4g (16 disputes, третий шаблон).
- Что за 72 OTHER-шаблона у 0xe66f7f8a.
- Есть ли другие arbitrable-контракты на Arbitrum V2.
- Есть ли активность в других сетях (Ethereum, Gnosis).
- Существует ли Agentic-активность где-либо.
- Связь Ast с федеральным правительством Milei.

---

## Слой 6 — СТАТУС ПОЛЯ

**STATUS: CLOSED as active resource search.**
**STATUS: OPEN as monitored field.**

Основание: Run 028 (Field Closure).

**Почему weak for resources:**
- объём мал (~0.5 disputes/день, juror fee ~$0.60);
- концентрация (80% от 1–2 операторов);
- тренд вниз после пика сентября 2026;
- география — регулируемая ниша Argentina consumer;
- инфраструктура Kleros Enterprise закрытая.

**Почему стоит мониторить:**
- Mendoza — первый в мире пилот блокчейн-арбитража
  в госсистеме;
- Lemon user growth (2.5M → 5.5M);
- Resolución 893/2025 — регуляторная основа;
- 0xe66f7f8a — если окажется независимым
  оператором, есть второй клиент.

**Revisit plan:** field/028-kleros-field-closure/REVISIT-PLAN.md
- Scheduled: 2027-02, 2027-05 (если нет триггеров).
- Trigger conditions: >500 disputes, new operator
  >50, new Enterprise partner, regulatory change.

**Baseline на 2026-11-14:**
- 342 disputes.
- 11 senders.
- 0xe66f7f8a: 143.
- 0xd0d5fad9: 131.
- Lemon template: 95.
- Generic template: 74.
- Unique templates: 173.
- Monthly average: ~14.
- Peak month: 2026-09 (96).

---

## Статус документа

Смешанный слой. Не для цитирования без указания
уровня. Обновляется при revisit Kleros (2027-02)
или при значимых изменениях поля.

VERSION: v0.2
STATUS: WORKING CONTEXT
SUPERSEDES: v0.1
