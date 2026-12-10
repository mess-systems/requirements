# Покрытие текущим кодом

Дата: 10.12.2026. Код: [mess-systems/linked-workspace](https://github.com/mess-systems/linked-workspace), ветка `main`, коммит `f509a9a`. Пути в столбце «Где» — от корня этого репозитория. План `refactor/v1-clean` в покрытие не входит: это ещё не код.

Статусы:

- **есть** — поведение требования есть в коде или в уже принятой документации продукта;
- **частично** — сделана только часть приёмки, что именно сказано в комментарии;
- **нет** — не начато.

Сводка считает все требования набора. Отдельно — только Must.

| Срез | Всего | есть | частично | нет |
|---|---|---|---|---|
| Все требования | 85 | 35 | 28 | 22 |
| Только Must | 66 | 33 | 25 | 8 |
| Must фазы v0.1 | 38 | 18 | 18 | 2 |

## MDL

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-MDL-001](functional/mdl.md) | v0.1 | Must | частично | packages/arch-core/src/schema/load.ts | Чтение прежней формы отвергается, но packages/arch-core/src/schema/diagram-spec.ts остаётся вторым разбором файла. |
| [LW-FR-MDL-002](functional/mdl.md) | v0.1 | Must | есть | packages/arch-core/src/schema/arch-project.ts | У element нет координат, координаты лежат во view. |
| [LW-FR-MDL-003](functional/mdl.md) | v0.1 | Must | есть | packages/arch-core/src/schema/arch-project.ts | Проверки ссылок и тесты схемы есть. |
| [LW-FR-MDL-004](functional/mdl.md) | v0.1 | Must | есть | packages/arch-core/src/schema/arch-project.ts | Дубликат идентификатора отвергается. |
| [LW-FR-MDL-005](functional/mdl.md) | v0.1 | Must | есть | packages/arch-core/src/schema/compose-time-layers.ts | Дельты слоёв и тест сложения есть. |
| [LW-FR-MDL-006](functional/mdl.md) | v0.1 | Must | частично | docs/ARCHJSON-LLM-PLAYBOOK.md | Текст для LLM есть. Опубликованной JSON Schema с URI в `$schema` нет, в тексте остаётся поле версии. |
| [LW-FR-MDL-007](functional/mdl.md) | v0.1 | Must | есть | packages/arch-cli | Команда validate:archjson возвращает ненулевой код на ошибке схемы. |
| [LW-FR-MDL-008](functional/mdl.md) | v0.2 | Should | есть | packages/arch-core/src/schema/arch-types.ts | Не больше 100 непустых строковых ключей. |
| [LW-FR-MDL-009](functional/mdl.md) | v0.1 | Must | нет | packages/arch-core/src/schema/arch-project.ts | Поле версии формата обязательно. URI ревизии в `$schema` нет. Ветки прежней формы в коде есть. |

## META

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-META-001](functional/meta.md) | v0.1 | Must | есть | metamodel/archimate-3.2.json | Пример каталога — имена и слои, без текста спецификации. См. metamodel/README.md. |
| [LW-FR-META-002](functional/meta.md) | v0.1 | Must | есть | packages/arch-core/src/schema/arch-types.ts | Тип вне перечисления отвергается. |
| [LW-FR-META-003](functional/meta.md) | v0.1 | Must | частично | packages/arch-core/src/schema/metamodel-catalog.test.ts | Тест сверки файла и таблицы есть. Таблица в коде остаётся второй копией, замена файла сама типы не переключает. |
| [LW-FR-META-004](functional/meta.md) | v0.2 | Should | нет |  | Правил допустимых пар типов нет. |
| [LW-FR-META-005](functional/meta.md) | v1.0 | Could | нет |  | Модель не ссылается на выбранный каталог. |

