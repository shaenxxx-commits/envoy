# CHANGELOG — ENVOY

История версий документов Envoy и meta-слоя.
Один документ = один раздел. Каждая запись фиксирует:
версию, дату, что изменилось, что не изменилось,
основание.

Формат: version — date — change — basis.

## docs/DDA-v0.1.md

- v0.1 — 2026-10-06 — создан — базовый метод.

## docs/ROLES-v0.1.md

- v0.1 — 2026-10-06 — создан — разделение ролей.
  STATUS: PROVISIONAL (не обновлён после выбора поля).

## docs/ROADMAP-v0.1.md

- v0.1 — 2026-10-06 — создан — рабочий roadmap.
  STATUS: PROVISIONAL.

## docs/FIELD-SELECTION-v0.1.md

- v0.1 — 2026-10-06 — создан — фильтр выбора поля.
  STATUS: PROVISIONAL.

## docs/EXTERNALS-v0.1.md

- v0.1 — 2026-10-06 — создан — конфигурация внешних.

## docs/EXTERNALS-v0.2.md

- v0.2 — 2026-10-09 — состав внешних зафиксирован
  по факту (Kimi K2 Thinking, Grok 4.5, Namazu = Sakana AI);
  MS<number> вынесен как общее правило; добавлен §4.1
  Persistent chat as historical carrier.
  Заменяет v0.1.
- v0.2 rev — 2026-10-11 — уточнения по замечаниям
  внешних (Kimi MS7, Namazu MS7, Grok MS6):
  бинарная граница archived-external;
  numbering локальный, не глобальный;
  aggregation rule с префиксом узла.
  Основание: внешняя ревизия работы ведущего.

## docs/EXTERNAL-BOOTSTRAP-v0.1.md

- v0.1 — 2026-10-06 — создан — bootstrap для внешних.

## docs/EXTERNAL-BOOTSTRAP-v0.2.md

- v0.2 — 2026-10-06 — рабочий язык (русский),
  обязательная MS-нумерация, требование читать
  репозиторий перед bootstrap-ack.
  Заменяет v0.1.

## docs/FIELD-LOG-v0.1.md

- v0.1 — 2026-10-06 — создан — правила ведения Run.

## docs/FIELD-LOG-v0.2.md

- v0.2 — 2026-10-11 — введён слой провенанса
  archived-external (§3, §3.1); Run Structure
  допускает archived-external вместо утраченного
  raw; правило восстановления сырья: archived-external
  допустим, reconstruction недопустим, UNKNOWN — валиден;
  MS<number> local, префикс узла при агрегации.
  Заменяет v0.1.
  Основание: восстановление сырья 001/002 через
  persistent-чаты внешних.

## meta/handoff-current.md

- v0.1 — 2026-10-09 — создан — снимок состояния
  Envoy. Первый meta-документ.

## meta/operator-preferences.md

- v0.1 — 2026-10-09 — создан — правила работы
  с Оператором (адаптировано из LAB).

## meta/handoff-protocol.md

- v0.1 — 2026-10-11 — создан — протокол передачи
  роли ведущего (адаптировано из LAB v0.3).
  STATUS: PROVISIONAL.
  Основание: срыв ведущего без протокола;
  восстановление состояния по чату вместо
  первичного источника.

## field/001-kleros-field-selection/

- 2026-10-06 — RUN.md создан.
- 2026-10-11 — добавлены RAW-EXTERNALS.md,
  grok-MS2.md, kimi-MS2.md (archived-external).
  Namazu — UNKNOWN.
  Основание: закрытие долга по FIELD-LOG
  Run Structure.

## field/002-kleros-field-reconnaissance/

- 2026-10-06 — RUN.md создан.
- 2026-10-11 — добавлены RAW-EXTERNALS.md,
  grok-MS4.md, kimi-MS4.md (archived-external).
  Namazu — UNKNOWN.
  Основание: закрытие долга по FIELD-LOG
  Run Structure.

## field/003-kleros-baseline-sensor/

- 2026-10-06 — Run 003 закрыт.
  RUN.md, SYNTHESIS.md, RAW-EXTERNALS.md,
  kimi-MS5.md, namazu-MS5.md, grok-MS4.md.
  SENSOR STATUS: YELLOW.
  Замечание: в persistent-чате Grok тот же ответ
  именуется MS5, в репо — MS4. Расхождение
  зафиксировано как UNKNOWN, ретро-переименование
  не применялось.

## field/004-kleros-onchain-sensor/

- 2026-10-09 — Run 004 закрыт.
  RUN.md, SYNTHESIS.md, RAW-EXTERNALS.md,
  grok-MS5.md, namazu-MS6.md, kimi-MS6.md.
  SENSOR STATUS: YELLOW.

## field/005-kleros-onchain-verification/

- 2026-10-13 — Run 005 закрыт.
  RUN.md, SYNTHESIS.md, COMMANDS.md.
  SENSOR STATUS: GREEN.
  Первое успешное on-chain извлечение V2 disputes
  с локальной машины nova (6 событий DisputeCreation,
  IDs 290-295).
  Зафиксировано расхождение: Namazu (Run 004, MS6)
  сообщил topic0 0x62e78dda..., канонический
  локально вычисленный — 0x141dfc18....
  Значение Namazu помечено как непроверенное
  и не используется.
  Основание: Next Observation из Run 004.

## field/006-kleros-corpus-expansion/

- 2026-10-13 — Run 006 закрыт.
  RUN.md, SYNTHESIS.md, COMMANDS.md, DISPUTES.md.
  SENSOR STATUS: GREEN (extended corpus).
  Пагинированный eth_getLogs (10 чанков по 10M блоков).
  178 уникальных V2 disputes, IDs 118-295,
  блоки 431 728 818 .. 514 090 528.
  Все от одного arbitrable 0xb5526d...4323.
  Основание: Next Observation из Run 005
  (расширение выборки до >= 10).
  Открыто: существуют ли ids < 118; есть ли
  другие arbitrable помимо 0xb5526d...4323.

## field/007-kleros-arbitrable-probe/

- 2026-10-13 — Run 007 закрыт.
  RUN.md, SYNTHESIS.md, COMMANDS.md.
  Arbitrable probe: снят фильтр по arbitrable,
  перезапрошен topic0 DisputeCreation.
  Результат: те же 178 событий, тот же единственный
  arbitrable 0xb5526d...4323.
  Второй arbitrable в диапазоне 414M..514M не обнаружен.
  Основание: первый probe из Next Observation Run 006.
  Открыто: range probe ниже 414M (Run 008).

## field/008-kleros-range-probe/

