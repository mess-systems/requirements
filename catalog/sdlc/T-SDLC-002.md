---
id: T-SDLC-002
title: Обязательное код-ревью перед слиянием в основную ветку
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
- code-review
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SDLC-002: Обязательное код-ревью перед слиянием в основную ветку

## Требование
`req~T-SDLC-002~1`

Каждое изменение, направляемое в основную ветку, должно проходить проверку как минимум одним независимым разработчиком или назначенным владельцем модуля с фиксацией замечаний и одобрения.

Needs: impl, itest
Tags: code-review

## Обоснование
Ревью выявляет логические ошибки, нарушения архитектуры и распространяет знание кода внутри команды.

## Критерии приёмки
- Автор изменения не может самостоятельно одобрить собственное слияние
- Для критичных директорий настроено автоматическое назначение владельцев кода