## EDT

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-EDT-001](functional/edt.md) | v0.1 | Must | частично | apps/workspace/src/client/collab-app.ts | Правка холста есть. Baseline только для чтения, дельта пишется в слой. |
| [LW-FR-EDT-002](functional/edt.md) | v0.1 | Must | нет | apps/workspace/public/index.html | Несколько рядов кнопок, одни действия повторяются. |
| [LW-FR-EDT-003](functional/edt.md) | v0.1 | Must | частично | apps/workspace/src/client/collab-app.ts | Часть сочетаний обрабатывается. Реестра и справки по «?» нет. |
| [LW-FR-EDT-004](functional/edt.md) | v0.1 | Must | частично | apps/workspace/src/client/theme.ts | System, Light и Dark и сверка токенов brand есть. Размеры заданы числами, бюджет одного signal не проверяется. |
| [LW-FR-EDT-005](functional/edt.md) | v0.1 | Must | есть | apps/workspace/src/client/collab-app.ts | Выбор, перенос, связь и отмена своего шага есть. |
| [LW-FR-EDT-006](functional/edt.md) | v0.2 | Should | частично | apps/workspace/src/client/collab-app.ts | Всплывающая правка узла и ребра есть, не все поля инспектора. |
| [LW-FR-EDT-007](functional/edt.md) | v0.2 | Should | есть | apps/workspace/src/client/collab-app.ts | Раскладка elkjs пишет координаты view. |
| [LW-FR-EDT-008](functional/edt.md) | v0.1 | Must | есть | packages/arch-render/src/editor/grid.ts | Сетка, привязка, масштаб, вписывание и миникарта есть. |
| [LW-FR-EDT-009](functional/edt.md) | v0.2 | Must | есть | apps/workspace/src/client | Read-only и affordance-гейтинг save/edit с локализованной причиной; чип несохранённого, список изменений, discard без перезагрузки (lw-chg-002, lw-chg-025). |
| [LW-FR-EDT-010](functional/edt.md) | v0.2 | Must | есть | apps/workspace/src/workspace/proposal-decide.ts | Равные документы, одна история и один аудит на применение (lw-chg-012). |
## COL

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-COL-001](functional/col.md) | v0.1 | Must | частично | packages/arch-collab/src/y-arch-sync.ts | Сессия Yjs есть. Теста двух клиентов, который сверяет записанный файл, нет. Провод документа двойной. |
| [LW-FR-COL-002](functional/col.md) | v0.1 | Must | есть | apps/workspace/src/client/collab-app.ts | Имя и курсор другого участника передаются через awareness. |
| [LW-FR-COL-003](functional/col.md) | v0.1 | Must | есть | apps/workspace/src/client/collab-app.ts | UndoManager откатывает шаги локального клиента. |
| [LW-FR-COL-004](functional/col.md) | v0.2 | Must | частично | apps/workspace/src/main.ts | Для WebSocket есть проекция только для чтения. Запись REST политику не спрашивает. |
| [LW-FR-COL-005](functional/col.md) | v0.1 | Must | частично | packages/arch-collab/src/y-arch-sync.test.ts | Сходимость документа проверяется. Сценария двух клиентов в одном тике нет. |