- 2026-10-13 — Run 008 закрыт.
  RUN.md, SYNTHESIS.md, COMMANDS.md, DISPUTES.md.
  Range probe: обход вглубь от 414M до 164M.
  Результат: поле V2 картировано.
  Итого 296 disputes, IDs 0..295 без пропусков.
  Все от одного arbitrable 0xb5526d...4323.
  Ниже 214M (50M блоков) — 0 событий.
  Граница поля: между 214M и 254M.
  Основание: второй probe из Next Observation Run 006.
  Открыто: точный start block; блоки для IDs 0..117.

## field/009-kleros-full-corpus/

- 2026-10-13 — Run 009 закрыт.
  RUN.md, SYNTHESIS.md, COMMANDS.md, DISPUTES.md.
  Полное извлечение корпуса V2.
  296 disputes, IDs 0..295 без пропусков.
  Start block (id 0): 274 289 504.
  End block (id 295): 514 090 528.
  Один arbitrable 0xb5526d...4323.
  Основание: Next Observation Run 008.
  Открыто: descriptive summary корпуса.

## field/010-kleros-descriptive-summary/

- 2026-10-13 — Run 010 закрыт.
  RUN.md, SYNTHESIS.md, COMMANDS.md.
  Descriptive summary корпуса V2.
  Span: 2024-11-14 .. 2026-10-12 (~697 дней).
  Плотность: 0.42 disputes/день.
  Кластеров (блоков с >1 dispute): 11.
  48% всех disputes — в последних 20M блоков.
  Никакой интерпретации, только описание.
  Основание: Next Observation Run 009.
  Открыто: направление интерпретации (требует решения Architect).

## field/011-kleros-arbitrable-identity/

- 2026-10-13 — Run 011 закрыт.
  RUN.md, SYNTHESIS.md, COMMANDS.md, COURTS.md.
  Идентификация единственного arbitrable:
  0xb5526d...4323 = DisputeResolver (Kleros).
  ERC-792 Arbitrable, не токен, не прокси.
  Распределение по 7 courts (IDs 1, 3, 24, 29, 31, 32, 34).
  Court 34: 135 disputes, court 29: 87, court 32: 36.
  MetaEvidence — испаноязычный consumer шаблон.
  Основание: Next Observation Run 010.
  Открыто: categorized summary (court x time).

## field/012-kleros-court-time/

- 2026-10-13 — Run 012 закрыт.
  RUN.md, SYNTHESIS.md.
  Categorized summary: court x time для 296 disputes.
  Три волны продукта:
    2025 Q2-Q3 — court 29 (Consumo y Vecindad);
    2026 Q2    — court 32 (Defensores del Cliente);
    2026 Q3    — court 34 (129 disputes за квартал).
  Всплеск последних месяцев = court 34.
  Основание: Next Observation Run 011.
  Открыто: идентификация court 34 (Run 002 предполагал
  Agentic Commerce Court, не перепроверено).

## field/013-kleros-court34-identity/

- 2026-10-14 — Run 013 закрыт.
  RUN.md, SYNTHESIS.md, SAMPLES.md.
  Идентификация court 34.
  10 сэмплов MetaEvidence: heterogeneous disputes
  (Image Generation, Services, Oracle,
  prediction_market, Agentic Commerce x1).
  Court 34 = general-purpose court, не Agentic-specific.
  Расхождение с Run 002 (External claims): не подтверждено.
  Основание: Next Observation Run 012.
  Открыто: кто драйвит всплеск 2026-Q3 (общий шаблон?).

## field/014-kleros-court34-metaevidence/

- 2026-10-14 — Run 014 закрыт.
  RUN.md, SYNTHESIS.md.
  Полная классификация MetaEvidence 135 court-34 disputes.
  46 уникальных policyURI.
  Доминируют 2 испаноязычных consumer-шаблона: 83 из 135 (61%).
  Категория — пользовательский тег, не свойство суда.
  «Agentic Commerce»: 24 из 135 (18%), пересекается с consumer-шаблонами.
  Расхождение с Run 002 подтверждено: court 34 ≠ Agentic-specific.
  Основание: Next Observation Run 013.
  Открыто: направление интерпретации (требует решения Architect).

## field/015-external-review-runs-011-014/

- 2026-10-15 — Run 015 закрыт.
  RUN.md, SYNTHESIS.md, REQUEST.md, RAW-EXTERNALS.md,
  kimi-MS9.md, namazu-MS8.md, grok-MS8.md.
  Внешняя ревизия Runs 011-014.
  Консенсус всех трёх: сначала закрыть методологические
  долги (Phase 4, ROLES), потом интерпретация.
  Расхождение: Kimi и Namazu — court 34 не Agentic;
  Grok — court 34 официально Agentic Commerce Court
  (по Kleros docs), consumer-содержимое не опровергает.
  Вывод: пересмотр Run 013/014. Court 34 = официально
  Agentic Commerce Court + consumer-доминирующий корпус.
  Revision notices добавлены в Run 013 и 014 (не переписаны).
  Основание: принцип внешней независимой проверки.
  Открыто: Run 016 — структурные параметры court 34
  (parent, disputeKit, PolicyRegistry), проверка courts > 34,
  полнота корпуса ниже 164M.

## field/016-kleros-court34-structure/

- 2026-10-15 — Run 016 закрыт.
  RUN.md, SYNTHESIS.md.
  Структурные параметры court 34.
  Parent = 33, цепочка 34 → 33 → 1 (General Court).
  Courts 35-45 не существуют; court 34 — верхний.
  Все 300 disputes: period=4 (execution), ruled=true.
  Ruling: 138 accept, 137 reject, 18 refuse, 6 ruling=3, 1 ruling=4.
  Корпус вырос 296 → 300 за сессию.
  Основание: структурные пробелы из External review (Run 015).
  Открыто: PolicyRegistry URI court 34; disputeKitId per dispute.

## field/017-filter-assessment/

- 2026-10-15 — Run 017 закрыт.
  RUN.md, SYNTHESIS.md.
  Phase 4 — оценка фильтра выбора поля (FIELD-SELECTION v0.1).
  Первое применение на реальных Runs 001-016.
  Итог: фильтр сохранён.
  Кандидаты на ревизию (не внесены):
    A1 — observation cost / operator cost;
    A2 — Existing Synthesis per-dimension;
    A3 — обязательная проверка Resource Fit в field cycle.
  Основание: ROADMAP Phase 4, FIELD-SELECTION §8.
  Ревизия v0.2 отложена до второго применения.

## docs/ROLES-v0.2.md

- v0.2 — 2026-10-15 — статус PROVISIONAL снят
  (первый field cycle завершён, Runs 001-017).
  Добавлен §14 (наблюдения по фактическому
  исполнению ролей в первом цикле).
  Добавлена ссылка на meta/handoff-protocol.md (§13).
  Заменяет ROLES-v0.1.
  Основание: ROADMAP Phase 4 завершена (Run 017),
  роли прошли проверку.
  Открыто: interaction phase (§7) не использовалась;
  поведение ролей при field stop не проверено.

