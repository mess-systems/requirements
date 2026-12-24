---
id: T-OBS-006
title: 'Фильтрация, дедупликация и корреляция операционных событий'
type: OBS
scope: obs
capability: alerts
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
- events
- alerting
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-OBS-006: Фильтрация, дедупликация и корреляция операционных событий

## Требование
`req~T-OBS-006~1`

Система мониторинга событий должна группировать повторяющиеся оповещения, подавлять каскадные тревоги от известного корневого сбоя и привязывать каждое критичное оповещение к инструкции по действиям (runbook).

Needs: impl, itest
Tags: events, alerting

## Обоснование
Поток шумящих оповещений вызывает усталость дежурных и пропуск реальных аварий.

## Критерии приёмки
- Каждое критичное правило оповещения содержит ссылку на актуальный runbook
- Периодически пересматриваются и удаляются ложные и неинформативные алерты
