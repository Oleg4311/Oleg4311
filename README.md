## Проекты

Проекты первой таблицы выложены с тестами и CI. У большинства есть релиз и, где это уместно, живая демо-страница или отчёт. Файлы сборки в релизах снабжены подтверждением происхождения (`gh attestation verify`), чаще всего вместе с файлом контрольных сумм.

| Проект | Что это | Стек | Демо |
|---|---|---|---|
| [ru-kit](https://github.com/Oleg4311/ru-kit) | Русская локаль без зависимостей: числа и суммы прописью, склонение по числу, проверка ИНН/СНИЛС/ОГРН, транслитерация, телефоны. `npm i @oleg4311/ru-kit` | TypeScript | [песочница](https://oleg4311.github.io/ru-kit/) |
| [contract-impact-board](https://github.com/Oleg4311/contract-impact-board) | Кого заденет изменение API: две схемы OpenAPI + карта потребителей → затронутые поля, команды и сервисы; результаты сверены с oasdiff | TypeScript | [доска](https://oleg4311.github.io/contract-impact-board/) |
| [byo-regex-engine](https://github.com/Oleg4311/byo-regex-engine) | Движок регулярных выражений с нуля: байткод, Pike VM за линейное время, откат для сравнения; сверен с крейтом `regex` на случайных шаблонах | Rust, WebAssembly | [песочница](https://oleg4311.github.io/byo-regex-engine/) |
| [ledger-double-entry](https://github.com/Oleg4311/ledger-double-entry) | Денежный журнал с двойной записью: инварианты держит сама база, идемпотентность, сторно, сверка; проверен модельным property-тестом | Go, PostgreSQL | — |
| [migration-rehearsal](https://github.com/Oleg4311/migration-rehearsal) | Репетиция миграции PostgreSQL: реальные блокировки, перезапись таблиц, очередь запросов и ошибки приложения на тестовых данных; сценарий «долгая транзакция» | TypeScript, PostgreSQL | [отчёты](https://github.com/Oleg4311/migration-rehearsal/blob/main/docs/report-unsafe.md) |
| [wasm-vs-js-filters](https://github.com/Oleg4311/wasm-vs-js-filters) | JavaScript против WebAssembly (обычного и SIMD): пять фильтров изображения с побайтно одинаковым результатом и честным замером в браузере | Rust, WebAssembly, JavaScript | [замер онлайн](https://oleg4311.github.io/wasm-vs-js-filters/) |
| [agentsmd-lint](https://github.com/Oleg4311/agentsmd-lint) | Линтер AGENTS.md и CLAUDE.md: сверяет инструкции для ИИ-агентов с реальным репозиторием (скрипты, пути, ссылки, версии, секреты); SARIF; проверен на 10 публичных репозиториях | Rust | [релиз](https://github.com/Oleg4311/agentsmd-lint/releases) |
| [plan-postcard](https://github.com/Oleg4311/plan-postcard) | Сравнение двух планов EXPLAIN PostgreSQL в браузере: что изменилось, где ушло время, где оптимизатор ошибся; открытка и ссылка для коллеги; разбор проверен на живом PostgreSQL 14–18 | TypeScript, PostgreSQL | [открыть](https://oleg4311.github.io/plan-postcard/) |
| [pandas-ru-io](https://github.com/Oleg4311/pandas-ru-io) | Русские табличные данные в pandas: определение кодировки, числа и даты по-русски, CSV для Excel, выписки 1С, проверка ИНН/СНИЛС/счетов; контрольные цифры сверены с ru-kit | Python, pandas | [релиз](https://github.com/Oleg4311/pandas-ru-io/releases) |
| [pg-job-queue](https://github.com/Oleg4311/pg-job-queue) | Очередь задач на одном PostgreSQL: `SKIP LOCKED`, аренда с heartbeat, ретраи, транзакционный enqueue | Go, PostgreSQL | — |
| [rate-limiter-lab](https://github.com/Oleg4311/rate-limiter-lab) | Сравнение алгоритмов ограничения частоты (Go-библиотека, сервис, WASM-демо в браузере, нагрузка k6) | Go, WASM | [демо](https://oleg4311.github.io/rate-limiter-lab/) |
| [byo-redis-go](https://github.com/Oleg4311/byo-redis-go) | Свой Redis-совместимый сервер: протокол RESP, журнал AOF, проверяется настоящим `redis-cli` | Go | [демо](https://oleg4311.github.io/byo-redis-go/) |
| [logpulse](https://github.com/Oleg4311/logpulse) | Анализатор access-логов: rps, перцентили задержки, топ эндпоинтов, аномалии. CLI и демо на WebAssembly | Go, WASM | [демо](https://oleg4311.github.io/logpulse/) |
| [release-receipt](https://github.com/Oleg4311/release-receipt) | Сверка коммита, CI и реально развёрнутой версии сайта: CLI и JSON-квитанция выпуска | TypeScript, Node.js | [демо](https://oleg4311.github.io/release-receipt/) |
| [race-replay](https://github.com/Oleg4311/race-replay) | Интерактивный разбор гонки запросов в React | React, TypeScript | [демо](https://oleg4311.github.io/race-replay/) |
| [secret-santa](https://github.com/Oleg4311/secret-santa) | Тайный Санта: без сервера или онлайн со слепым организатором и анонимными вопросами (Workers + Durable Objects) | TypeScript, Cloudflare | [демо](https://oleg4311.github.io/secret-santa/) |
| [multiplayer-kit](https://github.com/Oleg4311/multiplayer-kit) | Комнаты для сетевых игр: сервер проверяет ходы и не показывает чужие секреты (морской бой, четыре в ряд) | TypeScript, Cloudflare Durable Objects, WebSocket | [демо](https://multiplayer-kit.olegbelii4311.workers.dev/) |
| [passkeys-kit](https://github.com/Oleg4311/passkeys-kit) | Вход по passkey (WebAuthn) с нуля на Cloudflare Workers: свой CBOR/COSE, сверка с SimpleWebAuthn, обнаружение клонов | TypeScript, Cloudflare, WebAuthn | [демо](https://passkeys-kit.olegbelii4311.workers.dev/) |
| [raft-lab](https://github.com/Oleg4311/raft-lab) | Raft на C# и детерминированный симулятор со сбоями: проверка безопасности и линеаризуемости, шесть пойманных ошибок, просмотрщик | C#, .NET 9 | [демо](https://oleg4311.github.io/raft-lab/) |
| [contrast-lab](https://github.com/Oleg4311/contrast-lab) | Проверка контраста цветов по WCAG с подбором ближайшего доступного цвета | JavaScript | [демо](https://oleg4311.github.io/contrast-lab/) |
| [byo-git-python](https://github.com/Oleg4311/byo-git-python) | Свой git на чистом Python: хэши коммитов, log, diff и слияние совпадают с настоящим git, `git fsck` принимает репозитории | Python | — |
| [tinylsm](https://github.com/Oleg4311/tinylsm) | LSM-хранилище на Rust без зависимостей: WAL, SSTable, уплотнение, снимки; сбои питания проверяются на каждой точке записи | Rust | — |
| [lang-to-wasm](https://github.com/Oleg4311/lang-to-wasm) | Компилятор маленького языка в WebAssembly без библиотек: свой бинарный кодировщик, оптимизатор, сверка с интерпретатором на случайных программах | TypeScript, WebAssembly | [демо](https://oleg4311.github.io/lang-to-wasm/) |
| [photo-recovery](https://github.com/Oleg4311/photo-recovery) | Восстановление удалённых фото из образов дисков | Python | — |
| [ai-media-telegram-bot](https://github.com/Oleg4311/ai-media-telegram-bot) | Telegram-бот для генерации изображений и видео | NestJS, PostgreSQL, Redis | — |
| [assortment-ai](https://github.com/Oleg4311/assortment-ai) | Оценка закупок 3D-печатных товаров: экономика единицы, рыночные данные и разбор языковой моделью; демо статическое | NestJS, React, PostgreSQL | [демо](https://oleg4311.github.io/assortment-ai/) |
| [wallet-graphql](https://github.com/Oleg4311/wallet-graphql) | Кошелёк с несколькими валютами: точные суммы, идемпотентные операции, конкурентные списания через две реплики; проверено на настоящей PostgreSQL | NestJS, GraphQL, Prisma, PostgreSQL | [демо](https://wallet-graphql.onrender.com/demo) |

## Хакатоны

Командные и личные хакатонные прототипы. После хакатонов доведены до порядка: исправления, тесты, CI, описания; ограничения каждого честно перечислены в его README. Вклад участников виден в истории коммитов.

| Проект | Хакатон и что это | Стек | Демо |
|---|---|---|---|
| [AEProject](https://github.com/Oleg4311/aeternum-tenderhack-samara) | **TenderHack Самара 2025, призовое место**; был капитаном команды. Помощник по закупкам на естественном языке; данные обезличены | Python, FastAPI, React | — |
| [PriceHunt](https://github.com/Oleg4311/pricehunt) | Tender Hack Санкт-Петербург 2026. Сравнение цен из открытых источников; демо на вымышленных данных | FastAPI, React | — |
| [ShelfVision](https://github.com/Oleg4311/shelfvision) | Lenta Tech Life Hack. Распознавание ценников на видео полок и выгрузка в CSV и XLSX; веса модели в репозиторий не входят | React, FastAPI, YOLO11, OCR | [открыть](https://kamarello-hack.vercel.app) |
| [Проверка автомобилей](https://github.com/Oleg4311/car-damage-check) | Хакатон, июнь 2025. Поиск деталей и повреждений по фото; без весов модели работает демо на ручной разметке | FastAPI, PyTorch, React | — |
| [Проверка котировочных сессий](https://github.com/Oleg4311/quotation-session-check) | Хакатон, ноябрь 2024. Разбор страницы Портала поставщиков и передача данных в сервис проверок | NestJS, React | — |
| [Характеристики товара по названию](https://github.com/Oleg4311/product-description-generator) | Хакатон, апрель 2024. Определение категории и сбор характеристик товара; демо на синтетических данных | ASP.NET Core, React | — |

## Ранние, учебные и тестовые проекты

Работы 2023 года и более поздние небольшие приложения и тестовые задания.

| Проект | Что это | Стек | Демо |
|---|---|---|---|
| [SkyWindow](https://github.com/Oleg4311/skywindow) | Погода и веб-камеры 19 городов | React, TypeScript, NestJS | [открыть](https://skywindow.onrender.com/) |
| [Поиск автозапчастей](https://github.com/Oleg4311/favorit-parts-react-redux) | Тестовое задание: двухэтапный поиск по артикулу с прокси и демо-режимом | React, Redux Toolkit, Express | — |
| [Система обучения](https://github.com/Oleg4311/learning-management-system) | Командный учебный проект: чаты, голосования, лекции, расписание | Express, PostgreSQL, React | — |
| [Запись к врачу](https://github.com/Oleg4311/doctor-appointment-api) | REST API записи на приём с напоминаниями | Express, TypeScript, MongoDB | — |
| [Страны и валюты](https://github.com/Oleg4311/geo-currency-api) | REST API справочника ISO 4217 со Swagger | NestJS, MongoDB | — |
| [Видеосвязь](https://github.com/Oleg4311/quickvcs-mediasoup) | Демонстрационная конференция с SFU | WebRTC, mediasoup, React | — |
| [Sigma-Pi сеть](https://github.com/Oleg4311/sigma-pi-neural-network) | Эксперимент по классификации 3D-фигур | Python, PyTorch | — |
| [График z-score](https://github.com/Oleg4311/recharts-zscore-chart) | Выделение выбросов на графике | Next.js, Recharts | [открыть](https://recharts-zscore-chart.vercel.app) |
| [Конвертер валют](https://github.com/Oleg4311/currency-converter) | Курсы, график, конвертер и игрушечный кошелёк | React, TypeScript, Redux | — |
| [Каталог Star Wars](https://github.com/Oleg4311/star-wars-catalog) | Персонажи из SWAPI с пагинацией | React, Redux | — |
| [Поиск репозиториев](https://github.com/Oleg4311/github-repo-search) | Клиент GitHub GraphQL API | React, TypeScript, Apollo | — |
| [Форма реквизитов](https://github.com/Oleg4311/dadata-company-form) | Подсказки DaData для компаний и ИП | JavaScript | [открыть](https://oleg4311.github.io/dadata-company-form/) |
| [Карточка товара](https://github.com/Oleg4311/product-card) | Галерея и счётчик корзины | JavaScript | [открыть](https://oleg4311.github.io/product-card/) |
| [Оценка звёздами](https://github.com/Oleg4311/star-rating-widget) | Виджет оценки с комментарием | JavaScript | [открыть](https://oleg4311.github.io/star-rating-widget/) |
| [Фильтр матрицы](https://github.com/Oleg4311/matrix-filter-react) | Матрица чисел с фильтром по знаку | React | — |
| [Анализ матрицы](https://github.com/Oleg4311/matrix-inspector) | Консольная утилита | Node.js | — |
| [Таблица пользователей](https://github.com/Oleg4311/vue-user-table) | Таблица с формой добавления | Vue 2 | — |
| [Избранные вечеринки](https://github.com/Oleg4311/party-favorites-express) | Список вечеринок с регистрацией и избранным | Express, React SSR, PostgreSQL | — |
| [Лента постов с лайками](https://github.com/Oleg4311/posts-feed-likes) | Совместный учебный проект: посты, авторизация, лайки | Express, React SSR, PostgreSQL | — |

---

## Projects (English)

Production-minded side projects in TypeScript, Go, Rust and Python — each with tests, CI, a release with checksums and build provenance, and a live demo where there is a browser part. Highlights: a linter for agent instruction files (AGENTS.md, CLAUDE.md) that checks them against the real repository, a regex engine written from scratch in Rust (Pike VM, differentially tested against the `regex` crate), a PostgreSQL migration rehearsal tool that measures real locks and queueing, a browser tool that compares two EXPLAIN plans (parsers verified against live PostgreSQL 14–18), JavaScript vs WebAssembly (scalar and SIMD) image filters with bit-identical output and an in-browser benchmark, a pandas library for Russian tabular data (encoding detection, 1C bank files, validators cross-checked against the TypeScript implementation), a double-entry ledger whose invariants live in the database, a PostgreSQL job queue in Go (`SKIP LOCKED`, leases), a Redis-compatible server verified with the real `redis-cli`, and a zero-dependency Russian-locale toolkit published on npm as `@oleg4311/ru-kit`.

Also here: hackathon prototypes (including a prize-winning TenderHack Samara 2025 project where I was team captain) and earlier learning and test-task projects, tidied up with tests and documented limitations.
