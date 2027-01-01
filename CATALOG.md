# Каталог типовых требований

*Сгенерирован `scripts/generate.py`, не редактировать вручную.*

Выпуск каталога: **0.1.0**. Типовых требований: **180**. Профилей: **7**.

Уровень (MUST, SHOULD, MAY) — сила формулировки по RFC 2119 и RFC 8174. Приоритет по MoSCoW задаёт проект в `adoption.yaml`.

## Профили

| Профиль | Вид | Версия | Статус | Blueprint | Включает | Пунктов (с включёнными) |
|---|---|---|---|---|---|---|
| [adlc-agent-delivery](profiles/classes/adlc-agent-delivery.yaml) | class | 0.1.0 | draft | adlc-agent-delivery | ent-baseline@0.1, ai-usage-baseline@0.1, agent-exec-baseline@0.1 | 0 (23) |
| [agent-exec-baseline](profiles/sets/agent-exec-baseline.yaml) | set | 0.1.0 | proposed |  |  | 3 (3) |
| [ai-enablement](profiles/classes/ai-enablement.yaml) | class | 0.1.0 | draft | ai-enablement | ent-baseline@0.1, ai-usage-baseline@0.1, agent-exec-baseline@0.1 | 0 (23) |
| [ai-usage-baseline](profiles/sets/ai-usage-baseline.yaml) | set | 0.1.0 | proposed |  |  | 6 (6) |
| [ent-baseline](profiles/sets/ent-baseline.yaml) | set | 0.1.0 | proposed |  |  | 14 (14) |
| [iam-access-management](profiles/classes/iam-access-management.yaml) | class | 0.1.0 | draft | iam-access-management | ent-baseline@0.1 | 30 (44) |
| [infra-backup](profiles/classes/infra-backup.yaml) | class | 0.1.0 | draft | infra-backup | ent-baseline@0.1 | 11 (25) |

## Требования по доменам naming-standard

### adlc

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-ADLC-001](catalog/adlc/T-ADLC-001.md) | Ограничение сетевого выхода сред исполнения агентов | sandbox | MUST | proposed | agent-exec-baseline (MUST) | ai-enablement#M17, ai-enablement#M18 |
| [T-ADLC-002](catalog/adlc/T-ADLC-002.md) | Исполнение агентов без доступа к управлению контейнерами хоста | sandbox | MUST | proposed | agent-exec-baseline (MUST) | ai-enablement#M25 |
| [T-ADLC-003](catalog/adlc/T-ADLC-003.md) | Конфигурация и хуки из репозитория в прогонах без человека | sandbox | SHOULD | proposed | agent-exec-baseline (SHOULD) |  |
| [T-ADLC-004](catalog/adlc/T-ADLC-004.md) | Обязательный прогон evals качества и безопасности в CI перед выпуском | evals | MUST | draft |  |  |
| [T-ADLC-005](catalog/adlc/T-ADLC-005.md) | Реестр ИИ-агентов, промптов и подключённых инструментов с владельцем | registry | MUST | draft |  |  |
| [T-ADLC-006](catalog/adlc/T-ADLC-006.md) | Ограничение автономности, прав и лимитов действий агентов | delivery | MUST | draft |  |  |

