---
id: T-GOV-007
title: Актуальный репозиторий архитектуры и эталонных моделей
type: GOV
scope: gov
capability: archrepo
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
- architecture
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-GOV-007: Актуальный репозиторий архитектуры и эталонных моделей

## Требование
`req~T-GOV-007~1`

Организация должна вести версионируемый репозиторий архитектуры с текущим и целевым состоянием ключевых систем, их интерфейсов и потоков данных.

Needs: impl, itest
Tags: architecture

## Обоснование
Без общего источника правды о системах решения принимаются на устаревших схемах и возрастает риск сбоев интеграций.

## Критерии приёмки
- Ключевые системы и интеграции представлены в репозитории с назначенным владельцем
- Изменения архитектуры проходят проверку и версионируются вместе с кодом или моделями
