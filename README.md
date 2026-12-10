# FEAP — Foreign Economic Activity Platform

**Платформа для участников внешнеэкономической деятельности в Кыргызстане
(таможенная территория ЕАЭС).** FEAP ведёт товар и поставку от первого
вопроса «сколько это будет стоить ввезти» до проекта декларации на товары (ДТ):
**классифицирует, считает, проверяет, объясняет и передаёт**. Подачу ДТ,
перевозку и оплату платформа не берёт на себя: это делают декларант и
государственные системы.

Для кого: таможенные брокеры и декларанты, компании и ИП, которые ввозят
товары, карго-операторы.

Всё строится вокруг двух объектов:

- **Паспорт товара** — код ТН ВЭД с обоснованием, ставки (ЕТТ ЕАЭС, НДС и
  акциз КР, меры защиты рынка ЕАЭС), нетарифные меры, платежи и себестоимость
  ввоза. Один раз составлен — используется в каждой следующей поставке.
- **Досье поставки** — стороны, документы, позиции, таможенная стоимость,
  платежи и проверки. Из него собирается проект ДТ.

Главная фича — **каскадный LLM-классификатор ТН ВЭД ЕАЭС**: по описанию
товара он спускается по дереву номенклатуры до 10-значного кода, на каждом
шаге опирается на примечания, пояснения и ОПИ и объясняет выбор. Вокруг
классификатора — детерминированный расчёт платежей, проверки и выгрузки.

```
 ВХОДЫ                        ЯДРО                                   ВЫХОД

 описание товара ──┐
                   ├──► классификация ТН ВЭД ──► ПАСПОРТ ТОВАРА ──► PDF паспорта
 фото / скриншот ──┘    (каскад L0–L5)          код и обоснование,
                                                ставки, НТР, меры,
                                                платежи, себестоимость
                                                       │ позиции
                                                       ▼
 инвойс, упаковочный, ─► OCR и извлечение ─────► ДОСЬЕ ПОСТАВКИ ──► проект ДТ:
 CMR, контракт,          полей                  документы, сверка,   XLSX по графам,
 сертификат                                     графа 31, ФЛК,       PDF, XML
 происхождения                                  советник
                                                       │ утверждённые коды
                                                       ▼
                                                КАТАЛОГ «SKU → код» ──► следующая поставка
```

## Что уже работает

| Модуль | Что делает | API · код |
|--------|------------|-----------|
| **Классификация ТН ВЭД** | Описание товара → 10-значный код с цепочкой обоснования (раздел → группа → позиция → субпозиция → подсубпозиция). Когда не хватает параметра, задаёт уточняющий вопрос и продолжает с того же уровня. Пакетный режим до 200 товаров с прогрессом в реальном времени | `/classify`, `/classify/batch`, `/jobs/*` · `feap.cascade`, `feap.jobs` |
| **Распознавание документов и фото** | PDF или скан → OCR (внешний сервис, `OCR_PROVIDER_URL`) → карточки товаров → (по желанию) сразу классификация; фото или скриншот товара → карточка товара | `/ocr/jobs`, `/calc/from-image` · `feap.ocr`, `feap.calc` |
| **Справка по коду** | Без LLM: ставка ЕТТ ЕАЭС, НДС КР с льготами (НК КР ст. 289, ПКМ № 816/249/264), акциз КР, меры НТР, меры защиты рынка ЕАЭС, торговые режимы ЗСТ, сбор за таможенные операции | `/tnved/lookup/{code}`, `/tnved/tree`, `/reference/*` · `feap.tariff` |
| **Нетарифное регулирование** | Меры по коду (36 мер, 157 привязок: техрегламенты, лицензирование, санитарный, ветеринарный и фитосанитарный контроль) и LLM-проверка, относится ли мера к конкретному товару | `/ntm/{code}`, `/ntm/verify` · `feap.ntm` |
| **Расчёт по товару и паспорт** | Платежи по партии (пошлина любого вида ставки, акциз, НДС, сбор 0,4%, антидемпинговые пошлины) и себестоимость ввоза за единицу, с НДС и без; PDF паспорта товара. Суммы совпадают с проектом ДТ до копейки | `/calc`, `/calc/passport.pdf` · `feap.calc` |
| **Досье поставки → проект ДТ** | Таможенная стоимость (Incoterms, распределение фрахта), графа 47, форматно-логический контроль (ФЛК, правила F-01…F-17 и предупреждения), версии проекта, экспорт в XLSX (по графам, для переноса в АРМ «Брокер»), PDF и XML (предварительная структура R.055) | `/shipments`, `/dt-drafts` · `feap.dt` |
| **Документы поставки** | Извлечение полей из инвойса, упаковочного листа, CMR, контракта и сертификата происхождения; сверка документов с досье; текст графы 31; риск-советник; предложения исправлений по замечаниям ФЛК | `/shipments/{id}/documents`, `…/crosscheck`, `…/describe31`, `…/advise`, `/dt-drafts/{id}/fix-suggestions` · `feap.dt` |
| **Каталог товаров** | Память компании «SKU → утверждённый код»: позиции новой поставки получают код автоматически | `/catalog` · `feap.dt.catalog` |
| **Актуальность справочников** | Курсы НБКР на каждый день, ежедневная сверка ставок ЕТТ и реестра мер защиты рынка с ЕЭК, подпись эксперта для ручных справочников. Нет гарантии, что данные действуют на дату расчёта → расчёт не выполняется | `/reference/data-status`, `python -m feap.refsync` · `feap.refsync` |
| **Организации и доступ** | Аккаунты, организации, роли (`viewer` / `declarant` / `owner`), изоляция данных между организациями, учёт LLM-вызовов | `/auth/*`, `/orgs/*` · `feap.auth`, `feap.usage` |

