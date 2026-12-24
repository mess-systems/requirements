---
id: T-OBS-003
title: Централизованный сбор структурированных логов и распределённых трассировок
type: OBS
scope: obs
capability: logs
status: draft
version: 1
owner: role-sre
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-OPS-OBS «Эксплуатация, наблюдаемость, доступность и мощности»'
- 'COBIT 7: DSS01, BAI04; ITIL (Version 5) / ITIL 4: Monitoring and event management, Availability management, Capacity and performance management; DORA: Monitoring and observability'
basis:
- otlp
tags:
- observability
- logs
- traces
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-OBS-003: Централизованный сбор структурированных логов и распределённых трассировок

## Требование
`req~T-OBS-003~1`

Приложения и платформенные компоненты должны отправлять структурированные логи и трассировки по стандартным протоколам (включая OpenTelemetry) в централизованное хранилище с установленным сроком хранения и исключением секретов.

Needs: impl, itest
Tags: observability, logs, traces

## Обоснование
Локальные текстовые логи на узлах теряются при перезапусках и не позволяют расследовать цепочку запросов.

## Критерии приёмки
- Логи содержат метку времени, уровень, идентификатор сервиса и трассировки
- Реализована очистка или запрет попадания секретов и чувствительных данных в телеметрию