## field/018-kleros-consumer-wave-hypothesis/

- 2026-10-15 — Run 018 закрыт.
  RUN.md, SYNTHESIS.md, raw-policy-uris.json.
  Гипотеза H1 проверена: три волны (courts 29, 32, 34) —
  один consumer dispute program, мигрирующий между судами.
  H1 поддержана, H0 опровергнута.
  Пересечение policyURI:
    QmUbgqKuUvfsnW — все три суда;
    QmbEs5Ae8Sh5W — courts 29 и 34;
    Qmassb4gkqJ — courts 32 и 34.
  Основание: Next Observation из Run 017 (Research contour).
  Открыто: оператор программы; причина миграции.

## field/019-external-review-h1/

- 2026-10-15 — Run 019 закрыт.
  RUN.md, SYNTHESIS.md, REQUEST.md, RAW-EXTERNALS.md,
  kimi-MS10.md, namazu-MS9.md, grok-MS9.md.
  Внешняя ревизия Run 018 (H1).
  Все три внешних: H1 слишком сильная.
  Overlap policyURI доказывает reuse шаблонов,
  не единую программу.
  Альтернативы: template library, marketplace,
  fork, разные операторы с общим boilerplate.
  Решение: H1 понижена до слабой формы.
    Weak H1 (SUPPORTED): шаблоны переиспользуются.
    Strong H1 (NOT SUPPORTED): одна программа.
  Revision notice добавлена в Run 018 (не переписан).
  Следующий шаг: tx.from для courts 29/32/34.
  Основание: стандарт внешней независимой проверки.

## field/020-operator-extraction/

- 2026-10-15 — Run 020 закрыт.
  RUN.md, SYNTHESIS.md, raw-senders.json.
  tx.from для всех 262 disputes courts 29, 32, 34.
  Доминирующие операторы:
    courts 29 и 32 — 0xd0d5fad9... (86/87, 35/36);
    court 34     — 0xe66f7f8a... (106/139).
  Пересечение 29 ∩ 32 ∩ 34 = ПУСТО.
  Strong H1 опровергнута.
  Weak H1 (template reuse) подтверждена.
  Картина: минимум две независимые программы
  плюс минорные участники.
  Основание: рекомендация внешних (Run 019).
  Открыто: off-chain идентификация операторов
  либо переход к Resource Fit.

## docs/KLEROS-CONTEXT-v0.1.md

- v0.1 — 2026-10-15 — создан.
  Рабочий контекст о Kleros V2 на 2026-10-15.
  Смешанный слой с явным разделением уровней:
    Слой 1 — НАБЛЮДЕНО (FACT, on-chain, Envoy);
    Слой 2 — ОТ ВНЕШНИХ (External-level, не проверено);
    Слой 3 — ГИПОТЕЗЫ;
    Слой 4 — ЧТО ТРЕБУЕТ ПРОВЕРКИ (для Run 022);
    Слой 5 — UNKNOWN.
  Основание: накопление внешних claims (Run 021)
  + собственные on-chain наблюдения (Runs 005-020).
  Открыто: проверка приоритетных источников (Run 022).

## field/022-verify-external-claims/

- 2026-10-15 — Run 022 закрыт.
  RUN.md, SYNTHESIS.md, SOURCES.md, lemon-policy.pdf.
  Верификация внешних claims из Run 021.
  6 из 6 priority 1-2 URL подтверждены (HTTP 200).
  Дополнительно: доминирующий policyURI в court 34
  декодирован — PDF "Política de Interpretación de
  Disputas Lemon".
  Lemon integration переведена из External-level
  в FACT.
  H2 (field = Kleros Enterprise + Argentina consumer)
  поддержана.
  Основание: Run 021 (recommendation внешних).
  Открыто: второй policyURI; вопрос multiple operators.

## field/023-second-policy-uri/

- 2026-10-15 — Run 023 закрыт.
  RUN.md, SYNTHESIS.md, general-consumer-policy.pdf.
  Второй доминирующий policyURI court 34.
  Title: "Política General de Disputas de Consumo v2.1.0".
  Не Lemon-specific — общая аргентинская consumer policy.
  Ссылки: Ley de Defensa del Consumidor, prepaid medicine,
  credit card law.
  Вывод: поле шире одного Lemon — минимум два различных
  шаблона (Lemon-branded + generic).
  Основание: Run 022 (next observation).
  Открыто: автор general template; соотношение операторов.

## docs/KLEROS-FIGURES-v0.1.md

- v0.1 — 2026-10-15 — создан.
  Реестр фигурантов Kleros и связанных организаций.
  Открытая структура: Kleros как проект, партнёры,
  институциональные контакты, связи, открытый реестр.
  Lemon и Mendoza — первые записи, не единственные.
  Слои: FACT / HYPOTHESIS / UNKNOWN / LEAD POSITION.
  Основание: команда Architect + поиск.
  Открыто: полный состав команды Kleros,
  инициатор Kleros↔Lemon, прямые контакты Ast с
  федеральными чиновниками.

## field/025-operator-template-mapping/

- 2026-11-14 — Run 025 закрыт.
  RUN.md, SYNTHESIS.md, raw-mapping.json.
  Полная ре-экстракция корпуса после месячного перерыва.
  Корпус: 300 → 342 disputes (+14%).
  Unique senders: 5 → 11.
  Sender × policy matrix:
    - оба крупных оператора (0xe66f7f8a, 0xd0d5fad9)
      используют оба доминирующих шаблона параллельно;
    - новый средний оператор 0x6687c671 — 21 dispute,
      все unique templates;
    - розничный слой: 173 из 342 (51%) — уникальные
      одноразовые шаблоны (было 39% в Run 014).
  Вывод: гипотеза «разные операторы = разные шаблоны»
  опровергнута. Поле — трёхслойное (2 large + 3 medium
  + retail tail).
  Основание: Next Observation из Run 023 (operator-template
  mapping).
  Открыто: идентичность 0x6687c671; шаблон Qmassb4g;
  устойчивость розничного роста (Run 026 — temporal).

## field/026-temporal-dynamics/

- 2026-11-14 — Run 026 закрыт.
  RUN.md, SYNTHESIS.md, COMMANDS.md.
  Temporal dynamics: 342 disputes за 24 месяца.
  Средняя: ~14/мес. Медиана: ~7.
  Два burst-периода:
    2025-05: 28 (первый);
    2026-08..09: 46 + 96 (пик).
  Разбивка последних 3 мес по оператору:
    0xe66f7f8a — 84 (sep), 35 (oct), 12 (nov);
    0xd0d5fad9 — 9, 3, 1 (падает).
  Ретракция Run 025: розничный слой — исторический,
  не растёт. Рост идёт от одного оператора.
  Основание: Next Observation Run 025.
  Открыто: идентификация 0xe66f7f8a (Run 027,
  external search).

