# Каталог типовых требований

*Сгенерирован `scripts/generate.py`, не редактировать вручную.*

Выпуск каталога: **0.1.0**. Типовых требований: **53**. Профилей: **6**.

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

## Требования по доменам naming-standard

### adlc

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-ADLC-001](catalog/adlc/T-ADLC-001.md) | Ограничение сетевого выхода сред исполнения агентов | sandbox | MUST | proposed | agent-exec-baseline (MUST) | ai-enablement#M17, ai-enablement#M18 |
| [T-ADLC-002](catalog/adlc/T-ADLC-002.md) | Исполнение агентов без доступа к управлению контейнерами хоста | sandbox | MUST | proposed | agent-exec-baseline (MUST) | ai-enablement#M25 |
| [T-ADLC-003](catalog/adlc/T-ADLC-003.md) | Конфигурация и хуки из репозитория в прогонах без человека | sandbox | SHOULD | proposed | agent-exec-baseline (SHOULD) |  |

### ai

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-AI-001](catalog/ai/T-AI-001.md) | Вызовы моделей только через корпоративный AI-шлюз | gateway | MUST | proposed | ai-usage-baseline (MUST) | ai-enablement#M4, ai-enablement#M5 |
| [T-AI-002](catalog/ai/T-AI-002.md) | Атрибуция вызова модели человеку и прогону | gateway | MUST | proposed | ai-usage-baseline (MUST) | ai-enablement#M12 |
| [T-AI-003](catalog/ai/T-AI-003.md) | Экспорт трассировок вызовов моделей по OTLP | llm-traces | SHOULD | proposed | ai-usage-baseline (SHOULD) |  |
| [T-AI-004](catalog/ai/T-AI-004.md) | Бюджеты расходов на модели с блокировкой | gateway | MUST | proposed | ai-usage-baseline (MUST) | ai-enablement#M6 |
| [T-AI-005](catalog/ai/T-AI-005.md) | Собственный прайс моделей и валюта расчётов | gateway | SHOULD | proposed | ai-usage-baseline (SHOULD) |  |
| [T-AI-006](catalog/ai/T-AI-006.md) | Фильтры защиты данных для запросов и ответов моделей | guard | MUST | proposed | ai-usage-baseline (MUST) | ai-enablement#M7, ai-enablement#M8, ai-enablement#M9 |

### device

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-DEVICE-001](catalog/device/T-DEVICE-001.md) | Допуск к корпоративным данным по состоянию устройства | endpoint | SHOULD | proposed | iam-access-management (SHOULD) | iam-access-management#M24 |

### gov

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-GOV-001](catalog/gov/T-GOV-001.md) | Журнал аудита действий пользователей и агентов | audit | MUST | proposed | ent-baseline (MUST) |  |
| [T-GOV-002](catalog/gov/T-GOV-002.md) | Сроки хранения всех видов данных | policy | SHOULD | proposed | ent-baseline (SHOULD) |  |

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

### infra

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-INFRA-001](catalog/infra/T-INFRA-001.md) | Отказоустойчивое развёртывание в Kubernetes | k8s | SHOULD | proposed | ent-baseline (SHOULD) |  |

### obs

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-OBS-001](catalog/obs/T-OBS-001.md) | Метрики работы в формате OpenMetrics | metrics | SHOULD | proposed | ent-baseline (SHOULD) |  |
| [T-OBS-002](catalog/obs/T-OBS-002.md) | Правила оповещения для типовых отказов | alerts | SHOULD | proposed | ent-baseline (SHOULD) |  |

### sec

| ID | Название | Возможность | Уровень | Статус | Профили | Проверки blueprints |
|---|---|---|---|---|---|---|
| [T-SEC-001](catalog/sec/T-SEC-001.md) | Выгрузка журнала аудита в SIEM | siem | MUST | proposed | ent-baseline (MUST) |  |
| [T-SEC-002](catalog/sec/T-SEC-002.md) | Оповещения об аномалиях доступа | siem | SHOULD | proposed | iam-access-management (SHOULD) | iam-access-management#M25 |
| [T-SEC-003](catalog/sec/T-SEC-003.md) | Уведомление об инциденте с данными в сжатые сроки | siem | MUST | proposed | iam-access-management (MUST) | iam-access-management#M33 |

## Источники и где они используются

| Ключ | Источник | Используется в |
|---|---|---|
| `cis-controls-v8-1` | [CIS Critical Security Controls v8.1](https://www.cisecurity.org/controls/v8-1) | T-IAM-009, T-IAM-011, T-IAM-014, T-IAM-016, T-IAM-017, T-IAM-035 |
| `iso-27001-2022` | [ISO/IEC 27001:2022, Annex A](https://www.iso.org/standard/27001) | T-IAM-010, T-IAM-013, T-IAM-014, T-IAM-028, T-IAM-030, T-IAM-031, T-IAM-033, T-IAM-034 |
| `iso-29148` | [ISO/IEC/IEEE 29148:2018 Systems and software engineering — Life cycle processes — Requirements engineering](https://www.iso.org/standard/72089.html) | — |
| `k8s-disruptions` | [Kubernetes: Disruptions and PodDisruptionBudget](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) | T-INFRA-001 |
| `loopforge-0.4.3` | [Tencent LoopForge v0.4.3, релиз](https://github.com/Tencent/LoopForge/releases/tag/v0.4.3) | — |
| `nist-800-207` | [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) | T-DEVICE-001, T-IAM-024 |
| `nist-800-53r5` | [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) | T-IAM-009, T-IAM-010, T-IAM-011, T-IAM-012, T-IAM-013, T-IAM-014, T-IAM-015, T-IAM-016, T-IAM-017, T-IAM-025, T-IAM-026, T-IAM-027, T-IAM-028, T-IAM-029, T-IAM-030, T-IAM-032, T-IAM-033, T-IAM-035, T-SEC-003 |
| `nist-800-63b` | [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) | T-IAM-002, T-IAM-018, T-IAM-019, T-IAM-020, T-IAM-021, T-IAM-022, T-IAM-023 |
| `nist-800-92` | [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) | T-GOV-001, T-IAM-032, T-SEC-001, T-SEC-002 |
| `oidc-backchannel-logout` | [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) | T-IAM-001 |
| `oidc-core` | [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) | T-IAM-001, T-IAM-003 |
| `oidc-rp-logout` | [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) | T-IAM-001 |
| `openmetrics` | [OpenMetrics specification](https://prometheus.io/docs/specs/om/open_metrics_spec/) | T-OBS-001, T-OBS-002 |
| `otel-genai` | [OpenTelemetry semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) | T-AI-002, T-AI-003 |
| `otlp` | [OpenTelemetry Protocol (OTLP) specification](https://opentelemetry.io/docs/specs/otlp/) | T-AI-003 |
| `owasp-llm-top10` | [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | T-ADLC-001, T-ADLC-003, T-AI-006 |
| `rfc2119` | [RFC 2119: Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119) | — |
| `rfc5424` | [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) | T-SEC-001 |
| `rfc7636` | [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients (PKCE)](https://www.rfc-editor.org/rfc/rfc7636) | T-IAM-001 |
| `rfc7643` | [RFC 7643: System for Cross-domain Identity Management (SCIM): Core Schema](https://www.rfc-editor.org/rfc/rfc7643) | T-IAM-006 |
| `rfc7644` | [RFC 7644: System for Cross-domain Identity Management (SCIM): Protocol](https://www.rfc-editor.org/rfc/rfc7644) | T-IAM-006 |
| `rfc8174` | [RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174) | — |
| `spiffe-id` | [SPIFFE ID](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE-ID.md) | T-IAM-024 |
