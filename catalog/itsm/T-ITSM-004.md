---
id: T-ITSM-004
title: Спецификация и трассируемость требований до проверок
type: ITSM
scope: itsm
capability: change
status: draft
version: 1
owner: role-business-analyst
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-REQ-PPM «Управление требованиями, программами и проектами»'
- 'COBIT 7: BAI01, BAI02, BAI11; ITIL (Version 5) / ITIL 4: Business analysis, Project management'
basis:
- iso-29148
tags:
- requirements
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-004: Спецификация и трассируемость требований до проверок

## Требование
`req~T-ITSM-004~1`

Функциональные и нефункциональные требования должны иметь уникальный идентификатор, владельца, критерии приёмки, статус и связь с задачами реализации и проверками.

Needs: impl, itest
Tags: requirements

## Обоснование
Непрослеживаемые требования невозможно надёжно проверить перед выпуском или оценить влияние их изменения.

## Критерии приёмки
- Каждое требование содержит проверяемые критерии приёмки
- Изменение принятого требования фиксируется версией с оценкой влияния