## field/027-external-search-e66f/

- 2026-11-14 — Run 027 закрыт.
  RUN.md, SYNTHESIS.md, COMMANDS.md.
  Внешний поиск идентификации 0xe66f7f8a.
  Результат: UNKNOWN. EOA не идентифицирован.
  7 поисковых запросов, все нулевые по адресу.
  Косвенно: Lemon Help Center подтверждает процесс
  "Reclamo vía Kleros"; Lemon вырос до 5.5M
  пользователей (август 2026).
  Негативный результат зафиксирован.
  Основание: Next Observation Run 026.
  Открыто: либо on-chain funding analysis 0xe66f7f8a,
  либо принять UNKNOWN и оценить поле как есть.

## field/028-kleros-field-closure/

- 2026-11-14 — Run 028 закрыт.
  RUN.md, SYNTHESIS.md, REVISIT-PLAN.md.
  Kleros V2 через DisputeResolver закрыт как активное
  ресурсное поле. Остаётся мониторинговым.
  Основание: 27 runs, поле мало, концентрировано,
  тренд вниз после пика сентября 2026.
  Weak for resources, но модельно ценно (Mendoza —
  первый пилот блокчейн-арбитража в госсистеме).
  Revisit: 2027-02 (3 мес), 2027-05 (6 мес) если нет
  триггеров. Baseline: 342 disputes, 11 senders.
  Следующее: Run 029 — field selection для нового поля
  (UDRP, domain disputes, new TLD).

## docs/KLEROS-CONTEXT-v0.2.md

- v0.2 — 2026-11-14 — обновлён после Run 028 (Field Closure).
  Слой 1 (FACT) расширен: 342 disputes, 11 senders,
  Lemon PDF + Generic PDF, 6/6 verified sources (Run 022),
  temporal dynamics (Run 026).
  Слой 2 (External) сокращён: остались Ast↔Milei,
  Sociedades Automatizadas, Borja→Roxom.
  Слой 3: H1 REFUTED, H2 SUPPORTED (FACT-level),
  H3/H4 UNKNOWN, H5 NEW.
  Слой 4: обновлён (остатки для revisit и для Run 029).
  Слой 5: обновлён.
  Слой 6 (новый): статус поля CLOSED / MONITORED,
  revisit plan, baseline на 2026-11-14.
  Заменяет v0.1.

## meta/handoff-package.md

- v0.1 — 2026-11-14 — создан.
  Краткая инструкция для чистого чата (любой модели),
  подхватывающего роль ведущего.
  Порядок чтения, процедура старта (5 шагов),
  формат работы, текущее состояние, антипаттерны,
  ключевые уроки из 28 Runs.
  Основание: подготовка к тесту GPT-6 на замену
  ведущего + самодостаточность репозитория.

## meta/handoff-package.md (rev 2026-12-09)

- v0.1 rev — 2026-12-09 — добавлен явный чек-лист
  верификации из 4 пунктов (HEAD, origin/main, дата,
  working tree). Основание: тест GPT-6 (MS1-MS2)
  показал, что кандидат читает и понимает, но не
  выполняет сравнение с handoff-current без явного
  чек-листа. Класс ошибок — «понимание без
  применения». Правка устраняет.

## meta/handoff-current.md (rev 2026-12-09)

- Обновлён под сегодняшнюю дату и HEAD 67e3001.
  Добавлено примечание о неизбежном отставании на
  1 коммит (документ обновляется перед коммитом).

## field/029-field-selection/

- 2026-12-09 — Run 029 IN PROGRESS (session paused).
  RUN.md, C1-UDRP.md, C2-DOMAIN.md, LESSONS.md,
  CANDIDATE-NOTE.md.
  Тест кандидата-ведущего (GPT-6) на field selection.
  C1 UDRP: reconnaissance complete, Research Fit
  высокий, Resource Fit предварительный 1/2.
  C2 domain-vне-UDRP: reconnaissance partial,
  класс полей, требует сужения.
  C4 Platform appeals: не начат.
  Синтез C1/C2: не сделан.
  External review: pending.
  LESSONS: 5 процедурных уроков (novelty≠volume,
  class vs field, manual vs bulk access, negative
  control, Lead test).
  Основание: Run 028 (Kleros closure).
  Открыто: сужение C2, синтез, external review,
  решение Architect.

## field/029-field-selection/C2-NARROWING.md

- 2026-12-09 — сужение C2 выполнено (сессия 1 GPT-6).
  Три системы:
    .UK DRS — процедурное отличие (Abusive Registration,
      встроенная медиация, апелляция);
    .BR SACI-Adm — организационное (3 провайдера,
      псевдонимизация, бразильское право);
    .eu ADR — наднациональное (24 языка, 2 провайдера,
      альтернативные критерии).
  .AU auDRP исключён: прямая адаптация UDRP, малая
  независимость от C1.
  UNKNOWN: 5 пунктов (годовая статистика 2025,
  статус CCBC, сводный архив .eu, сопоставимость
  единиц учёта, bulk-доступ).
  Основание: Next Observation из Run 029 (сессия
  остановлена на C2 partial).
  Открыто: оценка C2 по 7 gate'ам (шаг B), синтез
  C1 vs C2 (шаг C), external review.

## field/029-field-selection/C2-B1-UK.md

- 2026-12-12 — .UK DRS assessment (сессия 2 GPT-6).
  Gate scores: PUBLIC TRACE 2, CORPUS BOUNDARY 2,
  SOURCE ACCESS 2, EXISTING SYNTHESIS 1,
  UNRESOLVED STRUCTURAL QUESTION 1,
  ABILITY TO TEST 1, PRACTICAL VALUE 1.
  Research Fit: 9/12 (технически высокий,
  исследовательски ограниченный).
  Resource Fit: 1/2 (ниша не доказана).
  Критическая находка: Steelwise (4 июля 2026)
  опубликовал 7-частный анализ 5,525 решений .UK
  за 2001-2026. Покрывает исходы, концентрацию,
  динамику, структуру. Novelty .UK = низкая,
  по той же причине, что у UDRP.
  UNKNOWN: 7 пунктов (bulk, полнота, статистика
  после перехода, срок жизни архива, единый
  архив, воспроизводимость Steelwise, GDPR).
  Основание: шаг B1 Run 029.
  Открыто: B2 (.BR, .eu), синтез C1 vs C2,
  external review.

## field/030-domain-grey-zone/