### ai

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-AI-001](catalog/ai/T-AI-001.md) | Вызовы моделей только через корпоративный AI-шлюз | gateway | MUST | proposed | ai-usage-baseline (MUST) | ai-enablement#M4, ai-enablement#M5 |
| [T-AI-002](catalog/ai/T-AI-002.md) | Атрибуция вызова модели человеку и прогону | gateway | MUST | proposed | ai-usage-baseline (MUST) | ai-enablement#M12 |
| [T-AI-003](catalog/ai/T-AI-003.md) | Экспорт трассировок вызовов моделей по OTLP | llm-traces | SHOULD | proposed | ai-usage-baseline (SHOULD) |  |
| [T-AI-004](catalog/ai/T-AI-004.md) | Бюджеты расходов на модели с блокировкой | gateway | MUST | proposed | ai-usage-baseline (MUST) | ai-enablement#M6 |
| [T-AI-005](catalog/ai/T-AI-005.md) | Собственный прайс моделей и валюта расчётов | gateway | SHOULD | proposed | ai-usage-baseline (SHOULD) |  |
| [T-AI-006](catalog/ai/T-AI-006.md) | Фильтры защиты данных для запросов и ответов моделей | guard | MUST | proposed | ai-usage-baseline (MUST) | ai-enablement#M7, ai-enablement#M8, ai-enablement#M9 |
| [T-AI-007](catalog/ai/T-AI-007.md) | Политика ответственного использования ИИ и матрица ролей MLSecOps | docs | MUST | draft |  |  |
| [T-AI-008](catalog/ai/T-AI-008.md) | Единый реестр систем ИИ с классификацией риска и описанием ресурсов | docs | MUST | draft |  |  |
| [T-AI-009](catalog/ai/T-AI-009.md) | Информирование заинтересованных сторон о применении и ограничениях ИИ | assistant | SHOULD | draft |  |  |
| [T-AI-010](catalog/ai/T-AI-010.md) | Документирование контекста, назначения и ограничений системы ИИ | docs | MUST | draft |  |  |
| [T-AI-011](catalog/ai/T-AI-011.md) | Оценка воздействия системы ИИ (AI Impact Assessment) | docs | MUST | draft |  |  |
| [T-AI-012](catalog/ai/T-AI-012.md) | Картирование режимов отказа и точек участия человека | guard | SHOULD | draft |  |  |
| [T-AI-013](catalog/ai/T-AI-013.md) | Проверка безопасности и целостности файлов ML-моделей | inference | MUST | draft |  |  |
| [T-AI-014](catalog/ai/T-AI-014.md) | Анализ ML/LLM-моделей на уязвимости до выпуска | guard | SHOULD | draft |  |  |
| [T-AI-015](catalog/ai/T-AI-015.md) | Проверка и повышение устойчивости (робастности) моделей | guard | SHOULD | draft |  |  |
| [T-AI-016](catalog/ai/T-AI-016.md) | Воспроизводимый реестр моделей и контроль версий релизов | docs | MUST | draft |  |  |
| [T-AI-017](catalog/ai/T-AI-017.md) | Защитные ограждения (guardrails) на входе, выходе и вызовах инструментов | guard | MUST | draft |  |  |
| [T-AI-018](catalog/ai/T-AI-018.md) | Регулярное тестирование ИИ на уязвимости в эксплуатации (red-teaming) | guard | SHOULD | draft |  |  |
| [T-AI-019](catalog/ai/T-AI-019.md) | Мониторинг дрейфа качества и механизм аварийной остановки (kill-switch) | llm-traces | MUST | draft |  |  |
| [T-AI-020](catalog/ai/T-AI-020.md) | Оценка и договорные требования к внешним ИИ-провайдерам | docs | MUST | draft |  |  |
| [T-AI-021](catalog/ai/T-AI-021.md) | Контроль и фильтрация данных, передаваемых во внешние модели | gateway | MUST | draft |  |  |
| [T-AI-022](catalog/ai/T-AI-022.md) | Мониторинг изменений версий, SLA и резервных маршрутов внешних ИИ-API | gateway | SHOULD | draft |  |  |

### biz

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-BIZ-001](catalog/biz/T-BIZ-001.md) | Утверждённый бюджет ИТ и контроль отклонений по статьям | billing | MUST | draft |  |  |
| [T-BIZ-002](catalog/biz/T-BIZ-002.md) | Разнесение стоимости ИТ-ресурсов по услугам и продуктам | billing | SHOULD | draft |  |  |
| [T-BIZ-003](catalog/biz/T-BIZ-003.md) | Реестр поставщиков с оценкой критичности, SLA и плана выхода | crm | MUST | draft |  |  |

### collab

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-COLLAB-001](catalog/collab/T-COLLAB-001.md) | Реестр статей базы знаний с владельцем и сроком пересмотра | wiki | MUST | draft |  |  |
| [T-COLLAB-002](catalog/collab/T-COLLAB-002.md) | Обязательная фиксация знаний при завершении задач и уходе сотрудников | wiki | SHOULD | draft |  |  |

### data

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-DATA-001](catalog/data/T-DATA-001.md) | Каталог наборов данных с метаданными и схемами | data-catalog | MUST | draft |  |  |
| [T-DATA-002](catalog/data/T-DATA-002.md) | Автоматические проверки качества при приёме и преобразовании | ingest | SHOULD | draft |  |  |
| [T-DATA-003](catalog/data/T-DATA-003.md) | Прослеживаемость происхождения данных (lineage) | warehouse | SHOULD | draft |  |  |
| [T-DATA-004](catalog/data/T-DATA-004.md) | Версионирование миграций схем БД в системе контроля версий | sql | MUST | draft |  |  |
| [T-DATA-005](catalog/data/T-DATA-005.md) | Предварительная проверка миграций на совместимость и план восстановления | transform | MUST | draft | infra-backup (MUST) |  |
| [T-DATA-006](catalog/data/T-DATA-006.md) | Запрет ручных изменений схемы в продуктивных базах данных | sql | MUST | draft |  |  |
| [T-DATA-007](catalog/data/T-DATA-007.md) | Происхождение, лицензионная чистота и версионирование ИИ-датасетов | data-catalog | MUST | draft |  |  |
| [T-DATA-008](catalog/data/T-DATA-008.md) | Контроль прав доступа, фильтрация и актуальность баз знаний RAG | docstore | MUST | draft |  |  |
| [T-DATA-009](catalog/data/T-DATA-009.md) | Защита выборок и баз знаний от отравления и скрытых инструкций | ingest | SHOULD | draft |  |  |

