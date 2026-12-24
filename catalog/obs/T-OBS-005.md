---
id: T-OBS-005
title: Прогнозирование и контроль мощностей и производительности
type: OBS
scope: obs
capability: metrics
status: draft
version: 1
owner: role-sre
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-OPS-OBS «Эксплуатация, наблюдаемость, доступность и мощности»'
- 'COBIT 7: DSS01, BAI04; ITIL (Version 5) / ITIL 4: Monitoring and event management, Availability management, Capacity and performance management; DORA: Monitoring and observability'
tags:
- capacity
- performance
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-OBS-005: Прогнозирование и контроль мощностей и производительности

## Требование
`req~T-OBS-005~1`

Организация должна отслеживать тренды потребления вычислительных ресурсов, хранилищ и сетевой полосы, проводить нагрузочное тестирование критичных сервисов и заблаговременно планировать расширение мощностей.

Needs: impl, itest
Tags: capacity, performance

## Обоснование
Реактивное добавление ресурсов после отказа приводит к простоям на пиках нагрузки.

## Критерии приёмки
- Настроены предупреждения о прогнозируемом исчерпании ключевых ресурсов
- Не реже одного раза в квартал пересматривается запас ёмкости критичных систем