## REV

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-REV-001](functional/rev.md) | v0.2 | Must | нет |  | Отдельного файла комментариев рядом с моделью нет. |
| [LW-FR-REV-002](functional/rev.md) | v0.2 | Must | есть | packages/arch-core/src/diff.ts | Общий изоморфный diff для любого proposal; review panel с summary и partial accept; save UX без dead-end (lw-chg-009, lw-chg-014, lw-chg-025). |
| [LW-FR-REV-003](functional/rev.md) | v1.0 | Should | нет |  | Состояний ревью набора нет. |
| [LW-FR-REV-004](functional/rev.md) | v0.2 | Should | нет |  | История сохранений в интерфейсе не показывается. |
| [LW-FR-REV-005](functional/rev.md) | v0.2 | Must | есть | apps/workspace/src/main.ts | Принимает только человек; агенту 403 (lw-chg-012). |
| [LW-FR-REV-007](functional/rev.md) | v0.2 | Must | есть | apps/workspace/src/client/proposals-ui.ts | Частичное принятие с каскадом зависимых операций (lw-chg-009). |
## RND

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-RND-001](functional/rnd.md) | v0.1 | Must | есть | packages/arch-render/src/editor | Один конвейер холста/PNG/SVG; view.containers рисуются как рамки (lw-chg-021). |
| [LW-FR-RND-002](functional/rnd.md) | v0.1 | Must | есть | packages/arch-render/src/headless/render.ts | PNG без браузера; merged-шрифты дают латиницу и кириллицу (lw-chg-021). |
| [LW-FR-RND-003](functional/rnd.md) | v0.1 | Must | частично | packages/arch-export/src/markdown/render-diagram-markdown.ts | Экспорт Markdown есть. Два явных пункта меню не разделены. |
| [LW-FR-RND-004](functional/rnd.md) | v0.1 | Must | есть | packages/arch-export/src/mermaid/render-mermaid.ts | Экспорт Mermaid есть. |
| [LW-FR-RND-005](functional/rnd.md) | v0.1 | Must | частично | packages/arch-core/src/io/archjson.ts | Файл пишется и читается. Отдельного кругового сравнения составленного графа нет. |
| [LW-FR-RND-006](functional/rnd.md) | v0.2 | Should | нет | docs/branding.md | PNG и SVG снимаются в светлой палитре. |
| [LW-FR-RND-007](functional/rnd.md) | v0.2 | Should | частично | apps/workspace/src/workspace/wikilinks.ts | Синтаксис вставки есть. На странице view не рисуется, есть переход в модель. |

## WIK

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-WIK-001](functional/wik.md) | v0.2 | Must | есть | apps/workspace/src/workspace/pages.ts | Страницы Markdown создаются, правятся и удаляются. |
| [LW-FR-WIK-002](functional/wik.md) | v0.2 | Must | частично | apps/workspace/src/client/shell.ts | Ссылка на страницу открывает её. Ссылка на element показывает сообщение и не выделяет узел. |
| [LW-FR-WIK-003](functional/wik.md) | v0.2 | Must | частично | apps/workspace/src/client/shell.ts | Предпросмотр страницы есть. Полнота разметки и вставки view не закрыта. |
| [LW-FR-WIK-004](functional/wik.md) | v0.2 | Should | нет |  | Поиска по страницам и именам elements нет. |

