---
id: T-GOV-010
title: Система менеджмента качества и регулярные метрики процессов
type: GOV
scope: gov
capability: policy
status: draft
version: 1
owner: role-grc-manager
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-GRC-AUDIT «Качество, риски ИТ, соответствие и аудит»'
- 'COBIT 7: EDM03, APO11, APO12, DSS06, MEA01, MEA02, MEA03, MEA04; ITIL (Version 5) / ITIL 4: Risk management, Measurement and reporting, Continual improvement; NIST CSF 2.0: GV.RM, ID.IM'
tags:
- quality
- metrics
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-GOV-010: Система менеджмента качества и регулярные метрики процессов

## Требование
`req~T-GOV-010~1`

Ключевые ИТ-процессы должны иметь утверждённые показатели качества и результативности, целевые пороги, источник данных и цикл пересмотра с реестром инициатив непрерывного улучшения.

Needs: impl, itest
Tags: quality, metrics

## Обоснование
Без регулярного измерения невозможно объективно выявить деградацию процессов и подтвердить эффект улучшений.

## Критерии приёмки
- Для каждого ключевого процесса заданы измеримые показатели и владелец
- Отклонения ниже порога фиксируются в реестре улучшений со сроками
