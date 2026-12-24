---
id: T-ITSM-012
title: Обязательный план отката и оценки влияния до выката
type: ITSM
scope: itsm
capability: change
status: draft
version: 1
owner: role-change-manager
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-CHG-REL «Управление изменениями и релизами»'
- 'COBIT 7: BAI06, BAI07; ITIL (Version 5) / ITIL 4: Change enablement, Release management, Service validation and testing; DORA: Streamlining change approval'
tags:
- rollback
- change
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-012: Обязательный план отката и оценки влияния до выката

## Требование
`req~T-ITSM-012~1`

Каждое изменение в продуктивной среде должно содержать описание ожидаемого эффекта, перечень затронутых систем, критерий успеха, шаги отката и окно проведения.

Needs: impl, itest
Tags: rollback, change

## Обоснование
Отсутствие явного плана отката увеличивает длительность простоя при неудачном выкате.

## Критерии приёмки
- Карточка или PR изменения содержит проверенный план возврата в исходное состояние
- Затронутые команды уведомляются до начала высокорискового изменения