- 2026-12-13 — Run 030 закрыт.
  RUN.md, ACTIVITY-MAP.md, VERIFICATION.md.
  Карта теневой деятельности в доменном поле (13 видов).
  Два слоя: криминальный (документированный масштаб:
  391k доменов/год abuse, 1.24M фишинг-атак/квартал)
  и серый (без масштаба: тайпсквоттинг, парковка,
  expired abuse, tasting, proxy, UDRP-манипуляции,
  settlement, RDNH, shill bidding, impersonation).
  Ключевая находка: прибыльные части — уже уголовные;
  собственно серые — без цифр.
  Верификация: 6/6 ключевых [ФАКТ] проверены,
  2 расхождения (смешение периодов, не фабрикация).
  Исправлено в ACTIVITY-MAP.
  Основание: запрос Architect (карта теневой стороны).
  Открыто: выбор направления (углубление в 2-3 вида,
  переход к легальным услугам, или карта посредников).

## field/031-darknet-domain-adjacency/

- 2026-12-13 — Run 031 закрыт.
  RUN.md, SOURCES.md.
  Проверка: есть ли в даркнете отдельный доменный кластер.
  Результат: нет. Tor использует .onion (криптографическая
  адресация, без реестра и продления).
  Вокруг даркнета — активность на обычных доменах:
  витрины (BreachForums на .st), портфельный подход
  (IEEE 2026), offshore/bulletproof хостинг,
  конфискации (Egypt.com / Abacus Market).
  Пересечение: 87% «даркнет-зеркал» — фишинг (Kaspersky
  2023-2024); domain fronting как маскировка.
  Вывод: не отдельное поле, а криминальный сегмент
  того же доменного контура (Run 030). Домены здесь —
  расходный материал, не актив перепродажи.
  Основание: запрос Architect (проверка даркнета).
  Открыто: Run 032 (карта посредников).

## field/032-intermediary-nodes/

- 2026-12-13 — Run 032 закрыт.
  RUN.md, INTERMEDIARY-NODES.md, VERIFICATION.md.
  Карта 16 узлов доменного контура (реестр, регистратор,
  реселлер, escrow, ICANN, маркетплейс, drop-catching,
  брокер, парковщик, рекламная сеть, эскроу, платёжный
  процессор, хостинг/DNS/CDN, провайдер споров, TMCH,
  threat intelligence).
  Гипотеза перед прогоном: есть узел, видящий все потоки.
  Результат: гипотеза ОПРОВЕРГНУТА. Нет узла, который
  одновременно видит регистрацию, все вторичные сделки,
  парковочную выручку, реальные платежи и материалы
  споров. Данные фрагментированы.
  3/3 ключевых URL подтверждены (Sedo reserve price,
  Escrow.com financial terms, ICANN ccTLD autonomy).
  Следствие для ресурсной линзы: возможность не
  «войти в узел», а «собрать фрагментированные данные».
  Основание: Run 030 + Run 031 (карта теневой стороны).
  Открыто: выбор направления (сбор данных или возврат
  к Run 029).

## field/034-multi-run-pilot/

- 2026-12-13 — Run 034 закрыт.
  RUN.md, SYNTHESIS.md, VERIFICATION.md.
  Мультипрогонный пилот на двух доменах.
  Домен 1: swedsec.info (архив, WIPO D2025-4649) —
  Lead (nova) + GPT-6.
  Домен 2: desembocase.cfd (живой, фишинговая кампания
  декабрь 2026) — Lead (nova) + GPT-6 + Grok.
  Результат: синтез фрагментов подтверждён эмпирически.
  Ни один прогон не дал полную картину; три вместе — дали.
  Разные среды видят разные фрагменты:
    Grok — RDAP (регистратор, даты, NS);
    GPT-6 — ThreatCluster IOC;
    Lead (nova) — DMCA, Trustpilot, Legitsonar, CT.
  Экономический слой закрыт во всех прогонах
  (цена, продавец, платёж).
  Первый случай в истории Envoy: Lead-утверждения
  оказались неверны (NS, состояние сайта) и были
  пойманы кросс-прогонной верификацией.
  Основание: Run 032 (фрагментированные данные).
  Открыто: масштабирование (5-10 доменов) или
  признание экономического разрыва.

## field/035-domain-field-closure/

- 2026-12-13 — Run 035 закрыт.
  RUN.md.
  Доменное поле закрыто (Runs 030-034).
  Механика картирована: 13 теневых видов,
  16 узлов, даркнет не отдельное поле,
  синтез фрагментов подтверждён мультипилотом.
  Экономический слой закрыт структурно:
  WHOIS redacted, вторичные сделки приватны,
  условия эскроу конфиденциальны.
  Разрыв структурный, не методологический —
  данных нет в публичных источниках.
  Сохранено: знание (030-034), метод мультипрогонной
  верификации (Lead-ошибки ловятся кросс-средой),
  урок для будущего field selection (искать поля
  с публичной экономикой).
  Основание: решение Architect.
  Следующее: возврат к Run 029 (field selection)
  с исправленным пониманием.

## docs/EXTERNALS-v0.3.md

- v0.3 — 2026-12-13 — состав External изменён:
  Kimi заменён на GPT-6. Режим: clean chats
  вместо persistent. MS-нумерация локальная
  в каждом чистом чате (каждый с MS1),
  идентификация прогона — по Run-номеру.
  §4.1 переформулирован (persistent не используется).
  Заменяет v0.2.
  Основание: решение Architect (2026-12-13).
  Kimi-ответы Runs 001-004, 015, 019, 021 остаются
  в репозитории как исторические артефакты.

## field/037-sellers-public-data/

- 2026-12-13 — Run 037 закрыт.
  RUN.md, SYNTHESIS.md.
  Карта продавцов аналитики поверх публичных данных
  (5 чистых чатов: Gemini 4 Hydrogen, GPT-6, Namazu,
  Grok 4, Perplexity — модель не подтверждена).
  Три поля: госзакупки, медицинские платежи (США),
  недвижимость (UK).
  Результат: все три поля заняты. 15+ продавцов
  в госзакупках, 8+ в медицине, 10+ в недвижимости.
  Ценовые модели: от $0.03/запрос (микро-API) до
  enterprise (по запросу).
  Гипотеза «все продают данные, никто не продаёт
  интерпретацию» — опровергнута (PropertyData,
  Searchland, LandTech продают оценку и доходность).
  OCP как источник не монетизирован (GPT-6 + Grok
  независимо). Медицина сфокусирована на compliance,
  не на интерпретации.
  Raw пять артефактов в чате, не в репо (Architect
  decision: высокая пересекаемость, сохраняем синтез).
  Основание: Run 036 (источники полей).
  Открыто: что «поле занято» значит для ресурсной
  линзы — решение Architect.

## docs/FIELD-SELECTION-v0.2.md

- v0.2 — 2026-12-14 — добавлен §3.1 Consequence
  Assessment (pre-filter до core filter).
  Основание: диспут 2026-12-14 (два LLM), выявивший
  разрыв между доступностью данных и последствиями
  их использования. ProZorro закрыт как среда,
  где аналитика нарушений = расследование улик,
  а не экономика. Заменяет v0.1.
  Consequence Assessment — 4 вопроса:
    harm to third parties, legal exposure,
    disproportionality, investigation drift.
  Если последствия непропорциональны — поле
  отсеивается до Research Fit и Resource Fit.

