---
id: T-GOV-003
title: Документированная модель управления ИТ и матрица полномочий
type: GOV
scope: gov
capability: policy
status: draft
version: 1
owner: role-it-governance
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-IT-GOV «Управление ИТ, стратегия и портфель»'
- 'COBIT 7: EDM01, EDM02, EDM04, EDM05; COBIT 7: APO01, APO02, APO05; ITIL (Version 5) / ITIL 4: Strategy management, Portfolio management'
basis:
- iso-27001-2022
tags:
- governance
- cobit
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-GOV-003: Документированная модель управления ИТ и матрица полномочий

## Требование
`req~T-GOV-003~1`

Организация должна поддерживать утверждённую модель управления ИТ с перечнем органов принятия решений, их полномочий, периодичности заседаний и порядка эскалации.

Needs: impl, itest
Tags: governance, cobit

## Обоснование
Без формализованной модели полномочий решения принимаются несистемно, возникают дублирование и конфликты ответственности.

## Критерии приёмки
- Опубликован документ модели управления с перечнем ролей и прав принятия решений
- Матрица полномочий пересматривается не реже одного раза в год