### device

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-DEVICE-001](catalog/device/T-DEVICE-001.md) | Допуск к корпоративным данным по состоянию устройства | endpoint | SHOULD | proposed | iam-access-management (SHOULD) | iam-access-management#M24 |

### gov

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-GOV-001](catalog/gov/T-GOV-001.md) | Журнал аудита действий пользователей и агентов | audit | MUST | proposed | ent-baseline (MUST) |  |
| [T-GOV-002](catalog/gov/T-GOV-002.md) | Сроки хранения всех видов данных | policy | SHOULD | proposed | ent-baseline (SHOULD) |  |
| [T-GOV-003](catalog/gov/T-GOV-003.md) | Документированная модель управления ИТ и матрица полномочий | policy | MUST | draft |  |  |
| [T-GOV-004](catalog/gov/T-GOV-004.md) | Связь стратегии ИТ с измеримыми целями организации | policy | MUST | draft |  |  |
| [T-GOV-005](catalog/gov/T-GOV-005.md) | Единый реестр портфеля инициатив с оценкой выгод и затрат | catalog | MUST | draft |  |  |
| [T-GOV-006](catalog/gov/T-GOV-006.md) | План коммуникации и отчётности для заинтересованных сторон | policy | SHOULD | draft |  |  |
| [T-GOV-007](catalog/gov/T-GOV-007.md) | Актуальный репозиторий архитектуры и эталонных моделей | archrepo | MUST | draft |  |  |
| [T-GOV-008](catalog/gov/T-GOV-008.md) | Фиксация значимых архитектурных решений в формате ADR | adr | MUST | draft |  |  |
| [T-GOV-009](catalog/gov/T-GOV-009.md) | Регламент технологических экспериментов и вывода в стандарт | catalog | SHOULD | draft |  |  |
| [T-GOV-010](catalog/gov/T-GOV-010.md) | Система менеджмента качества и регулярные метрики процессов | policy | SHOULD | draft | infra-backup (SHOULD) |  |
| [T-GOV-011](catalog/gov/T-GOV-011.md) | Единый реестр рисков ИТ и критерии приемлемости риска | policy | MUST | draft |  |  |
| [T-GOV-012](catalog/gov/T-GOV-012.md) | Матрица внутренних контролей и применимых внешних требований | audit | MUST | draft |  |  |
| [T-GOV-013](catalog/gov/T-GOV-013.md) | План независимых проверок и отслеживание замечаний аудита | audit | SHOULD | draft |  |  |
| [T-GOV-014](catalog/gov/T-GOV-014.md) | План организационных изменений для значимых внедрений | policy | SHOULD | draft |  |  |
| [T-GOV-015](catalog/gov/T-GOV-015.md) | Матрица компетенций и план закрытия дефицита навыков | catalog | SHOULD | draft |  |  |
| [T-GOV-016](catalog/gov/T-GOV-016.md) | Утверждённые политики ИБ и порядок исключений | policy | MUST | draft |  |  |
| [T-GOV-017](catalog/gov/T-GOV-017.md) | Распределение ролей и ответственности в ИБ и DevSecOps | policy | MUST | draft |  |  |
| [T-GOV-018](catalog/gov/T-GOV-018.md) | Целевые метрики и регулярный надзор за программой ИБ | audit | SHOULD | draft |  |  |
| [T-GOV-019](catalog/gov/T-GOV-019.md) | Актуальный реестр конфигурационных единиц и их зависимостей (CMDB) | cmdb | MUST | draft |  |  |
| [T-GOV-020](catalog/gov/T-GOV-020.md) | Учёт жизненного цикла аппаратных и программных активов | cmdb | SHOULD | draft |  |  |
| [T-GOV-021](catalog/gov/T-GOV-021.md) | Политика владения и жизненного цикла корпоративных данных | policy | MUST | draft |  |  |

