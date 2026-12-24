---
id: T-ITSM-014
title: Предварительная валидация и приёмка изменений перед продуктивом
type: ITSM
scope: itsm
capability: change
status: draft
version: 1
owner: role-qa-engineering
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-CHG-REL «Управление изменениями и релизами»'
- 'COBIT 7: BAI06, BAI07; ITIL (Version 5) / ITIL 4: Change enablement, Release management, Service validation and testing; DORA: Streamlining change approval'
tags:
- validation
- acceptance
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-014: Предварительная валидация и приёмка изменений перед продуктивом

## Требование
`req~T-ITSM-014~1`

Значимые изменения должны проходить проверку в предпродуктивной среде на соответствие функциональным требованиям, производительности и безопасности с фиксацией результата приёмки до выката в продуктив.

Needs: impl, itest
Tags: validation, acceptance

## Обоснование
Непроверенные изменения переносят стоимость ошибки на пользователей продуктивной системы.

## Критерии приёмки
- Выполнены приёмочные и дымовые проверки на предпродуктивной среде
- После выката подтверждена работоспособность ключевых сценариев
