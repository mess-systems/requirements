# Архитектурные ограничения

Ограничение обязательно для всех фаз, даже если закрывающее требование стоит в v0.2. Реализация не встраивает внешний продукт, чтобы «пока не было конфигурации».

| ID | Ограничение | Чем закрыто |
|---|---|---|
| C-1 | Код — AGPL-3.0-only. Документация, ADR и примеры моделей — CC BY 4.0. | ADR-001 продукта |
| C-2 | Один формат модели: `.archjson`. Нет второй формы, нет чтения прежней формы, нет миграции, нет поля версии формата. | LW-FR-MDL-001, LW-FR-MDL-009 |
| C-3 | Долговечная копия — файлы workspace. Кэш совместной сессии восстанавливается из файлов. | LW-FR-DAT-008, LW-NFR-OPS-007 |
| C-4 | В режиме по умолчанию один процесс отдаёт интерфейс, wiki, модель и совместную правку. | LW-NFR-OPS-001 |
| C-5 | Аутентификация — порт AuthProvider. Адаптеры: `no-auth`, `oidc`, `proxy-headers`. Своего хранилища паролей нет. Keycloak в образ не входит. | LW-FR-ACC-001…003 |
| C-6 | Авторизация — порт PolicyEngine. Адаптеры: `allow-all`, `opa`. Open Policy Agent в образ не входит. Ошибка адаптера `opa` — отказ, пока fail-open не включён явно. | LW-FR-ACC-004…006 |
| C-7 | В compose contour трафик LLM и MCP идёт только на agentgateway. Адреса поставщика модели по умолчанию нет. | LW-FR-AGT-001, LW-FR-AGT-004 |
| C-8 | Keycloak, Apache APISIX, agentgateway и Open Policy Agent подключаются окружением. Образ приложения их не содержит. | LW-NFR-OPS-002, LW-NFR-OPS-003 |
| C-9 | Конфигурация процесса — только переменные окружения ([12factor.net/config](https://12factor.net/config)). Пакеты `arch-*` окружение не читают. | LW-NFR-OPS-004 |
| C-10 | Совместная правка — Yjs, пока замена не проходит критерии LW-FR-COL-001…005. | LW-FR-COL-001 |
| C-11 | По умолчанию процесс не отправляет телеметрию за organization boundary. Куда слать OTLP, задаёт оператор. | LW-NFR-OPS-006 |
| C-12 | Цвета и типографика интерфейса — токены [mess-systems/brand](https://github.com/mess-systems/brand) и производные семантические токены. Свой набор шестнадцатеричных цветов не вводится. | LW-FR-EDT-004 |
| C-13 | Публичный репозиторий не содержит секретов, адресов внутренней сети, домашних путей и данных работодателя. Lockfile — только публичный реестр npm. | LW-NFR-SEC-001, LW-NFR-SEC-002 |
| C-14 | Агент и MCP предлагают изменение. Применяет человек с правом записи. | LW-FR-AGT-002, LW-FR-AGT-005 |

## Режимы запуска

### Локальный

Одна команда. `AUTH_MODE=no-auth`, `POLICY_MODE=allow-all`, агент выключен. Внешних процессов нет. Данные — каталог на диске.

```mermaid
flowchart LR
  Person["Person"] --> UI["Workspace UI"]
  UI --> App["linked-workspace process"]
  App --> Files["Workspace files"]
```

### Compose contour

Приложение и четыре внешних компонента — отдельные сервисы. Браузер входит через Apache APISIX. Учётные записи — Keycloak (OIDC). Решения — Open Policy Agent. LLM и MCP — agentgateway. Приложение видит их через адаптеры и переменные, не через встроенные клиенты этих продуктов.

Имена ресурсов развёртывания следуют стандарту. Код продукта — `linked-workspace`: namespace `linked-workspace-<env>`, образ `<registry>/linked-workspace/linked-workspace:<tag>`. Домен стандарта — `gov`, возможность — `archrepo`. `service.name` — `linked-workspace`. Метки: `mess.systems/product` = `linked-workspace`, `mess.systems/owner` = `team-architecture`, `mess.systems/env` — код окружения. `team-architecture` — нейтральное имя, не реальная группа доступа. В критериях приёмки нет адреса, IP и пути к секрету. Коды окружений: `dev`, `tst`, `stg`, `prd`, для песочницы продукта ещё `sbx`. Владелец — группа, не человек.

```mermaid
flowchart LR
  Browser["Browser"] --> APISIX["Apache APISIX"]
  APISIX --> App["linked-workspace process"]
  APISIX -.->|"OIDC"| Keycloak["Keycloak"]
  App -->|"oidc or proxy-headers"| Keycloak
  App -->|"policy adapter"| OPA["Open Policy Agent"]
  App -->|"LLM and MCP"| AGW["agentgateway"]
  AGW --> Model["Model provider"]
  App --> Files["Workspace files"]
```

Выбор `oidc` или `proxy-headers` делает оператор. Оба адаптера входят в продукт. Apache APISIX не заменяет PolicyEngine: шлюз аутентифицирует на входе, решение о действии над моделью принимает адаптер политики.