### iam

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-IAM-001](catalog/iam/T-IAM-001.md) | Вход пользователей через корпоративный IdP по OpenID Connect | sso | MUST | proposed | ent-baseline (MUST) |  |
| [T-IAM-002](catalog/iam/T-IAM-002.md) | Второй фактор для каждого интерактивного входа | sso | MUST | proposed | ent-baseline (MUST) | ai-enablement#M3 |
| [T-IAM-003](catalog/iam/T-IAM-003.md) | Роли и членство из групп поставщика идентичностей | sso | MUST | proposed | ent-baseline (MUST) |  |
| [T-IAM-004](catalog/iam/T-IAM-004.md) | Изоляция чтения между проектами | sso | MUST | proposed | ent-baseline (MUST) |  |
| [T-IAM-005](catalog/iam/T-IAM-005.md) | Настраиваемые роли и права | sso | SHOULD | proposed | ent-baseline (SHOULD) |  |
| [T-IAM-006](catalog/iam/T-IAM-006.md) | Автоматическое заведение и отключение учётных записей | directory | SHOULD | proposed | ent-baseline (SHOULD) |  |
| [T-IAM-007](catalog/iam/T-IAM-007.md) | Фоновые задачи от сервисной учётной записи | directory | SHOULD | proposed | ent-baseline (SHOULD) |  |
| [T-IAM-008](catalog/iam/T-IAM-008.md) | Секреты из внешнего хранилища секретов | secrets | MUST | proposed | ent-baseline (MUST) |  |
| [T-IAM-009](catalog/iam/T-IAM-009.md) | Реестр сервисных и технических учётных записей с владельцем | directory | MUST | proposed | iam-access-management (MUST) | iam-access-management#M14 |
| [T-IAM-010](catalog/iam/T-IAM-010.md) | Отдельная административная учётная запись для привилегированных действий | directory | MUST | proposed | iam-access-management (MUST) | iam-access-management#M4 |
| [T-IAM-011](catalog/iam/T-IAM-011.md) | Привилегированный доступ на ограниченное время и с основанием | authz | MUST | proposed | iam-access-management (MUST) | iam-access-management#M5, iam-access-management#M6 |
| [T-IAM-012](catalog/iam/T-IAM-012.md) | Аварийная учётная запись: запечатанный секрет, оповещение, смена после использования | authz | MUST | proposed | iam-access-management (MUST) | iam-access-management#M7 |
| [T-IAM-013](catalog/iam/T-IAM-013.md) | Проверка конфликтов обязанностей при выдаче прав | authz | SHOULD | proposed | iam-access-management (SHOULD) | iam-access-management#M8 |
| [T-IAM-014](catalog/iam/T-IAM-014.md) | Периодический пересмотр прав доступа | authz | MUST | proposed | iam-access-management (MUST) | iam-access-management#M10 |
| [T-IAM-015](catalog/iam/T-IAM-015.md) | Отзыв прежних ролей при переводе сотрудника | directory | MUST | proposed | iam-access-management (MUST) | iam-access-management#M11 |
| [T-IAM-016](catalog/iam/T-IAM-016.md) | Блокировка доступа при увольнении и окончании договора | directory | MUST | proposed | iam-access-management (MUST) | iam-access-management#M12 |
| [T-IAM-017](catalog/iam/T-IAM-017.md) | Автоматическая блокировка неиспользуемых учётных записей | directory | SHOULD | proposed | iam-access-management (SHOULD) | iam-access-management#M13 |
| [T-IAM-018](catalog/iam/T-IAM-018.md) | Фишингоустойчивый второй фактор для привилегированных и внешних пользователей | sso | MUST | proposed | iam-access-management (MUST) | iam-access-management#M2 |
| [T-IAM-019](catalog/iam/T-IAM-019.md) | Запрет SMS и голосовых вызовов как фактора аутентификации | sso | SHOULD | proposed | iam-access-management (SHOULD) | iam-access-management#M3 |
| [T-IAM-020](catalog/iam/T-IAM-020.md) | Регистрация и восстановление аутентификаторов без ослабления защиты | sso | SHOULD | proposed | iam-access-management (SHOULD) | iam-access-management#M16, iam-access-management#M27 |
| [T-IAM-021](catalog/iam/T-IAM-021.md) | Отзыв утерянного аутентификатора в заданный срок | sso | MUST | proposed | iam-access-management (MUST) | iam-access-management#M16 |
| [T-IAM-022](catalog/iam/T-IAM-022.md) | Верхний предел срока жизни сессий и токенов | sso | MUST | proposed | iam-access-management (MUST) | iam-access-management#M15 |
| [T-IAM-023](catalog/iam/T-IAM-023.md) | Требования к паролям там, где пароли остаются | passwords | SHOULD | proposed | iam-access-management (SHOULD) | iam-access-management#M17 |
| [T-IAM-024](catalog/iam/T-IAM-024.md) | Идентичность нагрузки вместо статического пароля | spiffe | SHOULD | proposed | iam-access-management (SHOULD) | iam-access-management#M18 |
| [T-IAM-025](catalog/iam/T-IAM-025.md) | Краткоживущие токены автоматизации с привязкой к источнику | secrets | MUST | proposed | iam-access-management (MUST) | iam-access-management#M19 |
| [T-IAM-026](catalog/iam/T-IAM-026.md) | Ротация секретов при уходе владельца и по расписанию | secrets | MUST | proposed | iam-access-management (MUST) | iam-access-management#M21 |
| [T-IAM-027](catalog/iam/T-IAM-027.md) | Секреты не попадают в репозитории и образы | secrets | MUST | proposed | iam-access-management (MUST) | iam-access-management#M20 |
| [T-IAM-028](catalog/iam/T-IAM-028.md) | Именная внешняя учётная запись с датой окончания | b2b | MUST | proposed | iam-access-management (MUST) | iam-access-management#M22 |
| [T-IAM-029](catalog/iam/T-IAM-029.md) | Доступ подрядчика к продуктивной среде только через контролируемый канал | b2b | MUST | proposed | iam-access-management (MUST) | iam-access-management#M23 |
| [T-IAM-030](catalog/iam/T-IAM-030.md) | Заявка на доступ с основанием, владельцем и сроком | authz | MUST | proposed | iam-access-management (MUST) | iam-access-management#M9 |
| [T-IAM-031](catalog/iam/T-IAM-031.md) | Паспорт роли с владельцем и периодом пересмотра | authz | SHOULD | proposed | iam-access-management (SHOULD) | iam-access-management#M26 |
| [T-IAM-032](catalog/iam/T-IAM-032.md) | Журнал событий аутентификации | sso | MUST | proposed | iam-access-management (MUST) | iam-access-management#M29 |
| [T-IAM-033](catalog/iam/T-IAM-033.md) | Журнал изменений учётных записей, ролей и согласований | authz | MUST | proposed | iam-access-management (MUST) | iam-access-management#M30 |
| [T-IAM-034](catalog/iam/T-IAM-034.md) | Уникальные идентификаторы учётных записей без повторного использования | directory | MUST | proposed | iam-access-management (MUST) | iam-access-management#M31 |
| [T-IAM-035](catalog/iam/T-IAM-035.md) | Запрет паролей по умолчанию и общих паролей | passwords | MUST | proposed | iam-access-management (MUST) | iam-access-management#M32 |
| [T-IAM-036](catalog/iam/T-IAM-036.md) | Реестр секретов с владельцем | secrets | MUST | draft |  |  |
| [T-IAM-037](catalog/iam/T-IAM-037.md) | Автоматическая доставка секретов потребителям | secrets | MUST | draft |  |  |
| [T-IAM-038](catalog/iam/T-IAM-038.md) | Динамические секреты для поддерживающих систем | secrets | SHOULD | draft |  |  |
| [T-IAM-039](catalog/iam/T-IAM-039.md) | Отзыв и замена найденного секрета в заданный срок | secrets | MUST | draft |  |  |
| [T-IAM-040](catalog/iam/T-IAM-040.md) | Журнал аудита доступа к секретам | secrets | MUST | draft |  |  |
| [T-IAM-041](catalog/iam/T-IAM-041.md) | Передача секретов между людьми только через хранилище | secrets | MUST | draft |  |  |
| [T-IAM-042](catalog/iam/T-IAM-042.md) | Федеративный выход из сессий (single logout) при отзыве доступа | sso | SHOULD | draft |  |  |
| [T-IAM-043](catalog/iam/T-IAM-043.md) | Централизованная точка принятия решений по доступу (PDP/PEP) | authz | SHOULD | draft |  |  |
| [T-IAM-044](catalog/iam/T-IAM-044.md) | Запись и контроль привилегированных сеансов в продуктивных средах | authz | SHOULD | draft |  |  |
| [T-IAM-045](catalog/iam/T-IAM-045.md) | Обязательный инструктаж по ИБ при онбординге и перед выдачей расширенного доступа | directory | MUST | draft |  |  |

