---
id: T-OBS-004
title: Определение SLI/SLO и эксплуатационных дашбордов
type: OBS
scope: obs
capability: dashboards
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
- slo
- dashboards
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-OBS-004: Определение SLI/SLO и эксплуатационных дашбордов

## Требование
`req~T-OBS-004~1`

Для каждого критичного сервиса должны быть определены индикаторы уровня обслуживания (SLI), целевые значения (SLO) по доступности и задержкам, бюджет ошибок и дашборды состояния.

Needs: impl, itest
Tags: slo, dashboards

## Обоснование
Без явных SLO команды спорят о приоритете надёжности над новыми функциями.

## Критерии приёмки
- Для сервиса опубликован дашборд с текущим SLO и остатком бюджета ошибок
- При ускоренном расходовании бюджета ошибок срабатывает оповещение