Веб-интерфейс — отдельный репозиторий
[FEAP-frontend](https://github.com/TilebaldievSanzhar/FEAP-frontend)
(Vite + React): классификация, расчёт по товару, загрузка документов,
досье и проект ДТ, каталог товаров, НТР, справочники и дата их сверки.

## Принципы

- **Деньги считает код, а не LLM.** LLM классифицирует, извлекает поля,
  сопоставляет и объясняет. Пошлины, налоги, сбор, курсы и ФЛК считает
  детерминированный код со ссылками на нормы.
- **Не хватает данных — вопрос, а не догадка.** Любой модуль может вернуть
  `needs_input` с конкретными вопросами: неизвестный параметр товара, вес нетто
  для комбинированной ставки, курс на дату, решение по мере защиты рынка.
- **Свежие данные — это гарантия, а не возраст записи.** Курсы НБКР, ставки
  ЕТТ и меры ЕЭК идут в расчёт, только если известно, что на его дату не
  действует значение, которого нет в базе; иначе — `needs_input`. Ручные
  справочники КР требуют периодической подписи эксперта
  ([`docs/refdata_sync.md`](docs/refdata_sync.md)).
- **LLM предлагает, человек утверждает.** Код попадает в каталог, а текст
  графы 31 и исправления — в досье только после явного действия человека.

## Границы и что дальше

- **Регион.** Номенклатура и тариф — ЕАЭС; НДС, акциз, сбор, курсы и торговые
  режимы — по праву Кыргызской Республики.
- **Подача ДТ остаётся за декларантом.** Формат подачи — сменный модуль
  выгрузки: сейчас XLSX, PDF и предварительный XML R.055. Официальный XSD и
  выгрузку под новую систему декларирования «Смарт Бажы» подключим после пилота.
- **За флагами и в исследовании.** Прецеденты (предварительные решения
  таможенных органов ЕАЭС) на уровне позиции — `CASCADE_PRECEDENTS`, по
  умолчанию выключено. Проверка разрешительных документов в реестрах TULPAR —
  без `TULPAR_SEARCH_URL` проверяется только формат номера. Пакет
  `feap.decision` — исследовательский код, к API не подключён.
- **Обновление данных** ([`docs/refdata_platform.md`](docs/refdata_platform.md)):
  все источники под одним конвейером «проверка → релиз → откат», сборка «дерево +
  примечания + ставки» из одной редакции ЕЭК, коннектор НСИ ЕАЭС (прецеденты,
  классификаторы, реестры СГР), наблюдатели за актами ЕЭК и КР.
- **По видению продукта** ([`docs/product_vision_v3.md`](docs/product_vision_v3.md)):
  пакетный режим из Excel, ДТС и КДТ, пакет для банка, пакет экспортёра в
  ЕАЭС, совместная работа брокера и клиента над одним досье, уведомления об
  изменениях ставок и мер по кодам каталога.

## Архитектура

Один FastAPI-процесс (`/api/v1`) и arq-воркеры на общей PostgreSQL и Redis.
Воркеры выполняют пакетную классификацию и OCR, а по расписанию — сверку
справочников (курсы НБКР, ЕТТ и меры ЕЭК) и очистку старых задач.

```
Пользователь
    │
    ├──► POST /classify ──► Cascade Orchestrator ──► 10-значный код + цепочка
    │      (1 товар)            │  (+ сессия для needs_input)
    │                  ┌─────────┼─────────────┐
    │                  ▼         ▼             ▼
    │             OpenRouter  PostgreSQL   (Voyage AI —
    │           (любой LLM    + pgvector    зарезервировано
    │            через один   tnved_*       под прецеденты)
    │            HTTP-шлюз,   ntm_*
    │            +семафор и   vat_*, excise_*
    │            RPM-лимит)   classification_sessions
    │                         classification_jobs / _items / _events
    │                         ocr_jobs
    │
    ├──► POST /classify/{session_id}/answer  ── продолжение по уточнениям (1 товар)
    │
    ├──► POST /classify/batch ──► sync (≤5 шт.) или async job
    │                                       │
    │                                       ▼
    │                               ┌──────────────┐
    │                               │    Redis     │ ◄── pub/sub: feap:job:{id}
    │                               │ (arq queue)  │
    │                               └──────┬───────┘
    │                          ┌───────────┼───────────┐
    │                          ▼           ▼           ▼
    │                     arq worker  arq worker  arq worker
    │                    (CascadeOrchestrator на тех же моделях)
    │
    ├──► GET  /jobs/{id}           ── статус + прогресс
    ├──► GET  /jobs/{id}/items     ── элементы батча (фильтр по status)
    ├──► POST /jobs/{id}/answers   ── ответы на needs_input для нескольких items
    ├──► GET  /jobs/{id}/events    ── SSE: live прогресс (либо polling-fallback)
    ├──► DELETE /jobs/{id}         ── отмена
    │
    ├──► POST   /ocr/jobs          ── upload 1..N файлов (PDF / image)
    │                                 │
    │                          arq: run_ocr_job
    │                          ├─ extracting  — POST ocr.trade.kg/ocr/process
    │                          ├─ structuring — LLM level 98 → ProductCard[]
    │                          └─ (опц.) auto_classify → run_ocr_split_and_enqueue
    │                                            создаёт classification_job
    │                                            (parent_ocr_job_id ссылкой)
    │    GET    /ocr/jobs/{id}     ── status + extraction + products
    │    DELETE /ocr/jobs/{id}     ── отмена
    │
    ├──► GET  /tnved/lookup/{code} ── ЕТТ + НДС + акциз + НТР + меры ЕЭК (без LLM)
    ├──► GET  /reference/data-status ── источник и дата сверки справочников
    │
    ├──► POST /calc                ── платежи и себестоимость партии (без LLM)
    │    POST /calc/passport.pdf   ── PDF паспорта товара
    │    POST /calc/from-image     ── фото / скриншот → карточка товара (LLM, vision)
    │
    ├──► /shipments, /dt-drafts    ── досье поставки → проект ДТ (feap.dt):
    │                                 стоимость, графа 47, ФЛК, XLSX / PDF / XML;
    │                                 LLM только по краям: документы, сверка,
    │                                 графа 31, советник, исправления
    ├──► /catalog                  ── каталог «SKU → утверждённый код»
    │
    └──► POST /ntm/verify ──► NTM Verifier ──► меры НТР со статусами
                                  │
                            ┌─────┴─────┐
                            ▼           ▼
                        PostgreSQL    LLM (light)
                         ntm_*    (двойное соответствие)
```

### Каскад классификации

| Уровень | Что определяет           | Стратегия                       | Контекст                                     | Тир   |
|---------|--------------------------|---------------------------------|----------------------------------------------|-------|
| **L0**  | Обогащение описания      | 1 шаг + SGR-карточка            | —                                            | light |
| **L1**  | Раздел (I–XXI)           | shortlist (1a) → verify (1b)    | 21 раздел, примечания кандидатов, ОПИ 1      | light |
| **L2**  | Группа (2 цифры)         | 1 шаг                           | Группы раздела + примечания, ОПИ 1           | medium|
| **L3**  | Позиция (4 цифры)        | shortlist (3a) → deep (3b)      | Позиции, пояснения по кандидатам, ОПИ 1–5    | heavy |
| **L4**  | Субпозиция (6 цифр)      | 1 шаг (auto-select при N=1)     | Субпозиции, пояснения позиции, section/cross-group definitions, ОПИ 6 | medium |
| **L5**  | Подсубпозиция (8/10)     | branch (5a) → leaf (5b), single-step при N≤5 | Ветки → коды, пояснения, definition-notes | light |

**Ключевые особенности:**
- **SGR-поля в схемах** — каждый уровень требует от модели заполнить поля
  пошагового анализа *перед* выбором кода (`physical_nature_analysis`,
  `threshold_analysis`, `code_differentiation` и т.п.).
- **needs_input на любом уровне** — если LLM возвращает непустые
  `missing_parameters`, каскад останавливается, состояние сохраняется в БД
  под `session_id`, а пользователю возвращаются уточняющие вопросы.
- **Backtracking** — backtrack-trigger от LLM откатывает каскад на нужный
  уровень с записью исключённого кода. Реализована **проактивная эскалация**
  L2 → L1 (если LLM ссылается на чужой раздел) и общая эскалация
  «уровень N был перебран → откат на N-1».
- **Auto-select** на L4/L5 при единственном дочернем коде — без LLM-вызова.
- **Целостность цепочки** проверяется пост-фактум валидатором
  (section → group → position → subposition → code_10).
- **Прецеденты (за флагом)** — при `CASCADE_PRECEDENTS=true` L3 получает
  похожие предварительные решения таможенных органов ЕАЭС (поиск BM25,
  `feap.precedents`, таблица `classification_precedents`) как дополнительные
  позиции-кандидаты и свидетельства. По умолчанию выключено.

Качество классификации замеряется на реальных товарах из предварительных
решений таможенных органов ЕАЭС и решений ЕЭК: стенд и наборы — в
[`benchmark/`](benchmark/), методика —
[`docs/benchmark_v2_design.md`](docs/benchmark_v2_design.md).

### Параллелизм и фоновые задачи

Помимо одиночного `POST /classify` (sync), доступен батч-эндпоинт
`POST /classify/batch` для обработки списка товаров:
- `mode=sync` (≤ `BATCH_SYNC_MAX`, default 5) — параллельно через `asyncio.gather`,
  ответ синхронно;
- `mode=async` — создаётся `Job` в Postgres, фоновый **arq**-воркер обрабатывает
  каждый item отдельной таской с идемпотентным захватом, агрегаты пересчитываются
  атомарно после каждого item;
- `mode=auto` — sync для маленьких батчей, async для больших.

Конкурентность к LLM ограничивается **на уровне ресурса**:
`asyncio.Semaphore(LLM_MAX_CONCURRENT)` per-process + опциональный
RPM-cap (`local` или Redis-backed sliding window). Лимиты сидят
**внутри** `OpenRouterProvider`, поэтому работают одинаково для sync `/classify`
и для арq-воркеров.

`needs_input` корректно работает per-item: упавшие/зависшие позиции не блокируют
остальные. SSE-эндпоинт `GET /jobs/{id}/events` стримит прогресс через Redis
pub/sub (с polling-fallback, если Redis недоступен).

Полное ТЗ — [`docs/async_architecture.md`](docs/async_architecture.md).

## Стек технологий

- **Python 3.12+** / FastAPI / Uvicorn
- **PostgreSQL 17 + pgvector** (векторный поиск каскадом не используется:
  пояснения грузятся напрямую по коду, прецеденты ищутся BM25; колонка
  `embedding` зарезервирована)
- **Redis 7** + **arq** — очередь фоновых задач для batch-классификации,
  pub/sub для SSE-прогресса, опциональный распределённый rate-limiter
- **OpenRouter** — единый OpenAI-совместимый шлюз ко всем LLM
  (Anthropic Claude, Google Gemini, MiniMax, Qwen, StepFun и др.).
  Для разных моделей провайдер выбирает одну из **трёх стратегий
  structured output** (json_schema strict / json_object + schema-in-prompt /
  plain text + schema-in-prompt) — см. `feap/llm/openrouter_provider.py`.
- **Voyage AI** — эмбеддинги (зарезервировано)
- **SQLAlchemy 2.0** (async) + Alembic
- **Jinja2** — шаблоны промптов (system + context-блоки)
- **Pydantic v2** — структурированные ответы LLM и валидация API
- **PyMuPDF** — разбор PDF ЕЭК по координатам (номенклатура, ставки, примечания);
  **openpyxl** и **ReportLab** — выгрузки проекта ДТ и паспорта товара
- **PyJWT** + **argon2** — токены и пароли

## Структура проекта

```
FEAP/
├── src/feap/                          # Основной пакет (src-layout)
│   ├── main.py                        # FastAPI-приложение, /health
│   ├── config.py                      # Settings из .env (Pydantic Settings)
│   ├── clock.py                       # «Сегодня» по Бишкеку (даты ставок и курсов)
│   ├── orgs.py, usage.py              # Организация без токена (dev), учёт использования
│   ├── precedents.py                  # Прецеденты-предрешения ЕАЭС, BM25 (флаг)
│   ├── api/
│   │   ├── router.py                  # /classify, /tnved/*, /ntm/*, /reference/*
│   │   ├── jobs_router.py             # /classify/batch, /jobs/* (async + SSE)
│   │   ├── ocr_router.py              # /ocr/jobs
│   │   ├── calc_router.py             # /calc, паспорт товара, фото → карточка
│   │   ├── dt_router.py               # /shipments, /dt-drafts, /catalog
│   │   ├── auth_router.py             # /auth/*, /orgs/current/members
│   │   ├── refdata_router.py          # /reference/data-status
│   │   └── deps.py                    # DI: get_db, get_orchestrator, get_job_backend
│   ├── auth/                          # JWT, пароли (argon2id), роли, изоляция организаций
│   ├── calc/                          # Расчёт по товару, себестоимость, PDF паспорта, фото → карточка
│   ├── tariff/                        # ЕТТ (ставки и имена из PDF ЕЭК), сбор, меры защиты рынка, ЗСТ
│   ├── refsync/                       # Сверка справочников: НБКР, ЕТТ, меры ЕЭК, гарантии, оповещения
│   ├── dt/                            # ДТ-ядро: стоимость, графа 47, ФЛК, сборка проекта,
│   │   │                              #   каталог, документы, сверка, графа 31, советник, fixer, TULPAR
│   │   ├── exporters/                 #   XLSX, PDF, XML (R.055-draft)
│   │   └── extractors/                #   Извлечение полей из документов + инъекционные сенсоры
│   ├── ocr/                           # OCR-клиент, хранилище файлов, LLM-структуризатор
│   ├── decision/                      # Исследовательский код (decision models), к API не подключён
│   ├── cascade/
│   │   ├── orchestrator.py            # Запуск уровней, needs_input, resume
│   │   ├── backtracker.py             # Откат с эскалацией L2→L1
│   │   ├── validator.py               # Целостность цепочки + risk_flags
│   │   ├── context_builder.py         # DB → dict для промптов
│   │   └── levels/
│   │       ├── base.py                # CascadeState (+to_dict/from_dict)
│   │       ├── level0.py              # Обогащение карточки товара
│   │       ├── level1.py              # 1a shortlist → 1b verify
│   │       ├── level2.py              # Группа
│   │       ├── level3.py              # 3a shortlist → 3b deep
│   │       ├── level4.py              # Субпозиция (+ definitions)
│   │       └── level5.py              # 5a branch → 5b leaf (multi-branch)
│   ├── db/
│   │   ├── engine.py                  # async_session
│   │   ├── models.py                  # ORM-модели (tnved_*, ntm_*, vat_*, excise_*, sessions, classification_jobs/_items/_events)
│   │   └── queries.py                 # Все запросы каскада + НТР + сессии
│   ├── schemas/
│   │   ├── api.py                     # ClassifyRequest/Response, NtmSummary, ...
│   │   ├── common.py                  # DecisionChainEntry, BacktrackTrigger
│   │   ├── product_card.py            # L0 (с SGR-полями)
│   │   ├── section.py                 # L1 (shortlist + result)
│   │   ├── group.py                   # L2
│   │   ├── position.py                # L3 (shortlist + deep)
│   │   ├── subposition.py             # L4 (с SGR-блоком)
│   │   ├── subsubposition.py          # L5 (branch + result)
│   │   └── validation.py              # ClassificationResult, PartialResult
│   ├── prompts/
│   │   ├── registry.py                # Jinja2-окружение
│   │   ├── assembler.py               # Сборка system + user message
│   │   └── templates/
│   │       ├── system/                # По одному на уровень/шаг + ntm_verify
│   │       └── context/               # product_card, notes, opi_rules,
│   │                                  # tree_nodes/_l4/_l5, tree_branches_l5,
│   │                                  # explanatory, decision_chain, ...
│   ├── llm/
│   │   ├── client.py                  # classify() — фасад, используется уровнями
│   │   ├── provider.py                # Абстрактный LLMProvider
│   │   ├── openrouter_provider.py     # 3 стратегии structured output + retry, semaphore + RPM-cap
│   │   ├── rate_limit.py              # Local / Redis sliding-window rate limiter
│   │   └── models.py                  # resolve_model(level), tier-based + override
│   ├── jobs/
│   │   ├── schemas.py                 # ClassifyBatchRequest, JobResponse, BatchAsync/Sync, ...
│   │   ├── repository.py              # CRUD + атомарная агрегация item-статусов в job
│   │   ├── enqueue.py                 # ArqBackend / InProcessBackend (JOBS_BACKEND)
│   │   ├── tasks.py                   # arq-таски: run_classify_batch, run_classify_item, run_resume_item
│   │   ├── worker.py                  # WorkerSettings (arq CLI entrypoint), cron-задачи
│   │   ├── events.py                  # Redis pub/sub helpers для SSE
│   │   └── sync_runner.py             # Inline-исполнитель для mode=sync
│   ├── ntm/
│   │   ├── schemas.py                 # NtmVerifyRequest/Response, верификации
│   │   └── verifier.py                # LLM-верификация двойного соответствия
│   └── rag/
│       ├── embedder.py                # Voyage AI через httpx
│       └── retriever.py               # pgvector (зарезервировано)
├── scripts/                            # Подготовка данных (см. ниже)
│   ├── download/                      #   1. Скачивание PDF
│   ├── parse/                         #   2. PDF/Excel → JSON
│   ├── build/                         #   3. Сборка дерева
│   ├── seed/                          #   4. Загрузка в БД
│   ├── fetch/                         #   Внешние реестры: меры ЕЭК, курсы НБКР
│   └── rag/                           #   (опц.) Генерация эмбеддингов
├── migrations/                         # Alembic
│   └── versions/                      #   001..016 (initial → НДС, акциз → НТР → OCR и задачи → ДТ-ядро → auth →
│                                      #   классификаторы → тарифные меры → паспорт → справочники → прецеденты)
├── tests/                              # pytest: каскад, задачи, ДТ, расчёт, тариф, справочники, auth
├── benchmark/                          # Стенд оценки классификатора на реальных товарах
├── data/
│   ├── TWS_TNVED_2026-02-17.xlsx      # Excel со ставками от tws.by (контроль)
│   ├── ntm_seed.json                  # Меры НТР (36 мер, 157 привязок к кодам)
│   ├── trade_remedies_seed.json       # Снимок реестра мер защиты рынка ЕЭК
│   ├── trade_agreements_seed.json     # Торговые режимы ЕАЭС (ЗСТ)
│   ├── reference_patches/             # Проверенные патчи имён дерева в БД
│   ├── ett_pdfs/                      # 96 PDF номенклатуры с eec.eaeunion.org
│   ├── pdfs/{psn,opi}/                # PDF пояснений и правил
│   ├── ntm_pdfs/                      # PDF товарных списков НТР
│   ├── reference/sections.json        # 21 раздел
│   └── parsed/                        # Промежуточные JSON: tree, leaves,
│                                      # nomenclature, notes, explanatory, opi, units
├── docs/                               # Видение продукта, спецификации, архитектура, эксперименты
├── docker-compose.yml                  # db + redis + migrate + app + worker + seed
├── Dockerfile                          # python:3.12-slim (общий образ для app и worker)
└── pyproject.toml                      # build-backend = setuptools.build_meta
```

## Быстрый старт

### Предварительные требования

- Docker и Docker Compose
- API-ключ OpenRouter (`OPENROUTER_API_KEY`) — [openrouter.ai](https://openrouter.ai)
- (Опционально) API-ключ Voyage AI (`VOYAGE_API_KEY`) — для будущего RAG

### 1. Клонирование и настройка

```bash
git clone <repo-url> && cd FEAP
cp .env.example .env
```

Отредактируйте `.env` — задайте `POSTGRES_PASSWORD` и `OPENROUTER_API_KEY`:

```env
POSTGRES_PASSWORD=your_secure_password
OPENROUTER_API_KEY=sk-or-v1-your-key-here
```

### 2. Первый запуск

```bash
# Шаг 1: поднять БД, прогнать миграции, поднять приложение
docker compose up -d

# Шаг 2: однократно загрузить данные ТН ВЭД
docker compose run --rm seed
```

> **Что происходит при `docker compose up -d`:**
> 1. Стартует PostgreSQL (`db`) — ждёт healthcheck
> 2. Стартует Redis (`redis`) — очередь арq + pub/sub для SSE
> 3. Прогоняются Alembic-миграции (`migrate`) — все таблицы
> 4. Стартует FastAPI-приложение (`app`)
> 5. Стартует **arq worker** (`worker`, по умолчанию `WORKER_REPLICAS=2`) —
>    обрабатывает batch-классификации и OCR в фоне, а при старте и по расписанию
>    сверяет справочники: курсы НБКР (каждые 15 минут), реестр мер ЕЭК и ЕТТ
>    (ежедневно; первый прогон ЕТТ скачивает все 96 групп — несколько минут).
>    Пока сверка не прошла, расчёт платежей отвечает `needs_input`.
>
> **Что делает `seed`:**
> 1. `parse/excel.py` — Excel → `data/parsed/leaves.json` (13 279 листьев)
> 2. `build/tree.py` — `nomenclature.json` + `leaves.json` → `tree.json` (20 236 узлов)
> 3. `parse/opi.py` — генерирует `opi_rules.json`
> 4. `parse/units.py` — единицы измерения
> 5. `seed/db.py` — основной seed: дерево, ОПИ, примечания, пояснения, единицы,
>    13 типов НТР, 36 мер НТР с 157 привязками
> 6. `seed/vat_exemptions.py` — освобождения от НДС КР (НК КР ст. 289)
> 7. `seed/excise_rates.py` — ставки акциза КР (НК КР ст. 336)
>
> Все шаги idempotent — повторный запуск пропустит уже заполненные таблицы.

Приложение доступно на **http://localhost:8000**, Swagger UI на `/docs`.

### 3. Проверка

```bash
curl http://localhost:8000/health

docker compose exec db psql -U feap -d feap \
  -c "SELECT level, COUNT(*) FROM tnved_tree GROUP BY level ORDER BY level;"
# 0=Раздел=21, 1=Группа=96, 2=Позиция=1228, 3=Субпозиция=5612, 4=Лист=13279
```

### 4. Справочники: курсы, ставки, меры

Воркер сверяет справочники сам (см. выше). Вручную — тот же CLI:

```bash
docker compose exec app python -m feap.refsync status            # что и когда сверялось
docker compose exec app python -m feap.refsync sync ett          # nbkr | archive | remedies | ett
docker compose exec app python -m feap.refsync changes --pending # изменения ставок мер ЕЭК
docker compose exec app python -m feap.refsync approve ID --by ИМЯ
docker compose exec app python -m feap.refsync attest DATASET --by ИМЯ   # подпись эксперта
```

Новая мера ЕЭК или изменение её ставок помечается «на проверке»: ставки
разобраны из текста решения, поэтому до `approve` ставку меры вводит декларант.
Ручные справочники КР (льготы НДС, акциз, сбор, ЗСТ) без подписи
эксперта моложе `REFDATA_ATTESTATION_MAX_AGE_DAYS` дают предупреждение
`W-REF-ATTEST`. Подробно — [`docs/refdata_sync.md`](docs/refdata_sync.md).

### 5. Обновление номенклатуры с ЕЭК

```bash
python scripts/download/ett_pdfs.py        # Скачать 96 PDF
python scripts/parse/ett_nomenclature.py   # Пересобрать nomenclature.json
python scripts/parse/excel.py              # Если обновлён Excel ставок
python scripts/build/tree.py               # Пересборка tree.json

docker compose exec db psql -U feap -d feap \
  -c "TRUNCATE tnved_tree CASCADE; TRUNCATE tnved_opi;"
docker compose run --rm seed
```

### 6. RAG (пояснения — опционально)

Сейчас уровни L3/L4 используют пояснения через **прямую загрузку по коду**
(не RAG). Векторный поиск (`feap/rag/`) зарезервирован для будущих
прецедентов и судебных решений. Если нужно подготовить эмбеддинги впрок:

```bash
python scripts/download/psn_pdfs.py            # Скачать 97 PDF + правила
python scripts/parse/explanatory_pdfs.py       # PDF → JSON секций
python scripts/parse/notes_pdf.py              # Примечания к разделам/группам
python scripts/rag/generate_embeddings.py      # Voyage AI → embedding-колонка
```

## API

Базовый префикс: `/api/v1`.

### Авторизация (`/auth`, Track B1)

JWT (Bearer, HS256) + организации с ролями. Режим задаёт `AUTH_MODE`:

- **`optional`** (по умолчанию, dev): токен проверяется, если прислан; без
  токена работает прежнее поведение — заголовок `X-Org-Id` либо организация
  `default`, полный доступ. Ничего не ломается для существующих клиентов.
- **`required`**: все рабочие эндпоинты требуют `Authorization: Bearer <token>`
  (кроме `register`/`login`).

```
POST   /auth/register        — аккаунт + организация + токен ({email, password, name?, org_name?})
POST   /auth/login           — вход ({email, password, org_id?}); всегда generic 401
GET    /auth/me              — аккаунт, активная организация, все организации
POST   /auth/switch-org      — токен для другой своей организации
GET    /orgs/current/members            — участники (owner)
POST   /orgs/current/members            — добавить по email ({email, role}) (owner)
PATCH  /orgs/current/members/{acc_id}   — сменить роль (owner; последнего owner'а не снять)
DELETE /orgs/current/members/{acc_id}   — удалить (owner)
```

Роли: `viewer` (чтение и экспорт) < `declarant` (вся работа с ДТ и каталогом)
< `owner` (+ участники). Роль и членство перечитываются на каждом запросе —
исключение из организации действует мгновенно. Токен несёт активную
организацию; объекты чужих организаций неотличимы от несуществующих (404).
Пароли — argon2id; email нормализуется в нижний регистр.

### `POST /classify`

Запуск каскада по описанию товара.

```json
{
  "description": "Электрическая зубная щётка Oral-B с аккумулятором",
  "additional_info": {}
}
```

Возможные `status` в ответе:

| `status`      | Когда                                                          |
|---------------|----------------------------------------------------------------|
| `completed`   | Каскад прошёл до конца, заполнено `result`                     |
| `needs_input` | Каскад остановлен на уровне L0/L3/L4/L5, заполнено `partial`   |
| `error`       | Превышен лимит откатов / внутренняя ошибка, заполнено `error`  |

**Ответ `needs_input`:**

```json
{
  "session_id": "a1b2c3d4-...",
  "status": "needs_input",
  "partial": {
    "partial_code": "8509",
    "determined_to_level": 5,
    "missing_parameters": ["мощность электродвигателя"],
    "question": "Для выбора точного кода необходимо уточнить: ...",
    "questions": ["Укажите: мощность электродвигателя"],
    "classification_chain_so_far": [
      {"level": 1, "code": "XVI", "name": "...", "reasoning": "...", "confidence": 0.9},
      {"level": 2, "code": "85",  "name": "...", "reasoning": "...", "confidence": 0.85}
    ]
  }
}
```

`session_id` хранится в таблице `classification_sessions` (JSONB-снапшот
`CascadeState`) и используется эндпоинтом ниже для продолжения.

### `POST /classify/{session_id}/answer`

Продолжение каскада с ответами на уточняющие вопросы. Каскад возобновляется
не с нуля, а с уровня `stopped_at_level`.

```json
{
  "answers": {
    "мощность электродвигателя": "1.5 кВт",
    "назначение": "бытовой"
  }
}
```

Ответ имеет ту же структуру, что и `/classify` (`completed` /
`needs_input` / `error`).

Лимиты: `SESSION_MAX_ANSWERS` (по умолчанию 3) итераций уточнений на сессию,
`SESSION_TTL_MINUTES` (по умолчанию 30) — TTL сессии.

### `POST /classify/batch`

Массовая классификация N товаров. Тело запроса:

```json
{
  "items": [
    {"description": "Электрическая зубная щётка Oral-B", "additional_info": {}},
    {"description": "Кофемолка ручная керамическая",     "additional_info": {}}
  ],
  "mode": "auto"
}
```

Поле `mode`:

| `mode`  | Поведение                                                                  |
|---------|----------------------------------------------------------------------------|
| `sync`  | Параллельно через `asyncio.gather`, ответ в теле. Лимит — `BATCH_SYNC_MAX` |
| `async` | Создаётся `Job`, обработка в фоновом arq-воркере. Возвращается `job_id`    |
| `auto`  | `sync` если N ≤ `BATCH_SYNC_MAX`, иначе `async`                            |

Жёсткий лимит размера батча — `BATCH_ASYNC_MAX_ITEMS` (default 200).
Превышение → `413 Payload Too Large`.

**Sync-ответ (200 OK):**

```json
{
  "results": [
    {"position": 0, "status": "completed",   "result": {...}, "session_id": null},
    {"position": 1, "status": "needs_input", "session_id": "...", "partial": {...}}
  ]
}
```

**Async-ответ (200 OK с `job_id`):**

```json
{
  "job_id": "a1b2c3d4-...",
  "status": "pending",
  "total_items": 30,
  "poll_url":   "/api/v1/jobs/a1b2c3d4-...",
  "items_url":  "/api/v1/jobs/a1b2c3d4-.../items",
  "events_url": "/api/v1/jobs/a1b2c3d4-.../events"
}
```

### `GET /jobs/{job_id}`

Метаданные job'а + агрегированный прогресс
(`total/pending/running/completed/failed/needs_input/cancelled`).

Финальные статусы: `completed`, `needs_input` (≥1 item ждёт ответа),
`partial` (часть упала, часть успешна), `failed`, `cancelled`.

### `GET /jobs/{job_id}/items?status=needs_input&limit=100&offset=0`

Список item'ов с фильтром по статусу и пагинацией. Каждый item содержит
`result` (если `completed`), `partial` + `session_id` (если `needs_input`),
или `error` (если `failed`).

### `POST /jobs/{job_id}/items/{item_id}/answer`

Ответ на уточнения для одного item'а:

```json
{ "answers": {"мощность": "1.5 кВт"} }
```

Inline-resume: вызывает `orchestrator.resume(session_id, answers)`,
обновляет item, пересчитывает агрегаты job'а, отдаёт результат.

### `POST /jobs/{job_id}/answers`

Батч-ответ для нескольких зависших позиций сразу (UI-friendly):

```json
{
  "answers": [
    {"item_id": "...", "answers": {"мощность": "1.5 кВт"}},
    {"item_id": "...", "answers": {"материал": "хлопок 100%"}}
  ]
}
```

### `GET /jobs/{job_id}/events`

**Server-Sent Events** stream — live прогресс job'а через Redis pub/sub.
События: `snapshot` (начальный), `item_done`, `item_needs_input`,
`item_failed`, `progress`, `finished`, `ping` (heartbeat каждые
`SSE_HEARTBEAT_S`). При недоступности Redis — автоматический polling-fallback.

### `DELETE /jobs/{job_id}`

Отмена job'а: помечает все pending-items как `cancelled`, job переходит
в `cancelled`. Уже `running` items штатно дорабатывают (cooperative shutdown).

### `POST /ocr/jobs`

Загрузка 1..N документов (PDF / JPEG / PNG / TIFF / WEBP). Multipart:

```
files:          бинарные файлы (обязательно ≥1, не более OCR_MAX_FILES_PER_JOB)
auto_classify:  "true" | "false"  — авто-запуск каскада после OCR (default false)
```

Ответ `202`:
```json
{
  "ocr_job_id": "...",
  "status": "pending",
  "files_count": 2,
  "auto_classify": false,
  "poll_url": "/api/v1/ocr/jobs/..."
}
```

Пайплайн в arq:
1. `extracting` — каждый файл → POST `ocr.trade.kg/ocr/process` → raw text;
2. `structuring` — один LLM-вызов (level 98, medium) → `ProductCard[]`;
3. (опц.) `auto_classify=True` → создаётся `classification_job` c `parent_ocr_job_id`
   и `ocr_jobs.linked_classification_job_id`, далее стандартный batch-pipeline.

Подробности: [`docs/ocr_integration.md`](docs/ocr_integration.md).

### `GET /ocr/jobs/{ocr_job_id}`

Статус + метаданные файлов + `extraction` (сырой текст по файлам, с warning если
OCR отдал mojibake) + `products` (извлечённые товарные карточки, если `status=completed`)
+ `linked_classification_job_id` (если был запущен каскад).

### `DELETE /ocr/jobs/{ocr_job_id}`

Отмена не-терминального OCR-job'а.

### `GET /tnved/tree?level=0` или `?parent_code=...`

Навигация по дереву. По умолчанию возвращает 21 раздел.

### `GET /tnved/lookup/{code}`

Полная справка по 10-значному коду без LLM:

- `duty_rate` — ставка ЕТТ ЕАЭС
- `vat` — ставка НДС КР с учётом безусловных льгот (НК КР ст. 289, ПКМ № 816
  прил. 1), по умолчанию `VAT_RATE_DEFAULT` (12%); `vat.conditional` — льготы
  0% при целевом назначении (ПКМ № 816 прил. 2, № 249, № 264) — применяются
  только по выбору декларанта (`ShipmentItemIn.vat_benefit`)
- `excise` — акциз КР (НК КР ст. 336), если применим
- `unit_primary` / `unit_secondary` — единицы измерения
- `ntm` — сводка мер НТР по совпадению кода (см. ниже)
- `trade_remedies` — действующие меры защиты рынка ЕАЭС (антидемпинговые,
  специальные, компенсационные) по коду, со ставками по странам/производителям;
  статус всегда `may_apply` (товар должен подпадать под описание меры)
- `customs_fee` — правило сбора за таможенные операции (п. 38 ПП КР № 79)

Query-параметры: `origin` (ISO-2) — фильтр мер по стране происхождения,
`on_date` — дата, на которую нужны ставки и льготы.

### `GET /reference/trade-agreements`

Торговые режимы ЕАЭС по странам происхождения (ЗСТ с Вьетнамом, Сербией,
Ираном, ОАЭ; временное соглашение с Монголией; подписанные, но не действующие).
Графики ставок не хранятся — преференциальную ставку вводит декларант.

### `GET /reference/trade-remedies?code=&origin=&on_date=`

Реестр мер защиты рынка ЕАЭС (антидемпинговые, специальные, компенсационные):
применяемые и приостановленные, не истёкшие на дату. `code` — префикс кода
ТН ВЭД (2–10 цифр), `origin` — страна происхождения (ISO-2). Это справочник:
подпадает ли товар под меру, решает декларант.

### `GET /reference/data-status`

Источник, расписание и дата последней сверки каждого справочника (курсы НБКР,
ЕТТ, меры ЕЭК, ручные справочники КР), до какой даты гарантированы данные,
ошибки сверки и число изменений, ждущих подтверждения. Открыт без входа.

### `GET /tnved/code/{code}`

Базовые поля узла дерева (имя, уровень, ставка ЕТТ, число потомков).

### `GET /ntm/{code}`

Все потенциально применимые меры НТР для 10-значного кода
(*без* LLM-верификации). Все статусы — `may_apply`. Подходит для общего обзора.

### `POST /ntm/verify`

LLM-верификация **двойного соответствия** (код + описание товара).
Для каждой меры с непустым квалификатором LLM сопоставляет описание товара
с условием НПА и возвращает один из статусов: `applies`, `does_not_apply`,
`uncertain`. Меры без квалификатора автоматически получают `applies` по
совпадению кода.

```json
{
  "code": "8509800000",
  "product_description": "Электрическая зубная щётка, 3.7V, аккумулятор Li-Ion"
}
```

Подробности модуля: [`docs/ntm_implementation.md`](docs/ntm_implementation.md).

### Расчёт по товару и паспорт товара (`/calc`)

Расчёт партии без досье: из параметров строится временное досье из одной
позиции и прогоняется через тот же сборщик, что и проект ДТ, поэтому суммы
совпадают с проектом ДТ. LLM в расчёте нет.

```
POST /calc                       — платежи и себестоимость партии (без входа)
POST /calc/passport.pdf          — PDF паспорта товара из расчёта (без входа)
GET  /catalog/{id}/passport.pdf  — PDF паспорта записи каталога (организация)
POST /calc/from-image            — фото / скриншот (до 4 изображений по 8 МБ) → карточка товара (LLM)
```

```json
{
  "hs_code": "8509800000",
  "description": "Электрическая зубная щётка",
  "origin_country": "CN",
  "price": 1200, "currency": "USD", "incoterms": "FOB",
  "freight_to_border": 300,
  "qty": 400, "qty_unit": "шт", "net_kg": 120, "gross_kg": 150,
  "costs": [{"kind": "broker", "amount": 4000, "currency": "KGS"}]
}
```

Ответ: таможенная стоимость, строки платежей (пошлина, акциз, НДС, сбор,
пошлины защиты рынка), курс НБКР на `rate_date`, себестоимость ввоза — всего,
без НДС и за единицу, — findings и `missing_parameters`. Не хватает данных
(вес для комбинированной ставки, решение по мере защиты рынка, курс на дату) —
`status=needs_input`, себестоимость не считается. Блок `refdata` — источник
и дата сверки каждого справочника, на котором построен расчёт.

Паспорт товара хранится в каталоге (`product_catalog.passport`, миграция 013):
параметры расчёта и цепочка классификации. Спецификация интерфейса —
[`docs/frontend_spec_v3_1_calc.md`](docs/frontend_spec_v3_1_calc.md).

### Досье поставки и проект ДТ (`/shipments`, `/dt-drafts`)

Детерминированное **ДТ-ядро** (`src/feap/dt/`, без LLM): досье поставки →
расчёт таможенной стоимости (Incoterms, распределение фрахта), графа 47
(пошлина ЕТТ всех видов ставок / акциз / НДС), ФЛК-проверки → версионируемый
проект ДТ → экспорт XLSX / PDF.

```
GET    /shipments                    — список досье организации
POST   /shipments                    — создать досье (+позиции; авто-коды из каталога по SKU)
GET    /shipments/{id}               — досье с позициями
PUT    /shipments/{id}               — обновить (позиции заменяются целиком)
DELETE /shipments/{id}
POST   /shipments/{id}/clone         — копия досье (шапка+позиции, без драфтов)
POST   /shipments/{id}/classify      — классифицировать позиции без кода (batch-job,
                                       ?force=true — переклассифицировать все)
POST   /shipments/{id}/dt-draft      — собрать проект ДТ (assemble+calc+ФЛК)
GET    /dt-drafts/{id}               — графы + findings
GET    /dt-drafts/{id}/export.xlsx   — файл «по графам» для переноса в АРМ «Брокер»
GET    /dt-drafts/{id}/export.pdf    — печатная форма с водяным знаком «ПРОЕКТ»
GET    /dt-drafts/{id}/export.xml    — XML (структура R.055-draft, XSD-хук)
POST   /shipments/{id}/documents/{doc_id}/verify-permit — проверка разрешительного (TULPAR)
```

`POST /shipments/{id}/classify` создаёт стандартный batch-job
(`job_type=shipment_classify`, прогресс — `GET /jobs/{job_id}`); по завершении
каждого item'а код пишется обратно в позицию досье (`classification_ref =
job_item:{id}`), ручные коды без `force` не перезаписываются.

**Каталог товаров** — память компании «SKU → утверждённый код». При
создании/обновлении досье позиции без кода получают код из каталога
автоматически (`classification_ref = catalog:{id}`, `usage_count++`).
Результаты LLM попадают в каталог только через явный импорт (акт утверждения):

```
GET    /catalog                      — список/поиск (q=)
GET    /catalog/suggest?q=           — подсказки (только с утверждённым кодом)
POST   /catalog                      — upsert по (организация, sku)
DELETE /catalog/{id}
POST   /catalog/import-from-shipment/{id}?approved_by=  — утвердить коды из досье
```

Нехватка данных (вес нетто для комбинированной ставки, курс НБКР, доп.
единица) → `status=needs_input` + `missing_parameters`, суммы не занижаются
молча. Курсы НБКР: `python scripts/fetch/nbkr_rates.py` (ежедневно).
Организация и роль — из Bearer-токена (см. «Авторизация»); в dev-режиме
без токена — `X-Org-Id` либо `default`.
PDF требует TTF с кириллицей: автопоиск (Arial/DejaVu) или `DT_PDF_FONT_PATH`.

### SGR-слой досье (Фаза 2): документы, кросс-сверка, графа 31, советник, fixer

LLM-модули **по краям** детерминированного ядра (`dt/extractors/`,
`dt/crosscheck.py`, `dt/describe31.py`, `dt/advisor.py`, `dt/fixer.py`):
извлекают, объясняют и предлагают — деньги по-прежнему считает только код.
Все LLM-эндпоинты требуют роль `declarant`+ и метерятся в `usage_events`.

```
GET    /shipments/{id}/documents                — документы досье
POST   /shipments/{id}/documents                — привязать: {text} ИЛИ {ocr_job_id, file_index}
DELETE /shipments/{id}/documents/{doc_id}
POST   /shipments/{id}/documents/{doc_id}/extract?kind=   — типизация + извлечение
POST   /shipments/{id}/crosscheck               — сверка досье с документами
POST   /shipments/{id}/items/{position}/describe31 — предложить текст графы 31
POST   /shipments/{id}/advise                   — риск-советник
POST   /dt-drafts/{id}/fix-suggestions          — предложения правок по findings
```

Harness-контроли на каждом модуле (см. `docs/dt_core_dev_plan.md` §4):

- **Извлечение** (`extract`): типизация (уровень 90, Routing) с порогом
  уверенности `DT_DOCTYPE_CONFIDENCE_MIN` — ниже порога `needs_kind`, тип
  выбирает человек (`?kind=invoice|packing|cmr|contract|cert_origin`);
  извлечение полей (уровень 91, Cascade по типу); итоги пересчитываются
  кодом — Σ строк vs итог документа → проверки `D-xx` со статусом
  `mismatch`, не тихое доверие. Текст сканируют инъекционные сенсоры
  (документы = данные, не инструкции). Результат — в
  `shipment_documents.extracted` (JSONB, трейс и датасет).
- **Кросс-сверка**: числа сверяет только код — правила `X-01..X-06`
  (итог инвойса vs Σ цен, валюта, веса упаковочного/CMR vs позиции, места,
  Incoterms) с severity `warning`; они же автоматически попадают в findings
  каждого нового драфта. LLM (уровень 92) только нечётко сопоставляет
  стороны и строки инвойса с позициями через `match_confidence` — ниже
  `DT_MATCH_CONFIDENCE_MIN` = «не сопоставлено», а не догадка.
- **Графа 31** (уровень 93): факты собирает код (позиция, классификация,
  каталог по SKU, строки документов с точным SKU); grounding-валидатор
  требует `facts_used` ⊆ выданных id и запрещает числа, которых нет в
  фактах; отклонение → retry с фидбеком (лимит `DT_G31_MAX_REJECTIONS`),
  после лимита — `accepted=false` с причинами. Только предложение:
  применяет человек обычным PUT.
- **Советник** (уровень 94): пороговые сигналы считает код (цена/кг-выбросы
  против медианы `DT_PRICE_OUTLIER_FACTOR`, нет веса нетто, нетто=брутто,
  низкий confidence классификации); LLM формулирует объяснение +
  рекомендацию + evidence и оценивает соответствие описания коду (31↔33).
  Ответы по невыданным сигналам/позициям отбрасываются.
- **Fixer** (уровень 95): по каждому finding — `propose_value` (whitelist
  редактируемых полей) | `ask_user` | `cannot_fix`; каждое предложение
  верифицируется повторным прогоном сборки+ФЛК (`verification.verified` —
  finding исчез и новых ошибок нет). Автоприменения нет — человек правит
  досье сам.

### Форматы и жёсткие проверки (Фаза 3)

- **Классификаторы Решения 378** — таблица `ref_classifiers` (миграция 011),
  наполнение `python scripts/seed/classifiers.py`: Incoterms, виды
  транспорта, процедуры, методы ОС — verified; виды документов/платежей,
  характер сделки — `verified=false` (TODO-verify по реальной ДТ КР).
  Страны/валюты сознательно не сидируются (формат проверяют схема и F-08).
- **Графы 24/36/44** — `deal_nature` в шапке досье, `preference` на позиции;
  графа 44 собирается из документов досье автоматически (kind → код вида
  документа, `DOC_KIND_CODES`), включая статус TULPAR-проверки.
- **Полный ФЛК**: F-09 (коды по классификаторам; не загружены → одно
  info-предупреждение, не блокировка), F-10 (самопроверка арифметики графы
  47: адвалорные ставки, база НДС = ТС+пошлина+акциз, сходимость итогов),
  F-13 (преференция → подтверждающий документ в 44), F-14 (меры НТР по коду →
  разрешительный в 44; warning — применимость меры не верифицирована),
  F-15 (даты документов; контракт раньше инвойса), W-TULPAR (плохой статус
  проверки разрешительного).
- **XML-экспорт** (`export.xml`) — предварительная структура R.055-draft
  (элементы = графы 1:1, версия в `structureVersion` из
  `DT_XML_STRUCTURE_VERSION`); официальный альбом Решения ЕЭК № 75 и XSD в
  репозиторий не входят — финальный маппинг подтверждается пилотом загрузки
  в АРМ «Брокер»/KEDEN. XSD-хук: задайте `DT_XML_XSD_PATH` + `pip install
  xmlschema` — невалидный документ вернёт 422 со списком ошибок.
- **TULPAR** (`verify-permit`) — проверка разрешительных (kind `permit` /
  `cert_origin`): детерминированная проверка формата номера всегда; поиск по
  публичным реестрам swis2.trade.kg — при заданном `TULPAR_SEARCH_URL`
  (API реестров не документирован, клиент за узким интерфейсом). Результат
  кэшируется (`TULPAR_CACHE_HOURS`), пишется в `extracted.permit_check` и
  подхватывается графой 44 и W-TULPAR.

### Тарифные меры и изоляция организаций (миграция 012)

- **Сбор за таможенные операции** (`feap/tariff/fees.py`) — 0,4% от общей
  таможенной стоимости ДТ, не менее 5 и не более 2500 расчётных показателей
  (п. 38 ПП КР № 79 в ред. ПКМ № 349/406/444). Режим — `DT_CUSTOMS_FEE_MODE`.
- **Меры защиты рынка ЕАЭС** (`feap/tariff/remedies.py`, таблица
  `trade_remedies`) — снимок открытого реестра ЕЭК
  (`scripts/fetch/eaeu_remedies.py` → `data/trade_remedies_seed.json` →
  `scripts/seed/trade_remedies.py`). В проекте ДТ мера, совпавшая по коду и
  стране происхождения, требует решения декларанта
  (`ShipmentItemIn.remedy_decisions`: `applies | not_applicable | exempt`);
  без решения — `needs_input`. Индивидуальная ставка подбирается по
  `manufacturer`; строка графы 47 — код 2050 (антидемпинговая), 2040/2060.
- **ЗСТ** (`feap/tariff/agreements.py`, таблица `trade_agreements`) —
  преференциальная ставка (`preferential_duty_rate`) применяется только при
  действующем соглашении, коде в графе 36 и сертификате происхождения.
- **НДС 0% по ПКМ № 816/249/264** (`scripts/seed/vat_benefits.py`) —
  безусловные ставки с сезонными окнами и условные льготы (`vat_benefit`).
  Все ставки и льготы берутся на дату расчёта досье.
- **ФЛК**: F-16 (ставка ЗСТ не применима), F-17 (неприменимая льгота НДС),
  W-FTA, I-EAEU, W-REMEDY-EXEMPT, I-REMEDY-NA, W-REMEDY-VAT (учёт пошлин защиты
  рынка в базе НДС — ст. 310 НК КР прямо их не называет), W-VAT-COND, I-VAT-COND.
- **Изоляция организаций**: `org_id` у задач классификации, OCR-задач и
  сессий уточнений; `/jobs/*`, `/ocr/jobs/*`, `/classify/{session}/answer` и
  привязка OCR-документа к досье для чужой организации отвечают 404. SSE
  (`/jobs/{id}/events`) принимает `?access_token=` — `EventSource` не умеет
  заголовки.

Документы: [`docs/dt_core_dev_plan.md`](docs/dt_core_dev_plan.md) (план и
архитектура), [`docs/dt_draft_spec.md`](docs/dt_draft_spec.md) (спецификация),
[`docs/product_vision_v3.md`](docs/product_vision_v3.md) (видение v3),
[`docs/frontend_spec_v3_ia.md`](docs/frontend_spec_v3_ia.md) (дельта-спека UI).

## Локальная разработка (без Docker)

```bash
python -m venv venv
source venv/bin/activate    # Windows (Git Bash): source venv/Scripts/activate
pip install -e ".[dev]"

docker compose up -d db redis   # PostgreSQL и Redis отдельно
alembic upgrade head

# Полный data-pipeline (один раз):
python scripts/download/ett_pdfs.py
python scripts/parse/ett_nomenclature.py
python scripts/parse/excel.py
python scripts/parse/opi.py
python scripts/parse/units.py
python scripts/build/tree.py
python scripts/seed/db.py               # + классификаторы, соглашения, меры, НДС 0%
python scripts/seed/vat_exemptions.py
python scripts/seed/excise_rates.py

# Справочники: курсы НБКР, реестр мер ЕЭК, ставки ЕТТ (воркер делает это сам)
python -m feap.refsync sync nbkr
python -m feap.refsync sync remedies
python -m feap.refsync sync ett

# Сервер (single-product /classify работает сразу)
uvicorn feap.main:app --reload

# Worker для batch-классификации — отдельным процессом:
arq feap.jobs.worker.WorkerSettings

# Если не хочется поднимать Redis для smoke-тестов /classify/batch:
JOBS_BACKEND=inprocess uvicorn feap.main:app --reload
# В этом режиме батчи выполняются как asyncio-таски в самом FastAPI-процессе.
# Для production — только JOBS_BACKEND=arq.

# Тесты
pytest
```

## Скрипты подготовки данных

`scripts/` разбит на 6 подпапок. Полный pipeline:

```
download/  →  parse/  →  build/  →  seed/
                                       │
                          fetch/ (внешние реестры), (опц.) rag/
```

Регулярное обновление курсов, ставок ЕТТ и мер ЕЭК делает `feap.refsync`
(воркер или `python -m feap.refsync`); скрипты `fetch/` остались для разовой
загрузки снимков.

| Папка       | Скрипт                          | Что делает                                                         |
|-------------|---------------------------------|--------------------------------------------------------------------|
| `download/` | `ett_pdfs.py`                   | Скачивает 96 PDF номенклатуры ЕТТ с eec.eaeunion.org              |
| `download/` | `psn_pdfs.py`                   | Скачивает 97 PDF пояснений + `pravila.pdf` (ОПИ)                  |
| `parse/`    | `ett_nomenclature.py`           | PDF ЕТТ → `nomenclature.json` (имена + виртуальные узлы)          |
| `parse/`    | `excel.py`                      | TWS Excel → `leaves.json` (13 279 листьев со ставками)            |
| `parse/`    | `notes_pdf.py`                  | PDF ЕТТ → `notes.json` (примечания к разделам/группам/субпозициям)|
| `parse/`    | `explanatory_pdfs.py`           | PDF пояснений → `explanatory_notes.json` (секции по позициям)     |
| `parse/`    | `opi.py`                        | Хардкод ОПИ → `opi_rules.json`                                    |
| `parse/`    | `units.py`                      | sudact.ru → `units.json` (доп. единицы измерения)                 |
| `build/`    | `tree.py`                       | `nomenclature.json + leaves.json` → `tree.json` (20 236 узлов)    |
| `seed/`     | `db.py`                         | Главный seed: дерево, ОПИ, примечания, пояснения, единицы, НТР    |
| `seed/`     | `ntm_types.py`                  | 13 справочных типов НТР (используется `db.py` через импорт)        |
| `seed/`     | `ntm_data.py`                   | 36 мер НТР из `data/ntm_seed.json` (используется `db.py`)          |
| `seed/`     | `vat_exemptions.py`             | Освобождения от НДС КР (НК КР ст. 289)                            |
| `seed/`     | `vat_benefits.py`               | НДС 0% по ПКМ № 816/249/264 (сезонные окна, условные льготы)      |
| `seed/`     | `excise_rates.py`               | Ставки акциза КР (НК КР ст. 336)                                  |
| `seed/`     | `classifiers.py`                | Классификаторы Решения 378 (upsert; виды платежей сверены)        |
| `seed/`     | `trade_agreements.py`           | Торговые режимы ЕАЭС из `data/trade_agreements_seed.json`         |
| `seed/`     | `trade_remedies.py`             | Меры защиты рынка из `data/trade_remedies_seed.json` (upsert)     |
| `fetch/`    | `eaeu_remedies.py`              | Реестр мер ЕЭК (remedies.eaeunion.org) → `trade_remedies_seed.json` |
| `fetch/`    | `nbkr_rates.py`                 | Ежедневные курсы НБКР → `exchange_rates`                          |
| `seed/`     | `precedents.py`                 | Снимок сборника предварительных решений ЕАЭС → `classification_precedents` |
| `seed/`     | `reference_patch.py`            | Проверенный патч имён `tnved_tree` из `data/reference_patches/`   |
| `rag/`      | `generate_embeddings.py`        | Voyage AI → колонка `embedding` (зарезервировано)                 |

## Переменные окружения

### Инфраструктура

| Переменная          | Описание                          | По умолчанию    |
|---------------------|-----------------------------------|-----------------|
| `POSTGRES_USER`     | Пользователь PostgreSQL           | `feap`          |
| `POSTGRES_PASSWORD` | Пароль PostgreSQL                 | — (обязательно) |
| `POSTGRES_DB`       | Имя базы данных                   | `feap`          |
| `POSTGRES_PORT`     | Внешний порт PostgreSQL           | `5432`          |
| `APP_PORT`          | Внешний порт приложения           | `8000`          |
| `DATABASE_URL`      | URL подключения (для локальной разработки) | `postgresql+asyncpg://feap:feap@localhost:5432/feap` |

### OpenRouter (LLM)

| Переменная          | Описание                                                | По умолчанию                            |
|---------------------|---------------------------------------------------------|-----------------------------------------|
| `OPENROUTER_API_KEY`| API-ключ OpenRouter                                     | — (обязательно)                         |
| `MODEL_LIGHT`       | Тир light (L0, L1, L5, NTM verify)                      | `anthropic/claude-haiku-4-5-20251001`   |
| `MODEL_MEDIUM`      | Тир medium (L2, L4)                                     | `anthropic/claude-sonnet-4-6`           |
| `MODEL_HEAVY`       | Тир heavy (L3 — позиция)                                | `anthropic/claude-opus-4-6`             |
| `LEVEL{N}_MODEL`    | Полный override для уровня N (0–5, 99 — NTM verify)     | — (fallback на тир)                     |
| `LEVEL97_MODEL`     | Фото / скриншот → карточка товара (нужна vision-модель) | — (fallback на `MODEL_MEDIUM`)          |

### Voyage AI (зарезервировано)

| Переменная             | Описание                       | По умолчанию    |
|------------------------|--------------------------------|-----------------|
| `VOYAGE_API_KEY`       | API-ключ Voyage AI             | — (опционально) |
| `VOYAGE_MODEL`         | Модель эмбеддингов             | `voyage-3`      |
| `VOYAGE_EMBEDDING_DIM` | Размерность вектора            | `1024`          |

### Каскад / сессии / налоги

| Переменная              | Описание                                           | По умолчанию |
|-------------------------|----------------------------------------------------|--------------|
| `CASCADE_MAX_BACKTRACK` | Макс. количество откатов на запрос                 | `5`          |
| `SESSION_TTL_MINUTES`   | TTL сессии уточнений                               | `30`         |
| `SESSION_MAX_ANSWERS`   | Макс. количество итераций уточнений                | `3`          |
| `VAT_RATE_DEFAULT`      | Ставка НДС КР по умолчанию (если нет освобождения) | `12%`        |
| `CASCADE_PRECEDENTS`    | Прецеденты-предрешения ЕАЭС как кандидаты на L3    | `false`      |
| `PRECEDENTS_CANDIDATES` / `PRECEDENTS_SHOWN` | Сколько похожих решений дают кандидатов / видит L3b | `10` / `5` |

### Справочники (`feap.refsync`)

| Переменная                          | Описание                                                          | По умолчанию |
|-------------------------------------|-------------------------------------------------------------------|--------------|
| `REFDATA_GUARD`                     | `enforce` — нет гарантии свежести → `needs_input`; `warn` — только предупреждение (dev без интернета) | `enforce` |
| `REFDATA_EEC_GUARANTEE_DAYS`        | Гарантия после сверки мер ЕЭК, дней                               | `7`          |
| `REFDATA_ETT_GUARANTEE_DAYS`        | Гарантия после сверки ЕТТ, дней                                   | `3`          |
| `REFDATA_ATTESTATION_MAX_AGE_DAYS`  | Возраст подписи эксперта ручного справочника, после — `W-REF-ATTEST` | `45`     |
| `REFDATA_FX_ON_DEMAND_AFTER_S`      | Курса на дату нет, а сверка старше — опросить НБКР во время расчёта | `600`      |
| `REFDATA_ALERT_TELEGRAM_BOT_TOKEN` / `REFDATA_ALERT_TELEGRAM_CHAT_ID` | Оповещения о сбоях сверки в Telegram (лог — всегда) | `""` |
| `NBKR_WEEKLY_URL`, `NBKR_ARCHIVE_URL`, `EEC_ETT_PAGE_URL`, `EAEU_REMEDIES_URL` | Источники справочников | официальные адреса |

### Redis / job-система

| Переменная                  | Описание                                                          | По умолчанию           |
|-----------------------------|-------------------------------------------------------------------|------------------------|
| `REDIS_URL`                 | DSN Redis для арq и pub/sub                                       | `redis://redis:6379/0` |
| `JOBS_BACKEND`              | `arq` (production) или `inprocess` (local dev без Redis)          | `arq`                  |
| `WORKER_REPLICAS`           | Кол-во worker-контейнеров (compose scale)                         | `2`                    |
| `WORKER_MAX_JOBS`           | Макс. одновременных тасков в одном воркере                        | `16`                   |
| `WORKER_JOB_TIMEOUT_S`      | Hard-timeout одного арq-таска                                     | `3600`                 |
| `WORKER_MAX_TRIES`          | Макс. попыток упавшего таска                                      | `1`                    |
| `WORKER_HEALTH_CHECK_S`     | Интервал арq health-check                                         | `30`                   |

### Конкурентность и лимиты LLM

| Переменная                  | Описание                                                          | По умолчанию |
|-----------------------------|-------------------------------------------------------------------|--------------|
| `LLM_MAX_CONCURRENT`        | Per-process semaphore на одновременные LLM-вызовы                 | `8`          |
| `LLM_RATE_LIMIT_PER_MIN`    | RPM-бюджет на ключ OpenRouter (`0` = без лимита)                  | `0`          |
| `LLM_RATE_LIMITER_BACKEND`  | `local` (per-process) / `redis` (распределённый)                  | `local`      |

### Batch / TTL

| Переменная                  | Описание                                                          | По умолчанию |
|-----------------------------|-------------------------------------------------------------------|--------------|
| `BATCH_SYNC_MAX`            | Макс. items в `mode=sync` (без очереди)                           | `5`          |
| `BATCH_ASYNC_MAX_ITEMS`     | Жёсткий лимит размера batch (защита от DoS) — иначе `413`         | `200`        |
| `JOB_RESULT_TTL_HOURS`      | TTL хранения завершённых job'ов в Postgres                        | `72`         |
| `JOB_EVENTS_RETENTION_HOURS`| TTL таблицы событий                                               | `24`         |
| `STUCK_ITEMS_RESET_AFTER_S` | После какой «тишины» `running` item возвращается в `pending`      | `900`        |
| `SSE_HEARTBEAT_S`           | Интервал heartbeat в SSE                                          | `15`         |

### Авторизация / ДТ-ядро

| Переменная               | Описание                                                             | По умолчанию |
|--------------------------|----------------------------------------------------------------------|--------------|
| `AUTH_MODE`              | `optional` (dev: токен не обязателен) \| `required`                  | `optional`   |
| `AUTH_SECRET`            | Секрет подписи JWT (HS256, ≥32 байт). Пусто в `required` — ошибка    | `""` (dev-секрет) |
| `AUTH_TOKEN_TTL_MINUTES` | Время жизни access-токена                                            | `1440` (24 ч) |
| `DT_CUSTOMS_FEE_MODE`    | Сбор за таможенные операции: `percent` (0,4% ТС, 5–2500 РП) \| `fixed` \| `off` | `percent` |
| `DT_CUSTOMS_FEE_KGS`     | Сумма сбора для режима `fixed`, сом                                  | `""`         |
| `DT_CALC_INDEX_KGS`      | Расчётный показатель КР, сом (база мин./макс. сбора)                 | `100`        |
| `DT_VAT_INCLUDE_REMEDY_DUTIES` | Включать антидемпинговые/спец./компенс. пошлины в базу НДС (ФЛК всегда предупреждает W-REMEDY-VAT) | `false` |
| `NBKR_RATES_URL`         | Ежедневный XML курсов НБКР                                           | `https://www.nbkr.kg/XML/daily.xml` |
| `DT_PDF_FONT_PATH`       | TTF с кириллицей для PDF (пусто = автопоиск Arial/DejaVu)            | `""`         |
| `DT_PDF_FONT_BOLD_PATH`  | Жирное начертание (пусто = автопоиск / regular)                      | `""`         |
| `DT_DOCTYPE_CONFIDENCE_MIN` | Порог уверенности типизации документа; ниже → `needs_kind`        | `0.6`        |
| `DT_MATCH_CONFIDENCE_MIN`   | Порог сопоставления сущностей; ниже → «не сопоставлено»           | `0.6`        |
| `DT_G31_MAX_REJECTIONS`     | Сколько раз перегенерировать графу 31 после отклонения валидатором | `2`         |
| `DT_PRICE_OUTLIER_FACTOR`   | Во сколько раз цена/кг должна отклониться от медианы для сигнала  | `4.0`        |
| `LEVEL90_MODEL`..`LEVEL95_MODEL` | Override моделей SGR-слоя ДТ (типизация 90, извлечение 91, сверка 92, графа 31 — 93, советник 94, fixer 95) | tier-fallback |
| `DT_XML_STRUCTURE_VERSION`  | Версия структуры XML-экспорта (атрибут `structureVersion`)        | `R.055-draft/1` |
| `DT_XML_XSD_PATH`           | Путь к официальному XSD (нужен `pip install xmlschema`); пусто = без валидации | `""` |
| `TULPAR_SEARCH_URL`         | URL поиска по реестрам swis2.trade.kg; пусто = только формат-проверка | `""`     |
| `TULPAR_TIMEOUT_S`          | Timeout запроса к реестру                                          | `20`         |
| `TULPAR_CACHE_HOURS`        | Свежесть кэша проверки разрешительного                             | `24`         |

### OCR-провайдер

| Переменная               | Описание                                                     | По умолчанию |
|--------------------------|--------------------------------------------------------------|--------------|
| `OCR_PROVIDER_URL`       | URL внутреннего OCR-сервиса (`/ocr/process`)                 | `http://192.168.250.44:8088/ocr/process` |
| `OCR_PROVIDER_TIMEOUT_S` | HTTP-timeout одного вызова (на крупные PDF)                  | `300`        |
| `OCR_MAX_FILE_MB`        | Лимит размера одного файла                                   | `25`         |
| `OCR_MAX_FILES_PER_JOB`  | Макс. файлов в одном OCR-job'е                               | `10`         |
| `OCR_RESULT_TTL_HOURS`   | TTL хранения OCR-job'ов в БД                                 | `72`         |
| `OCR_UPLOAD_DIR`         | Директория хранения загруженных файлов (shared volume)       | `data/ocr_uploads` |
| `OCR_ALLOWED_MIME`       | Разрешённые Content-Type через запятую                       | `application/pdf,image/jpeg,image/png,image/tiff,image/webp` |
| `LEVEL98_MODEL`          | Override модели для OCR-структурайзера (raw text → ProductCard[]) | fallback на `MODEL_MEDIUM` |

## Дополнительная документация

Продукт и рынок:

- `docs/product_vision_v3.md` — видение продукта: паспорт товара и досье
  поставки, входы для разных участников, релизы
- `docs/market_research_kg_2026_10.md` — рынок ВЭД КР и соседей, участники,
  каналы подачи ДТ
- `docs/product_vision_v2.md` — предыдущая версия (рабочее место декларанта;
  монетизация и юнит-экономика)
- `docs/frontend_spec_v3_ia.md`, `docs/frontend_spec_v3_1_calc.md` — спецификации интерфейса

Техническое:

- `CLAUDE.md` — детальная архитектура каскада и контекст для LLM-агентов
- `docs/refdata_sync.md` — обновление справочников и гарантии свежести
- `docs/benchmark_v2_design.md` — как замеряется качество классификации
- `docs/dt_core_dev_plan.md` — план и архитектура ДТ-ядра (`feap.dt`)
- `docs/dt_draft_spec.md` — спецификация «Досье поставки → Проект ДТ»
- `docs/kg_customs_filing_research.md` — как подаётся ДТ в КР (системы, форматы)
- `docs/async_architecture.md` — ТЗ по job-системе (arq + Redis + SSE)
- `docs/ocr_integration.md` — модуль OCR (ocr.trade.kg + LLM-структуризатор)
- `docs/ntm_implementation.md` — модуль НТР
- `docs/ett_pdf_migration.md`, `docs/naming_problem.md` — pipeline дерева
- `docs/v27_context_engineering.md` — оптимизация контекста L4/L5
- `docs/structured_output_providers.md` — стратегии structured output

## Лицензия

Проприетарный проект. Все права защищены.