### infra

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-INFRA-001](catalog/infra/T-INFRA-001.md) | Отказоустойчивое развёртывание в Kubernetes | k8s | SHOULD | proposed | ent-baseline (SHOULD) |  |
| [T-INFRA-002](catalog/infra/T-INFRA-002.md) | Декларативное описание инфраструктуры как кода | compute | MUST | draft |  |  |
| [T-INFRA-003](catalog/infra/T-INFRA-003.md) | Платформенные шаблоны самообслуживания с базовыми политиками | k8s | SHOULD | draft |  |  |
| [T-INFRA-004](catalog/infra/T-INFRA-004.md) | Логическая и сетевая изоляция сред разработки, теста и продуктива | storage | MUST | draft |  |  |
| [T-INFRA-005](catalog/infra/T-INFRA-005.md) | Определение RTO и RPO по критичности бизнес-услуг | backup | MUST | draft | infra-backup (MUST) |  |
| [T-INFRA-006](catalog/infra/T-INFRA-006.md) | Автоматизированное резервное копирование с защитой копий от удаления | backup | MUST | draft | infra-backup (MUST) |  |
| [T-INFRA-007](catalog/infra/T-INFRA-007.md) | Регулярные учения по восстановлению с замером фактических RTO/RPO | backup | MUST | draft | infra-backup (MUST) |  |
| [T-INFRA-008](catalog/infra/T-INFRA-008.md) | Актуальный план непрерывности и аварийного восстановления (DRP) | compute | SHOULD | draft | infra-backup (SHOULD) |  |
| [T-INFRA-009](catalog/infra/T-INFRA-009.md) | Защита резервных копий от системы, которая их создаёт | backup | MUST | draft | infra-backup (MUST) | infra-backup#M22, infra-backup#M23 |