## AGT

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-AGT-001](functional/agt.md) | v0.1 | Must | есть | apps/workspace/src/client | llm-off hint с именами настроек и ссылкой на docs/agents.md (lw-chg-017). |
| [LW-FR-AGT-002](functional/agt.md) | v0.1 | Must | есть | packages/arch-agent | Агент не применяет изменение сам. |
| [LW-FR-AGT-003](functional/agt.md) | v0.1 | Must | частично | packages/arch-agent | Инструмент проверки есть. Отдельного запрета показать невалидный proposal нет. |
| [LW-FR-AGT-004](functional/agt.md) | v0.2 | Must | нет | docs/DOCKER.md | В примере запуска нет сервиса agentgateway. |
| [LW-FR-AGT-005](functional/agt.md) | v0.2 | Must | есть | apps/workspace/src/workspace/mcp.ts | Чтение, проверка и запись-proposal по MCP (lw-chg-013, lw-chg-017). |
| [LW-FR-AGT-006](functional/agt.md) | v0.2 | Must | есть | apps/workspace/src/main.ts | HTTP через те же AuthProvider и PolicyEngine (lw-chg-012). |
| [LW-FR-AGT-007](functional/agt.md) | v0.1 | Must | частично | packages/arch-agent | Инструменты ограничены рабочим каталогом. Контракт в подсказке всё ещё описывает поле версии. |
| [LW-FR-AGT-008](functional/agt.md) | v0.2 | Should | нет |  | В запрос уходит более широкий снимок, чем выбранный фрагмент. |
| [LW-FR-AGT-009](functional/agt.md) | v1.0 | Could | нет |  | Набора эталонных запросов нет. |
| [LW-FR-AGT-015](functional/agt.md) | v0.2 | Must | есть | apps/workspace/src/workspace/proposal-decide.ts | Один путь записи HTTP и MCP; тест lw-chg-012 AC-4. |
| [LW-FR-AGT-016](functional/agt.md) | v0.2 | Must | есть | apps/workspace/src/workspace/mcp.ts | Ревизия 2026-07-28 на SDK; envelope-less отказ понятный; legacy не обслуживается (lw-chg-013, lw-chg-021). |
| [LW-FR-AGT-017](functional/agt.md) | v0.2 | Must | есть | apps/workspace/src/workspace/mcp.ts | Полный snapshot, SSE с replay, idempotencyKey (lw-chg-013, lw-chg-016). |
| [LW-FR-AGT-018](functional/agt.md) | v0.2 | Must | есть | apps/workspace/src/workspace/proposal-document.ts | model_create только proposal; read-back по целевому id (lw-chg-014, lw-chg-021). |
| [LW-FR-AGT-019](functional/agt.md) | v0.2 | Must | есть | apps/workspace/src/workspace/proposals.ts | Читаемые стабильные id и структурированные ошибки (lw-chg-010). |
| [LW-FR-AGT-020](functional/agt.md) | v0.2 | Must | есть | packages/arch-core/src | Самоописываемый каталог, describe_type и icon packs как данные (lw-chg-015, lw-chg-020). |
| [LW-FR-AGT-021](functional/agt.md) | v0.2 | Must | есть | apps/workspace/src/workspace/proposal-document.ts | Импорт целого документа одним proposal с лимитом размера (lw-chg-014). |
## ACC

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-ACC-001](functional/acc.md) | v0.1 | Must | частично | packages/arch-collab/src/auth/verify-principal.ts | Без токена субъект анонимный. Явного режима AUTH_MODE=no-auth нет. |
| [LW-FR-ACC-002](functional/acc.md) | v0.2 | Must | нет | packages/arch-collab/src/auth/verify-principal.ts | Проверки JWT по JWKS нет. |
| [LW-FR-ACC-003](functional/acc.md) | v0.2 | Must | частично | packages/arch-collab/src/auth/verify-principal.ts | Доверие заголовкам включается флагом. Сосед соединения не проверяется. |
| [LW-FR-ACC-004](functional/acc.md) | v0.1 | Must | есть | packages/arch-collab/src/auth/opa-client.ts | Без адреса политики действия разрешены. |
| [LW-FR-ACC-005](functional/acc.md) | v0.2 | Must | частично | packages/arch-collab/src/auth/opa-client.ts | Вызов точки решений, таймаут и fail-open есть. Не каждый вход их использует. |
| [LW-FR-ACC-006](functional/acc.md) | v0.2 | Must | частично | apps/workspace/src/main.ts | Политику спрашивают WebSocket, агент и снимок. REST моделей и страниц — нет. |
| [LW-FR-ACC-007](functional/acc.md) | v1.0 | Should | частично | apps/workspace/src/main.ts | Снимок умеет скрывать поля. Общего редактирования view по политике нет. |
| [LW-FR-ACC-008](functional/acc.md) | v0.2 | Must | частично | packages/arch-collab/src/auth/types.ts | Виды субъектов описаны. Правила, которое отличает agent от human, нет. |

## AUD

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-AUD-001](functional/aud.md) | v0.2 | Must | есть | apps/workspace/src/workspace/audit.ts | Журнал в DATA_DIR для обоих транспортов (lw-chg-021). |
| [LW-FR-AUD-002](functional/aud.md) | v0.2 | Must | нет |  | Применение предложения не пишет оба субъекта. |
| [LW-FR-AUD-003](functional/aud.md) | v1.0 | Should | нет |  | Выгрузки журнала нет. |
| [LW-FR-AUD-004](functional/aud.md) | v1.0 | Should | нет |  | Журнала, который только дописывается, нет. |