## docs/FIELD-SELECTION-v0.2.md (rev 2026-12-14)

- Rev — §3.1 вопрос 4 переформулирован:
  "Investigation drift" -> "Investigation workability".
  Причина: исходная формулировка смешивала
  нейтральный дрейф в расследование с операциональной
  проблемой нерабочего расследования.
  ProZorro закрыт не потому, что расследование плохо,
  а потому что в украинской среде расследование
  не даёт проверяемого результата (концы не сходятся).
  Для EU/TED и US/USAspending расследование как ниша
  не отсекается фильтром.
  Добавлен §3.1.1 Revision notice.

## field/038-consequence-assessment/

- 2026-12-15 — Run 038 закрыт.
  RUN.md, SYNTHESIS.md.
  Consequence Assessment (FIELD-SELECTION v0.2 §3.1)
  применён к четырём оставшимся кандидатам + Outlier.
  Три независимых прохода: Lead (nova), Grok 4.5, GPT-6.
  Результат: все четыре поля проходят pre-filter —
  ни одно не отсеяно полностью. Все требуют скоупинга.
  Patents — самый «чистый» (нет HIGH).
  Government procurement — 2 vs 1 (Lead, GPT-6: drift HIGH;
  Grok: drift LOW).
  Bankruptcy — только corporate, individual excluded.
  Customs — transaction FAIL, aggregates теряют привлекательность.
  Outlier — FAIL как ресурс, только сравнительный объект.
  Rev §3.1 (investigation workability) применён постфактум:
  drift HIGH не отсеивает, если расследование рабочее.
  Raw три прохода в чате (Architect decision: синтез только,
  как в Run 037).
  Основание: Run 037 + FIELD-SELECTION v0.2.
  Открыто: выбор поля Architect или доп. assessment
  investigation workability.

## field/039-investigation-workability/

- 2026-12-15 — Run 039 закрыт.
  RUN.md, SYNTHESIS.md.
  Investigation Workability (FIELD-SELECTION v0.2 §3.1 Q4,
  после ревизии 2026-12-14).
  Три прохода: Lead (nova), GPT-6, Grok 4.5.
  Три поля: патенты, госзакупки (не Украина), банкротства.
  Первое различение полей за 39 Runs:
    госзакупки — Workability HIGH (2 из 3);
    патенты — MEDIUM (2 из 3);
    банкротства — MEDIUM (2 из 3).
  Полное схождение: Verification HIGH (патенты,
  госзакупки), Cause-effect MEDIUM (все три),
  Defensibility MEDIUM (все три).
  Расхождения: Expertise патентов (GPT-6 LOW,
  Grok MEDIUM — Lead не оценил, принял MEDIUM);
  Verification банкротств (Grok MEDIUM из-за
  PACER, Lead+GPT-6 HIGH).
  Госзакупки — единственное поле, проходящее оба
  фильтра (Consequence Assessment + Workability)
  с наивысшей Workability.
  Что не отвечено: buyer/demand, ниша, цена.
  Raw три прохода в чате (Architect decision).
  Основание: Run 038 + ревизия §3.1.
  Открыто: решение Architect — идти в госзакупки
  или делать demand assessment.

## Two-chat split (2026-12-15)

- docs/ROLES-v0.3.md — добавлен §16: operational split
  of Lead (Admin + Archiver). Admin — операционная
  работа, Archiver — документация. Нумерация:
  ADM-MS<N>, ARC-MS<N>. Заменяет ROLES-v0.2.
- meta/ARCHIVER-ROLE.md — v0.1, инструкция для
  чата-архиватора (aistudio.google.com, Gemini).
  Порядок чтения, процедура старта, что делает /
  чего не делает, формат ответа.
- meta/handoff-package.md — помечен как пакет Admin,
  добавлена отсылка Archiver к ARCHIVER-ROLE.md.
- meta/handoff-protocol.md — добавлен §16: two-chat
  mode (PROVISIONAL).
- meta/handoff-current.md — добавлен ROLE STATE
  (Admin / Archiver / pre-split chat closed / cross-ref).
  Дата 2026-12-09 -> 2026-12-15.
  Основание: решение Architect (2026-12-15) — разделить
  Lead на два чата, этот чат закрывается по лимиту окна.
  Оба чата новые: Admin (операционный), Archiver
  (документация, Gemini).
## Documentation audit sync (2026-12-16)

- 2026-12-16 — minor correction (`543c401`): синхронизация `meta/handoff-current.md`
  (Repository SHA, список docs/, `ROLES-v0.3`, пометки для Runs 024 и 033).
- 2026-12-16 — аудит документации (Archiver `ARC-MS14` + сверка с GPT-6,
  задание Admin `ADM-MS1`):
  - Коммит 1/3 (`b4b024f`): обновлены `README.md`, `docs/FIELD-LOG-v0.2.md`,
    `docs/ROLES-v0.3.md` (двойной `§0`, `§15 Status`, ссылки на `§16`,
    сноска в `§14.4`), `docs/EXTERNALS-v0.3.md` (`§0` про `§4.1`, `§8.2`
    Admin/Archiver), `docs/FIELD-SELECTION-v0.2.md` (убрана битая ссылка
    на `field/036` и `MS404`), `docs/ROADMAP-v0.1.md` (`STATUS: SUPERSEDED`).
  - Коммит 2/3 (`bfeab16`): обновлены `meta/handoff-package.md` (`ROLES-v0.3`,
    `FIELD-SELECTION-v0.2`, `EXTERNALS-v0.3`, `ADM-MS<N>`, удалён старый
    снимок состояния), `meta/handoff-protocol.md` (синхронизация с `v0.3`
    и `§16`, clean chats, `GPT-6`), `meta/operator-preferences.md` (нумерация
    и роли для Admin/Archiver + clean chats), `meta/ARCHIVER-ROLE.md`
    (`ARC-MS<N>` на шаге 3).
  - Коммит 3/3: актуализирован `meta/handoff-current.md` (SHA `bfeab16`,
    дата `2026-12-16`, `GPT-6`, `EXTERNALS-v0.3`, `KLEROS-CONTEXT-v0.2`,
    `LAST COMPLETED`, `ROLE STATE`, `UNKNOWN` для `021`/`036`),
    исправлена опечатка Run 035 в `meta/changelog.md`.
- Проверка истории git (`git log --all` + `--diff-filter=D`): `field/021*`
  и `field/036*` никогда не коммитились и не удалялись; зафиксированы как
  `UNKNOWN (not in repo)` (для 036 — 5 raw in chat).
## docs/EXTERNAL-BOOTSTRAP-v0.3.md

