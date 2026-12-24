---
id: T-GOV-008
title: Фиксация значимых архитектурных решений в формате ADR
type: GOV
scope: gov
capability: adr
status: draft
version: 1
owner: role-enterprise-architect
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-EA-INNOV «Корпоративная архитектура и инновации»'
- 'COBIT 7: APO03, APO04; ITIL (Version 5) / ITIL 4: Architecture management; DORA: Loosely coupled teams'
tags:
- adr
- architecture
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-GOV-008: Фиксация значимых архитектурных решений в формате ADR

## Требование
`req~T-GOV-008~1`

Каждое архитектурное решение, влияющее на несколько систем, стандарты интеграции, безопасность или стоимость владения, должно оформляться записью ADR с контекстом, альтернативами и последствиями.

Needs: impl, itest
Tags: adr, architecture

## Обоснование
Устные договорённости теряются при смене команд и приводят к повторному обсуждению или нарушению ограничений.

## Критерии приёмки
- Запись ADR хранится в репозитории и имеет статус, дату и ответственного
- Устаревшие ADR помечаются как заменённые со ссылкой на новое решение