## DAT

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-DAT-001](functional/dat.md) | v0.1 | Must | частично | packages/arch-core/src/io/archjson.ts | Файл читается после записи. Кругового сравнения графа со слоем нет. |
| [LW-FR-DAT-002](functional/dat.md) | v0.2 | Must | нет |  | История сохранений с автором и откатом не ведётся. |
| [LW-FR-DAT-003](functional/dat.md) | v0.2 | Should | нет |  | Отчёта качества нет. |
| [LW-FR-DAT-004](functional/dat.md) | v1.0 | Should | нет |  | Команды и экрана цепочки relations нет. |
| [LW-FR-DAT-005](functional/dat.md) | v1.0 | Should | нет |  | Адаптера OpenMetadata нет. |
| [LW-FR-DAT-006](functional/dat.md) | v1.0 | Could | нет |  | Ключ внешнего набора в выгрузке lineage не определён. |
| [LW-FR-DAT-007](functional/dat.md) | v0.1 | Must | есть | packages/arch-import/src/compose-to-archjson.ts | Импорт compose даёт документ схемы и покрыт тестом. |
| [LW-FR-DAT-008](functional/dat.md) | v0.1 | Must | частично | apps/workspace/src/workspace/hydrate.ts | Автосохранение пишет файлы. Теста удаления кэша сессии нет. |

## I18N

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-FR-I18N-001](functional/i18n.md) | v0.2 | Must | нет |  | Каталогов строк EN, RU и zh-CN нет. |
| [LW-FR-I18N-002](functional/i18n.md) | v0.1 | Must | частично |  | Поля модели ничем не переводятся. Переключателя языка и теста неизменности файла нет. |
| [LW-FR-I18N-003](functional/i18n.md) | v0.1 | Must | частично |  | Смена языка не реализована, поэтому файл из-за неё не переписывается. Проверки нет. |

## A11Y

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-NFR-A11Y-001](non-functional/a11y.md) | v0.2 | Must | нет |  | Проверки WCAG 2.2 AA страниц и текстового списка view нет. |
| [LW-NFR-A11Y-002](non-functional/a11y.md) | v0.1 | Must | частично | packages/arch-render/src/editor/theme-contrast.test.ts | Контраст холста считается. Контраст всего интерфейса — нет. |
| [LW-NFR-A11Y-003](non-functional/a11y.md) | v0.2 | Must | частично | apps/workspace/public/index.html | У части кнопок есть доступные имена. Обхода всех действий с клавиатуры и порога 24 CSS-пикселей нет. |
| [LW-NFR-A11Y-004](non-functional/a11y.md) | v0.2 | Should | нет |  | Перемещения узла стрелками нет. |

## PERF

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-NFR-PERF-001](non-functional/perf.md) | v0.2 | Must | нет |  | Порога времени на документе этого размера нет. |
| [LW-NFR-PERF-002](non-functional/perf.md) | v0.2 | Must | нет |  | Измерения кадра нет. |
| [LW-NFR-PERF-003](non-functional/perf.md) | v1.0 | Should | нет |  | Стенда пяти клиентов нет. |
| [LW-NFR-PERF-004](non-functional/perf.md) | v1.0 | Should | нет |  | Порога времени PNG нет. |