- v0.3 — 2026-12-16 — clean-chat bootstrap: persistent-модель и
  отдельный bootstrap-ack отменены; промпт самодостаточен;
  каждый clean chat начинается с MS1 (один ответ на Run);
  состав External: GPT-6, Grok 4.5, Namazu (Sakana AI).
  Заменяет v0.2.
  Основание: переход на clean chats (EXTERNALS-v0.3, 2026-12-13)
  и аудит документации (2026-12-16).
## docs/FIELD-LOG-v0.3.md

- v0.3 — 2026-12-16 — обновление под clean chats (EXTERNALS-v0.3)
  и two-chat split Lead (ROLES-v0.3 §16): recovery §3.1 помечен
  историческим (Runs 001–002 only); в Run Structure (§2) и
  Git Rule (§7) разграничены Admin (content) и Archiver
  (оформление, коммит, push); идентификация External в §6 —
  Run + model + MS1; нумерация Lead — ADM-MS<N> / ARC-MS<N>.
  Заменяет v0.2.
  Основание: аудит документации и переход на two-chat режим (2026-12-16).
## docs/ROADMAP-v0.2.md

- v0.2 — 2026-12-16 — рабочий roadmap по фактическому состоянию на
  2026-12-16 (Runs 001–039; Kleros и доменный рынок CLOSED; активная
  фаза field selection; ведущий кандидат — госзакупки). Заменяет v0.1.
  Основание: аудит документации и обновление под текущее состояние.

## minor corrections (2026-12-16, post v0.3 docs)

- `docs/EXTERNALS-v0.3.md` §8.1: добавлено `Provider: <provider>` в формат
  шапки ответа (согласовано с `EXTERNAL-BOOTSTRAP-v0.3.md` §4).
- Обновлены ссылки `FIELD-LOG-v0.2.md` -> `FIELD-LOG-v0.3.md` в `README.md`
  (+ `ROADMAP-v0.2.md`), `meta/ARCHIVER-ROLE.md`, `meta/handoff-package.md`,
  `meta/handoff-protocol.md`.
## field/040-uk-procurement-t0/

- 2026-12-16 — Run 040 фаза T0 зафиксирована (OPEN, T1 = 2027-01-30).
  RUN.md, SYNTHESIS.md, t0-snapshot.json,
  external-grok-4.5-ms1.md, external-namazu-ms1.md,
  external-gpt-6-ms1.md.
  Снимок T0 на 2026-12-16T05:42:07Z (UK Find a Tender Service,
  CPV 85*, когорта N=28 уникальных OCID, калибровка лагов n=99),
  пререгистрированы гипотезы H1–H4 и уточнения H1a/H1b, H2-R,
  H3-R, H4-R1/H4-R2, таксономии G0–G15 и E1–E12, заархивированы
  3 независимых аудита External (Grok 4.5, Namazu, GPT-6).
  Контрольная точка T1: 2027-01-30.
## docs/DDA-v0.2.md

- v0.2 — 2026-12-17 — приоритет ресурсной цели зафиксирован (§4),
  добавлено ресурсное условие успеха (§9, основание Run 017 A3),
  снята двусмысленность §11 ("whether it will be commercial"),
  добавлен §12 (стадия поиска, форма подсадки, серые зоны, темп, шаблоны).
  §§1-3, 5-8, 10 сохранены дословно. Заменяет v0.1.
  Основание: аудит документации ARC-MS33 (2026-12-17) — приоритет контуров
  не был зафиксирован ни в одном документе; Run 017 A3 (Resource Fit
  never exercised) не исполнен за Runs 001-040.
  Решение Architect 2026-12-17: вариант Б — ресурсная цель определяет
  выбор поля и очередность работ, но не оценку отдельных наблюдений;
  несмешиваемость контуров сохранена.
  Синхронизированы ссылки: README, handoff-package, handoff-protocol §7,
  handoff-current (инвентарь + "Где смотреть").
  Флаг Admin (не исправлено): field/028 RUN.md:14 и field/035 RUN.md:15
  ссылаются на "DDA §9: stopping is a valid result" — формулировка
  принадлежит ROADMAP, не DDA. Требуется revision notice, решение Architect.
## docs/EXTERNALS-v0.4.md

- v0.4 — 2026-12-17 — добавлен §6.1 (нейтральность промпта: запрет
  ролевых и позиционных установок, запрет выводов Lead в разделе данных)
  и §9.1 (REQUEST.md как обязательный артефакт Run, сохраняется до
  архивации ответов, реконструкция запрещена). §§1-5, 7-8, 10-14
  сохранены. Заменяет v0.3.
  Основание: аудит ARC-MS33 §E — промпты отсутствуют во всех clean-chat
  Runs (034, 037-040); зафиксированное отклонение предшественника
  (ролевая установка в промпте внешнего).
  Решение Architect 2026-12-17.
- meta/REVISION-NOTICES.md — создан, RN-001: отсутствие промптов
  внешних в clean-chat Runs, статус OPEN, прошлые Runs не переписаны.
- field/040-uk-procurement-t0/RUN.md — добавлен маркер
  PROMPT RECORD: UNKNOWN в конец файла, тело T0 не изменено.
- Списки чтения синхронизированы: README (+EXTERNAL-BOOTSTRAP-v0.3),
  handoff-package (EXTERNALS-v0.4, +EXTERNAL-BOOTSTRAP-v0.3 в обязательный
  порядок), handoff-protocol §7 (то же), handoff-current (инвентарь,
  "Где смотреть", SHA).
## docs/EXTERNAL-BOOTSTRAP-v0.4.md

- v0.4 — 2026-12-17 — синхронизация с EXTERNALS-v0.4:
  §3 п.1 "Role and identification requirement" -> "Identification requirement"
  (роль внешнему не назначается); добавлен §3.1 (нейтральность промпта);
  добавлено напоминание составителю о REQUEST.md (§9.1);
  добавлен §6.1 (явное указание неполученного, §12);
  версии EXTERNALS в §0 обновлены до v0.4.
  §§1-2, 4-9 сохранены дословно. Заменяет v0.3.
  Основание: шаблон v0.3 рассинхронизирован с EXTERNALS-v0.4 и при этом
  внесён в обязательное чтение (коммит 512e1f6). Решение Architect 2026-12-17.
- Синхронизированы ссылки на BOOTSTRAP: README, handoff-package,
  handoff-protocol §7, handoff-current (инвентарь + "Где смотреть").
## minor corrections (2026-12-17)

- docs/ROLES-v0.3.md §14.4: отсылка EXTERNALS-v0.3 -> EXTERNALS-v0.4
  (действующая ссылка на актуальное правило). Основание: grep ARC-MS40,
  решение Admin ADM-MS35, повтор ADM-MS42 после проверки терминалом.
## field/041-repo-onboarding-audit/

