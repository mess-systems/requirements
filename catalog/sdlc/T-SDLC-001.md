---
id: T-SDLC-001
title: Хранение кода и конфигураций в системе контроля версий с защитой веток
type: SDLC
scope: sdlc
capability: git
status: draft
version: 1
owner: role-engineering-lead
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-SW-ENG «Разработка ПО и инженерные практики»'
- 'COBIT 7: BAI03; ITIL (Version 5) / ITIL 4: Software development and management; DORA: Code maintainability, Version control, Trunk-based development'
tags:
- git
- version-control
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SDLC-001: Хранение кода и конфигураций в системе контроля версий с защитой веток

## Требование
`req~T-SDLC-001~1`

Весь исходный код, тесты, описания инфраструктуры, миграции и документация сервисов должны храниться в системе контроля версий с запретом прямой записи и принудительной перезаписи истории в основной ветке.

Needs: impl, itest
Tags: git, version-control

## Обоснование
Отсутствие контроля версий и защиты веток ведёт к потере изменений и обходу проверок качества.

## Критерии приёмки
- Основная ветка защищена от прямых push и удаления истории
- Слияние разрешено только после прохождения обязательных проверок