### itsm

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-ITSM-001](catalog/itsm/T-ITSM-001.md) | Единый каталог услуг с владельцами и условиями предоставления | service-desk | MUST | draft |  |  |
| [T-ITSM-002](catalog/itsm/T-ITSM-002.md) | Соглашения SLA с измеримыми показателями и регулярной отчётностью | service-desk | MUST | draft |  |  |
| [T-ITSM-003](catalog/itsm/T-ITSM-003.md) | Чек-лист проектирования услуги перед выводом в эксплуатацию | service-desk | SHOULD | draft |  |  |
| [T-ITSM-004](catalog/itsm/T-ITSM-004.md) | Спецификация и трассируемость требований до проверок | change | MUST | draft |  |  |
| [T-ITSM-005](catalog/itsm/T-ITSM-005.md) | Координация зависимостей и выгод на уровне программы | change | SHOULD | draft |  |  |
| [T-ITSM-006](catalog/itsm/T-ITSM-006.md) | Управляемый жизненный цикл проекта и контроль закрытия | change | MUST | draft |  |  |
| [T-ITSM-007](catalog/itsm/T-ITSM-007.md) | Единая точка приёма и классификации обращений | service-desk | MUST | draft |  |  |
| [T-ITSM-008](catalog/itsm/T-ITSM-008.md) | Процесс реагирования и коммуникации при инцидентах | service-desk | MUST | draft |  |  |
| [T-ITSM-009](catalog/itsm/T-ITSM-009.md) | Каталог типовых запросов на обслуживание с моделями исполнения | service-desk | SHOULD | draft |  |  |
| [T-ITSM-010](catalog/itsm/T-ITSM-010.md) | Анализ первопричин и база известных ошибок | service-desk | MUST | draft |  |  |
| [T-ITSM-011](catalog/itsm/T-ITSM-011.md) | Классификация изменений по риску и облегчённое согласование | change | MUST | draft |  |  |
| [T-ITSM-012](catalog/itsm/T-ITSM-012.md) | Обязательный план отката и оценки влияния до выката | change | MUST | draft |  |  |
| [T-ITSM-013](catalog/itsm/T-ITSM-013.md) | Управление версиями и заметками о релизах | change | SHOULD | draft |  |  |
| [T-ITSM-014](catalog/itsm/T-ITSM-014.md) | Предварительная валидация и приёмка изменений перед продуктивом | change | MUST | draft |  |  |

### net

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-NET-001](catalog/net/T-NET-001.md) | Сетевая сегментация и политика запрета по умолчанию | firewall | MUST | draft |  |  |
| [T-NET-002](catalog/net/T-NET-002.md) | Шифрование и взаимная аутентификация межсервисного трафика | mesh | SHOULD | draft |  |  |

### obs

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-OBS-001](catalog/obs/T-OBS-001.md) | Метрики работы в формате OpenMetrics | metrics | SHOULD | proposed | ent-baseline (SHOULD) |  |
| [T-OBS-002](catalog/obs/T-OBS-002.md) | Правила оповещения для типовых отказов | alerts | SHOULD | proposed | ent-baseline (SHOULD) |  |
| [T-OBS-003](catalog/obs/T-OBS-003.md) | Централизованный сбор структурированных логов и распределённых трассировок | logs | MUST | draft | infra-backup (MUST) |  |
| [T-OBS-004](catalog/obs/T-OBS-004.md) | Определение SLI/SLO и эксплуатационных дашбордов | dashboards | SHOULD | draft |  |  |
| [T-OBS-005](catalog/obs/T-OBS-005.md) | Прогнозирование и контроль мощностей и производительности | metrics | SHOULD | draft | infra-backup (SHOULD) |  |
| [T-OBS-006](catalog/obs/T-OBS-006.md) | Фильтрация, дедупликация и корреляция операционных событий | alerts | SHOULD | draft |  |  |

### sdlc

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-SDLC-001](catalog/sdlc/T-SDLC-001.md) | Хранение кода и конфигураций в системе контроля версий с защитой веток | git | MUST | draft |  |  |
| [T-SDLC-002](catalog/sdlc/T-SDLC-002.md) | Обязательное код-ревью перед слиянием в основную ветку | git | MUST | draft |  |  |
| [T-SDLC-003](catalog/sdlc/T-SDLC-003.md) | Короткие ветки и разработка от основной ветки | git | SHOULD | draft |  |  |
| [T-SDLC-004](catalog/sdlc/T-SDLC-004.md) | Контроль сопровождаемости кода и учёт технического долга | git | SHOULD | draft |  |  |
| [T-SDLC-005](catalog/sdlc/T-SDLC-005.md) | Воспроизводимый конвейер непрерывной интеграции | ci | MUST | draft |  |  |
| [T-SDLC-006](catalog/sdlc/T-SDLC-006.md) | Автоматизированное тестирование как обязательный этап конвейера | ci | MUST | draft |  |  |
| [T-SDLC-007](catalog/sdlc/T-SDLC-007.md) | Автоматизированное развёртывание одного и того же артефакта по средам | gitops | SHOULD | draft |  |  |
| [T-SDLC-008](catalog/sdlc/T-SDLC-008.md) | Поддержка постепенного выката и управляемого отката | gitops | SHOULD | draft |  |  |
| [T-SDLC-009](catalog/sdlc/T-SDLC-009.md) | Автоматическая генерация и хранение SBOM для каждого релиза | oci | SHOULD | draft |  |  |
| [T-SDLC-010](catalog/sdlc/T-SDLC-010.md) | Криптографическая подпись артефактов и проверка при развёртывании | oci | MUST | draft |  |  |
| [T-SDLC-011](catalog/sdlc/T-SDLC-011.md) | Контроль внешних зависимостей, доверенные реестры и проверка Dockerfile | packages | MUST | draft |  |  |
| [T-SDLC-012](catalog/sdlc/T-SDLC-012.md) | Изоляция и укрепление сборочных конвейеров, SCM и серверов сборки | ci | MUST | draft |  |  |