## OPS

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-NFR-OPS-001](non-functional/ops.md) | v0.1 | Must | есть | README.md | bun run start и docker compose up поднимают один процесс. См. demo.sh. |
| [LW-NFR-OPS-002](non-functional/ops.md) | v0.1 | Must | есть | Dockerfile | Образ собирает приложение. Четыре внешних продукта в него не копируются. |
| [LW-NFR-OPS-003](non-functional/ops.md) | v0.2 | Must | нет | docker-compose.gateway.yml | Рядом описаны шлюз HTTP и политика, без Keycloak и agentgateway. Имя upstream в описании не сходится с именем сервиса. |
| [LW-NFR-OPS-004](non-functional/ops.md) | v0.1 | Must | нет | packages/arch-agent | Окружение читают пакеты, схема одна на процесс не собрана, у агента есть адрес по умолчанию. |
| [LW-NFR-OPS-005](non-functional/ops.md) | v0.1 | Must | частично | apps/workspace/src/main.ts | GET /health возвращает 200. Маршрута /ready нет. |
| [LW-NFR-OPS-006](non-functional/ops.md) | v0.2 | Must | нет |  | Экспорта OpenTelemetry нет. |
| [LW-NFR-OPS-007](non-functional/ops.md) | v0.2 | Must | нет |  | Процедуры восстановления и теста на пустом каталоге нет. |
| [LW-NFR-OPS-008](non-functional/ops.md) | v0.2 | Must | нет |  | Запуск не сообщает об отказе схемы отдельным /ready и не обещает сохранить чужой файл. |
| [LW-NFR-OPS-009](non-functional/ops.md) | v1.0 | Should | нет |  | Меток mess.systems/* в примере развёртывания нет. |

## SEC

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-NFR-SEC-001](non-functional/sec.md) | v0.1 | Must | частично | .github/workflows/ci.yml | gitleaks по дереву и истории в CI есть. Проверки журнала и ответа API на значение секрета нет. |
| [LW-NFR-SEC-002](non-functional/sec.md) | v0.1 | Must | частично | .github/workflows/ci.yml | Установка идёт с frozen lockfile. Проверки, что реестр только публичный, в CI нет. |
| [LW-NFR-SEC-003](non-functional/sec.md) | v0.2 | Must | нет |  | SBOM к выпуску не прилагается. Выпуска образа с таким артефактом нет. |
| [LW-NFR-SEC-004](non-functional/sec.md) | v0.2 | Must | нет |  | Набора фикстур prompt injection нет. Поля модели не выделены отдельным блоком данных. |
| [LW-NFR-SEC-005](non-functional/sec.md) | v0.2 | Must | есть | requirements/linked-workspace/non-functional/sec.md | Таблица угроз TH-1…TH-15 включая policy-as-data seam, decision-log upload и icon packs (lw-chg-022/023/020). |
| [LW-NFR-SEC-006](non-functional/sec.md) | v0.2 | Should | нет | apps/workspace/src/main.ts | Для JSON-ответов разрешён любой origin. |
| [LW-NFR-SEC-007](non-functional/sec.md) | v0.1 | Must | нет | Dockerfile | Инструкция пользователя в образе не задана, процесс запускается от root. |
| [LW-NFR-SEC-008](non-functional/sec.md) | v0.2 | Should | нет |  | Сверки лицензий зависимостей в CI нет. |

## TST

| ID | Фаза | MoSCoW | Статус | Где | Комментарий |
|---|---|---|---|---|---|
| [LW-NFR-TST-001](non-functional/tst.md) | v0.1 | Must | нет |  | Идентификаторы этого набора в тестах продукта не встречаются. |
| [LW-NFR-TST-002](non-functional/tst.md) | v0.1 | Must | частично | tools/fixtures | Фикстуры моделей есть. Тройки «минимальный, битая ссылка, чужая форма» как приёмки нет. |
| [LW-NFR-TST-003](non-functional/tst.md) | v0.2 | Must | нет | apps/workspace/src/main.ts | Теста маршрутов на временном порту нет. |
| [LW-NFR-TST-004](non-functional/tst.md) | v1.0 | Should | есть |  | Пока перенос в файлы шаблона не сделан, маркер OpenFastTrace не требуется. В коде маркеров нет, и это совпадает с текущей приёмкой. |
| [LW-NFR-TST-005](non-functional/tst.md) | v0.2 | Must | нет |  | Каталог набора всё ещё в narrative_sets. Перенос строк в файлы шаблона не начат. |
