# linked-workspace: требования

Дата: 29.11.2026. Статус: черновик, редакция 1. Продукт: [linked-workspace от mess.systems](https://github.com/mess-systems/linked-workspace), репозиторий `mess-systems/linked-workspace`. Лицензия кода продукта — AGPL-3.0-only, документация продукта — CC BY 4.0. Тексты этого каталога входят в репозиторий [mess-systems/requirements](https://github.com/mess-systems/requirements) и распространяются по его CC BY 4.0.

Образец формы: требования [skills-registry, редакция 2](https://github.com/mess-systems/skills-registry/blob/main/docs/requirements/skills-registry-requirements.ru.md) — идентификатор, формулировка, критерий приёмки, MoSCoW, фаза. Имена ресурсов, владельцы и коды окружений — по [стандарту именования mess.systems](https://github.com/mess-systems/naming-standard) и по связи пакета со стандартом в [docs/naming-standard.md](https://github.com/mess-systems/requirements/blob/main/docs/naming-standard.md). Ответы на вопросы набора записаны в [open-questions.md](open-questions.md), все они решены 29.11.2026.

Требования описывают, каким продукт должен быть. Текущий код их не задаёт. Код нужен только для [coverage.md](coverage.md): есть, частично, нет. Сверка с планом переработки — [refactor-divergences.md](refactor-divergences.md). Требования главнее плана.

## Что это за продукт

linked-workspace — открытое рабочее место для описания архитектуры, которое организация ставит у себя. Модель, представления и страницы wiki связаны: представление — это вид модели, а не отдельный рисунок. Модель лежит файлами `.archjson`, которые можно хранить в git и проверять в CI. Несколько человек правят холст одновременно. Агент может предложить изменение; применяет его человек.

Один процесс отдаёт интерфейс, wiki, модель и совместную правку. Внешние компоненты — поставщик учётных записей, шлюз HTTP, шлюз LLM/MCP, точка политик — не встроены в приложение. Они подключаются конфигурацией и адаптерами.

## Границы

В границах: формат `.archjson` и его схема; каталог типов; редактор и темы; совместная правка; комментарии и ревью предложений; рендер и экспорт; wiki; агент, MCP и HTTP API; аутентификация и авторизация; аудит; история, импорт, экспорт, качество и lineage; локальный запуск и запуск рядом с внешними компонентами; наблюдаемость; резервная копия; доступность; интернационализация; тестируемость.

Вне границ — раздел ниже.

## Как читать идентификаторы

- `LW-FR-<ОБЛАСТЬ>-NNN` — функциональное требование.
- `LW-NFR-<ОБЛАСТЬ>-NNN` — нефункциональное требование.
- Область — короткий код из таблицы ниже. Номер трёхзначный, внутри области не переиспользуется.
- Приоритет MoSCoW: Must, Should, Could, Won't. В этой редакции строк Won't нет: отказ от функции записан в «Вне границ». Буквы пакета `M`, `S`, `C`, `W` означают то же самое.
- Фаза: `v0.1` — первая версия после переработки; `v0.2` — wiki, отчёт качества, контур с внешними компонентами, MCP, аудит, доступность интерфейса и перенос набора в файлы шаблона; `v1.0` — каталог OpenMetadata, lineage, ревью как процесс, масштаб. Must поздней фазы не входит в v0.1. Состав v0.1 — [v0.1-scope.md](v0.1-scope.md).

## После фиксации v0.1

Пока состав v0.1 не зафиксирован, набор остаётся таблицами, а каталог перечислен в `narrative_sets`. После фиксации строки переносятся в файлы шаблона, прежний идентификатор пишется в `source`, и каталог удаляется из `narrative_sets`. Это [LW-NFR-TST-005](non-functional/tst.md).

## Области

| Код | Файл | О чём |
|---|---|---|
| MDL | [functional/mdl.md](functional/mdl.md) | модель и формат `.archjson` |
| META | [functional/meta.md](functional/meta.md) | метамодель и каталог типов |
| EDT | [functional/edt.md](functional/edt.md) | редактор и компоновка действий |
| COL | [functional/col.md](functional/col.md) | совместная правка |
| REV | [functional/rev.md](functional/rev.md) | комментарии и ревью |
| RND | [functional/rnd.md](functional/rnd.md) | рендер и экспорт |
| WIK | [functional/wik.md](functional/wik.md) | wiki |
| AGT | [functional/agt.md](functional/agt.md) | агент, MCP, HTTP API, контракт для LLM |
| ACC | [functional/acc.md](functional/acc.md) | аутентификация и авторизация |
| AUD | [functional/aud.md](functional/aud.md) | аудит |
| DAT | [functional/dat.md](functional/dat.md) | история, импорт, каталоги, качество, lineage |
| I18N | [functional/i18n.md](functional/i18n.md) | интернационализация |
| A11Y | [non-functional/a11y.md](non-functional/a11y.md) | доступность |
| PERF | [non-functional/perf.md](non-functional/perf.md) | производительность и масштаб |
| OPS | [non-functional/ops.md](non-functional/ops.md) | эксплуатация |
| SEC | [non-functional/sec.md](non-functional/sec.md) | кибербезопасность |
| TST | [non-functional/tst.md](non-functional/tst.md) | тестируемость |

Сводка чисел — в конце этого файла. Её нужно пересчитать, если меняется таблица.

## Документы набора

| Файл | Что внутри |
|---|---|
| [stakeholders.md](stakeholders.md) | стороны: цели, сценарии, свои требования |
| [use-cases.md](use-cases.md) | сценарии по шагам |
| [glossary.md](glossary.md) | термины |
| [architecture-constraints.md](architecture-constraints.md) | швы auth, policy и AI-шлюза, режимы запуска |
| [functional/](functional/mdl.md) | функциональные требования по областям |
| [non-functional/](non-functional/ops.md) | нефункциональные требования по областям |
| [coverage.md](coverage.md) | статус в коде `main` на коммите `d4d53ed` |
| [v0.1-scope.md](v0.1-scope.md) | Must фазы v0.1 |
| [refactor-divergences.md](refactor-divergences.md) | расхождения с планом `refactor/v1-clean` |
| [open-questions.md](open-questions.md) | вопросы и решения от 29.11.2026 |

## Вне границ

- Публичный сервис, который mess.systems хостит для чужих моделей. Публикация экземпляра — решение организации, не функция приложения. Способ публикации из ADR продукта (собственный NetBird Reverse Proxy) в этот набор не входит.
- Встроенная многоарендность. Для v0.1 подтверждено: одна граница организации — один экземпляр. Вторая организация — второй экземпляр.
- Встроенные Keycloak, Apache APISIX, agentgateway, Open Policy Agent, своя база паролей, свой поставщик моделей.
- Второй формат модели, чтение прежней формы, миграция документов и поле версии формата.
- Автоматическое применение изменений агента без человека.
- Сертификация ArchiMate и текст спецификации The Open Group. «ArchiMate» используется только как прилагательное стиля каталога типов. Товарный знак — The Open Group ([обзор ArchiMate](https://www.opengroup.org/archimate-forum/archimate-overview)).
- Биллинг, тарифы и публичный интернет-хаб моделей.
- Обязательная СУБД как источник истины. Долговечная копия — файлы рабочего пространства.

## Источники

Имена продуктов сверены по этим страницам. В требованиях они значат то, что написано там, а не соседнюю реализацию.

| Имя | Источник |
|---|---|
| linked-workspace, CLI `mess-arch` | [README продукта](https://github.com/mess-systems/linked-workspace) |
| mess.systems brand, токены | [mess-systems/brand](https://github.com/mess-systems/brand) |
| Стандарт именования | [naming-standard](https://github.com/mess-systems/naming-standard) |
| Keycloak | [keycloak.org](https://www.keycloak.org/) |
| Apache APISIX | [apisix.apache.org](https://apisix.apache.org/) |
| agentgateway | [agentgateway.dev](https://agentgateway.dev/), [репозиторий](https://github.com/agentgateway/agentgateway) |
| Open Policy Agent | [openpolicyagent.org](https://www.openpolicyagent.org/) |
| OpenTelemetry | [opentelemetry.io, signals](https://opentelemetry.io/docs/concepts/signals/) |
| Model Context Protocol | [modelcontextprotocol.io](https://modelcontextprotocol.io/) |
| Yjs | [github.com/yjs/yjs](https://github.com/yjs/yjs) |
| WCAG 2.2 | [W3C Recommendation](https://www.w3.org/TR/WCAG22/) |
| Twelve-Factor App, config | [12factor.net/config](https://12factor.net/config) |
| JSON Schema | [json-schema.org](https://json-schema.org/) |
| Docker Compose | [docs.docker.com/compose](https://docs.docker.com/compose/) |
| CycloneDX, ECMA-424 | [cyclonedx.org/specification/overview](https://cyclonedx.org/specification/overview/) |
| gitleaks | [github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) |
| публичный реестр npm | [docs.npmjs.com, registry](https://docs.npmjs.com/cli/v10/using-npm/registry) |
| OpenMetadata | [open-metadata.org](https://open-metadata.org/) |
| OWASP LLM01 Prompt Injection | [genai.owasp.org](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) |
| Bun | [bun.sh](https://bun.sh/) |

## Сводка

Подсчёт по таблицам области. Пересчитать при правке строк.

| Область | Всего | Must | Should | Could |
|---|---|---|---|---|
| FR-MDL | 9 | 8 | 1 | 0 |
| FR-META | 5 | 3 | 1 | 1 |
| FR-EDT | 9 | 7 | 2 | 0 |
| FR-COL | 5 | 5 | 0 | 0 |
| FR-REV | 4 | 2 | 2 | 0 |
| FR-RND | 7 | 5 | 2 | 0 |
| FR-WIK | 4 | 3 | 1 | 0 |
| FR-AGT | 9 | 7 | 1 | 1 |
| FR-ACC | 8 | 7 | 1 | 0 |
| FR-AUD | 4 | 2 | 2 | 0 |
| FR-DAT | 8 | 4 | 3 | 1 |
| FR-I18N | 3 | 3 | 0 | 0 |
| NFR-A11Y | 4 | 3 | 1 | 0 |
| NFR-PERF | 4 | 2 | 2 | 0 |
| NFR-OPS | 9 | 8 | 1 | 0 |
| NFR-SEC | 8 | 6 | 2 | 0 |
| NFR-TST | 5 | 4 | 1 | 0 |
| **Итого** | **105** | **79** | **23** | **3** |

| Фаза | Требований |
|---|---|
| v0.1 | 49 |
| v0.2 | 43 |
| v1.0 | 13 |