### sec

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-SEC-001](catalog/sec/T-SEC-001.md) | Выгрузка журнала аудита в SIEM | siem | MUST | proposed | ent-baseline (MUST) |  |
| [T-SEC-002](catalog/sec/T-SEC-002.md) | Оповещения об аномалиях доступа | siem | SHOULD | proposed | iam-access-management (SHOULD) | iam-access-management#M25 |
| [T-SEC-003](catalog/sec/T-SEC-003.md) | Уведомление об инциденте с данными в сжатые сроки | siem | MUST | proposed | iam-access-management (MUST) | iam-access-management#M33 |
| [T-SEC-004](catalog/sec/T-SEC-004.md) | Сканирование секретов по истории, IaC, образам и журналам сборок | scan | MUST | draft |  |  |
| [T-SEC-005](catalog/sec/T-SEC-005.md) | Классификация данных по уровню конфиденциальности | scan | MUST | draft |  |  |
| [T-SEC-006](catalog/sec/T-SEC-006.md) | Шифрование данных при передаче и хранении | scan | MUST | draft |  |  |
| [T-SEC-007](catalog/sec/T-SEC-007.md) | Управление жизненным циклом криптографических ключей и сертификатов | scan | MUST | draft |  |  |
| [T-SEC-008](catalog/sec/T-SEC-008.md) | Обезличивание данных для тестов и подтверждённое удаление по сроку | scan | SHOULD | draft |  |  |
| [T-SEC-009](catalog/sec/T-SEC-009.md) | Моделирование угроз и требования ИБ на этапе проектирования | scan | MUST | draft |  |  |
| [T-SEC-010](catalog/sec/T-SEC-010.md) | Автоматический анализ кода, зависимостей и IaC в CI | scan | MUST | draft |  |  |
| [T-SEC-011](catalog/sec/T-SEC-011.md) | Динамическое тестирование (DAST) и проверки требований ИБ в preprod | scan | SHOULD | draft |  |  |
| [T-SEC-012](catalog/sec/T-SEC-012.md) | Ручное ревью безопасности и пентест критичных релизов | scan | SHOULD | draft |  |  |
| [T-SEC-013](catalog/sec/T-SEC-013.md) | Непрерывное сканирование уязвимостей и консолидация результатов | vuln | MUST | draft |  |  |
| [T-SEC-014](catalog/sec/T-SEC-014.md) | Приоритизация уязвимостей по риску и SLA устранения | vuln | MUST | draft |  |  |
| [T-SEC-015](catalog/sec/T-SEC-015.md) | Подтверждение исправления и временный учёт исключений | vuln | MUST | draft |  |  |
| [T-SEC-016](catalog/sec/T-SEC-016.md) | Анализ причин повторяющихся уязвимостей и информирование | vuln | SHOULD | draft |  |  |
| [T-SEC-017](catalog/sec/T-SEC-017.md) | Укрепление конфигураций ОС, кластеров и контейнеров по базовым профилям | ids | MUST | draft |  |  |
| [T-SEC-018](catalog/sec/T-SEC-018.md) | Мониторинг и защита среды исполнения (runtime) от аномальной активности | ids | SHOULD | draft |  |  |
| [T-SEC-019](catalog/sec/T-SEC-019.md) | Регулярная проверка защищённости периметра и устойчивости продуктивных сервисов | vuln | SHOULD | draft |  |  |
| [T-SEC-020](catalog/sec/T-SEC-020.md) | Непрерывный сбор и корреляция событий безопасности (SIEM) | siem | MUST | draft |  |  |
| [T-SEC-021](catalog/sec/T-SEC-021.md) | Классификация, триаж и расследование инцидентов ИБ | siem | MUST | draft |  |  |
| [T-SEC-022](catalog/sec/T-SEC-022.md) | Плейбуки сдерживания, восстановления и коммуникации при инцидентах ИБ | siem | MUST | draft | infra-backup (MUST) |  |
| [T-SEC-023](catalog/sec/T-SEC-023.md) | Разбор уроков и обновление детектов после инцидента ИБ | siem | SHOULD | draft |  |  |
| [T-SEC-024](catalog/sec/T-SEC-024.md) | Ролевое обучение безопасной разработке для инженеров | scan | SHOULD | draft |  |  |
| [T-SEC-025](catalog/sec/T-SEC-025.md) | Актуальная база знаний и практических руководств по ИБ | scan | SHOULD | draft |  |  |
| [T-SEC-026](catalog/sec/T-SEC-026.md) | Регулярная проверка осведомлённости и учебные сценарии | scan | SHOULD | draft |  |  |
| [T-SEC-027](catalog/sec/T-SEC-027.md) | Оценка и реестр рисков информационной безопасности | vuln | MUST | draft |  |  |
| [T-SEC-028](catalog/sec/T-SEC-028.md) | Обнаружение шифрования и компрометации данных до удаления резервных копий | siem | MUST | draft | infra-backup (MUST) | infra-backup#M24, infra-backup#M25 |

