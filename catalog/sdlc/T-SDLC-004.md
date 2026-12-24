---
id: T-SDLC-004
title: Контроль сопровождаемости кода и учёт технического долга
type: SDLC
scope: sdlc
capability: git
status: draft
version: 1
owner: role-engineering-lead
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-SW-ENG «Разработка ПО и инженерные практики»'
- 'COBIT 7: BAI03; ITIL (Version 5) / ITIL 4: Software development and management; DORA: Code maintainability, Version control, Trunk-based development'
tags:
- maintainability
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SDLC-004: Контроль сопровождаемости кода и учёт технического долга

## Требование
`req~T-SDLC-004~1`

Для репозиториев должны действовать автоматические проверки стиля, статического анализа и покрытия тестами, а выявленный технический долг фиксироваться задачами с приоритетом.

Needs: impl, itest
Tags: maintainability

## Обоснование
Без регулярной поддержки читаемости и структуры стоимость внесения правок растёт экспоненциально.

## Критерии приёмки
- Автопроверки форматирования и качества запускаются на каждый запрос на слияние
- Значимый техдолг отражается в бэклоге команды и периодически разбирается
