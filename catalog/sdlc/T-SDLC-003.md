---
id: T-SDLC-003
title: Короткие ветки и разработка от основной ветки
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
- trunk-based
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SDLC-003: Короткие ветки и разработка от основной ветки

## Требование
`req~T-SDLC-003~1`

Команды должны использовать короткоживущие ветки или коммиты небольших законченных порций в основную ветку с применением флагов функций для скрытия незавершённой функциональности.

Needs: impl, itest
Tags: trunk-based

## Обоснование
Долгие ветки скрывают несовместимости и замедляют выпуск обновлений.

## Критерии приёмки
- Рабочие ветки объединяются в основную ветку в течение нескольких дней
- Незавершённые функции изолируются переключателями, не ломая основную ветку