## Источники и где они используются

| Ключ | Источник | Используется в |
|---|---|---|
| `cis-controls-v8-1` | [CIS Critical Security Controls v8.1](https://www.cisecurity.org/controls/v8-1) | T-IAM-009, T-IAM-011, T-IAM-014, T-IAM-016, T-IAM-017, T-IAM-035, T-SEC-013, T-SEC-017 |
| `iso-27001-2022` | [ISO/IEC 27001:2022, Annex A](https://www.iso.org/standard/27001) | T-GOV-003, T-GOV-011, T-GOV-016, T-IAM-010, T-IAM-013, T-IAM-014, T-IAM-028, T-IAM-030, T-IAM-031, T-IAM-033, T-IAM-034, T-SEC-005, T-SEC-027 |
| `iso-29148` | [ISO/IEC/IEEE 29148:2018 Systems and software engineering — Life cycle processes — Requirements engineering](https://www.iso.org/standard/72089.html) | T-ITSM-004 |
| `k8s-disruptions` | [Kubernetes: Disruptions and PodDisruptionBudget](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) | T-INFRA-001 |
| `loopforge-0.4.3` | [Tencent LoopForge v0.4.3, релиз](https://github.com/Tencent/LoopForge/releases/tag/v0.4.3) | — |
| `nist-800-207` | [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) | T-DEVICE-001, T-IAM-024, T-IAM-043, T-NET-001, T-NET-002 |
| `nist-800-53r5` | [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) | T-IAM-009, T-IAM-010, T-IAM-011, T-IAM-012, T-IAM-013, T-IAM-014, T-IAM-015, T-IAM-016, T-IAM-017, T-IAM-025, T-IAM-026, T-IAM-027, T-IAM-028, T-IAM-029, T-IAM-030, T-IAM-032, T-IAM-033, T-IAM-035, T-IAM-036, T-SEC-003, T-SEC-006, T-SEC-007, T-SEC-009, T-SEC-027 |
| `nist-800-63b` | [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) | T-IAM-002, T-IAM-018, T-IAM-019, T-IAM-020, T-IAM-021, T-IAM-022, T-IAM-023 |
| `nist-800-92` | [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) | T-GOV-001, T-IAM-032, T-IAM-040, T-SEC-001, T-SEC-002, T-SEC-020 |
| `oidc-backchannel-logout` | [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) | T-IAM-001, T-IAM-042 |
| `oidc-core` | [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) | T-IAM-001, T-IAM-003 |
| `oidc-rp-logout` | [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) | T-IAM-001 |
| `openmetrics` | [OpenMetrics specification](https://prometheus.io/docs/specs/om/open_metrics_spec/) | T-OBS-001, T-OBS-002 |
| `otel-genai` | [OpenTelemetry semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) | T-AI-002, T-AI-003 |
| `otlp` | [OpenTelemetry Protocol (OTLP) specification](https://opentelemetry.io/docs/specs/otlp/) | T-AI-003, T-OBS-003 |
| `owasp-llm-top10` | [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | T-ADLC-001, T-ADLC-003, T-AI-006, T-AI-014, T-AI-017 |
| `rfc2119` | [RFC 2119: Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119) | — |
| `rfc5424` | [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) | T-SEC-001 |
| `rfc7636` | [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients (PKCE)](https://www.rfc-editor.org/rfc/rfc7636) | T-IAM-001 |
| `rfc7643` | [RFC 7643: System for Cross-domain Identity Management (SCIM): Core Schema](https://www.rfc-editor.org/rfc/rfc7643) | T-IAM-006 |
| `rfc7644` | [RFC 7644: System for Cross-domain Identity Management (SCIM): Protocol](https://www.rfc-editor.org/rfc/rfc7644) | T-IAM-006 |
| `rfc8174` | [RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174) | — |
| `spiffe-id` | [SPIFFE ID](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE-ID.md) | T-IAM-024, T-NET-002 |