- 2026-12-18 — Run 041 CLOSED: аудит репозитория и механизма подхвата роли.
  REQUEST.md (сохранён ДО рассылки — первое исполнение EXTERNALS-v0.4 §9.1),
  RUN.md, EXTRACTS.md, SYNTHESIS.md. Три clean-chat прогона (GPT-6, Namazu,
  Grok 4.5), одинаковый вход, коммит аудита fd0fb22.
  Решение Architect 2026-12-18: полные raw НЕ коммитятся, сохраняются
  дословные выдержки (EXTRACTS.md); место хранения полных текстов и
  ограничение верифицируемости зафиксированы в RUN.md. Строже прецедента
  Runs 036/039 (raw только в чате).
  Исправлено до коммита: раздел RAW LOCATION указывал Archiver как
  держателя полных raw — ложно (ADM-MS54 отменено до передачи).
  Флаг ARC-MS46, исправление ADM-MS60. Единственный держатель — чаты
  Оператора.
  Результат: все три вернули BLOCKED; вердикты частично артефакт дизайна
  (терминал не выдавался намеренно). Цель проекта понята всеми тремя верно
  по DDA-v0.2 §4 — правка v0.2 достигла назначения.
  Конвергентно (3/3): Шаг 2 неисполним без терминала, процедура запроса
  Оператора не описана; версия протокола отсутствует в указанном источнике;
  FIELD-SELECTION обязателен и опционален одновременно; спроектированная
  staleness HEAD не покрыта процедурой сравнения; обязательное чтение
  включает недоступные читателю файлы.
  Зафиксированы: дефект шапки Grok 4.5 (плейсхолдеры не заполнены, сохранён
  дословно), дефект дизайна промпта Admin (конфликт форматов), два
  опровергнутых утверждения Namazu (обрезанное имя файла; безусловная
  блокировка по §9.1).
  Открыто: 10 пунктов, требующих решений Architect (SYNTHESIS §8).
  Правки документации на этом шаге не применялись.
## minor corrections (2026-12-18) — onboarding fixes per Run 041 group A

- 2026-12-18 — шесть правок по Run 041 SYNTHESIS §8 п.1-6,
  решение Architect (группа А принята пакетом):
  1. handoff-package Шаг 2: описана процедура запроса Оператора для
     ведущего без прямого доступа к терминалу (C1, 3/3).
  2. handoff-package Шаг 1: версия протокола берётся из шапки
     handoff-protocol.md, не из handoff-current (C2, 3/3).
  3. FIELD-SELECTION-v0.2 переведён в обязательный порядок чтения
     пакета; убран из опциональных перечислений пакета и protocol §7 (C3, 3/3).
  4. Порядок обновления handoff-current изменён: отдельный коммит ПОСЛЕ
     содержательного, SHA реально существующего коммита. Намеренная
     staleness устранена; правило добавлено в ARCHIVER-ROLE (C4, 3/3).
  5. EXTERNALS-v0.4 §9.1: разведены "неполный provenance" и "блокирует
     следующий Run". Исторические Runs — маркировка UNKNOWN достаточна;
     новые Runs — REQUEST.md обязателен до архивации ответов (K8).
  6. handoff-current: MS453 помечен как историческая запись pre-split,
     не точка старта.
  Версии документов не поднимались.
  Основание: field/041-repo-onboarding-audit/SYNTHESIS.md §8.
## field/042-unmonetized-source-scan/

- 2026-12-18 — Run 042 CLOSED, отрицательный результат: сканирование
  источников закупочных данных на отсутствие слоя продавцов.
  REQUEST.md (сохранён ДО рассылки), RUN.md, EXTRACTS.md, SYNTHESIS.md.
  Три clean-chat прогона (GPT-6, Namazu, Grok), одинаковый вход.
  Решение Architect: полные raw не коммитятся, дословные выдержки.
  Результат: ни одного подтверждённого национального источника без
  продавцов. Grok и Namazu — STRONGEST CANDIDATE: NONE; GPT-6 — один
  субнациональный датасет (OpenLGP/OPA, Албания) с неясной лицензией
  и недоказанным спросом.
  Ключевой новый факт: Тайланд — портал открыт 2026-11-16, коммерческие
  продукты появились в течение 4 недель. Измеренная скорость закрытия
  окна; закрывает класс подходов "мы первые заметили источник".
  Два структурных механизма: Алберта (удобный госсайт подавляет спрос
  на посредников — отсутствие продавцов = отсутствие потребности);
  Саскачеван (MERX забрал ликвидный слой, остаток неинтересен).
  Впервые применён ресурсный порог 500 USD/мес внутри задания внешнему.
  Зафиксированы дефекты: шапка Namazu не по формату; версия Grok не
  указана; оценки объёмов Namazu без источников; подмена объёма закупок
  потолком выручки у Grok; рекомендация Namazu игнорировать NC-лицензию
  (отклонено по FIELD-SELECTION §3.1 Q2).
  Опровергнута посылка Run 037 об аномалии OCP: GPT-6 дал UNKNOWN,
  двое других аномалию не выделили.
  Закрыто: ось поиска "незанятый источник". Открыто: требуется третья
  ось, не сформулирована. Решение Architect.
## field/043-profile-coherence-audit/

- 2026-12-18 — Run 043 CLOSED: разведывательный аудит публичного профиля
  GitHub (все 14 репозиториев), один External (GPT-6), clean chat.
  REQUEST.md сохранён ДО рассылки, RUN.md, EXTRACTS.md. Без SYNTHESIS:
  один внешний, компиляция добавила бы интерпретацию без независимого входа.
  Решение Architect: полные raw не коммитятся, дословные выдержки.
  Результат: генеалогия от MAIA подтверждена в квалифицированной форме
  (KARCAS-DDA композитен из MAIA+LAB+Envoy по DECISIONS.md самой MAIA;
  LAB — параллельная линия; Envoy независим). Профиль — семейство проектов
  с общим методологическим происхождением, не одна расширяющаяся система.
  Онбординг по каждому репо есть, надёжного онбординга по профилю нет.
  Проверка трёх утверждений внешнего терминалом (ADM-MS122):
  опровергнуто — Envoy README указывает на superseded-версии (кэш индекса,
  не репо); подтверждено — karcas-dda 00_ENTRY.md v1.1 против README v1.2;
  подтверждено и расширено — POSOH voice в коде при статусе "задача",
  whisper не объявлен в requirements, блокирующая загрузка модели на импорте.
  Зафиксированы три процессных ошибки Admin: расширение предмета без
  санкции (витрина/деньги вместо запрошенного сопоставления картины);
  подмена формулировки Оператора о MAIA более сильным утверждением;
  промпт на английском по инерции шаблона.
  Правки в соседних репозиториях не применялись: вне иерархии приоритетов
  Оператора и требуют отдельных решений.
