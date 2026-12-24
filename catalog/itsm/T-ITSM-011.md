---
id: T-ITSM-011
title: Классификация изменений по риску и облегчённое согласование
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
- change
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-011: Классификация изменений по риску и облегчённое согласование

## Требование
`req~T-ITSM-011~1`

Изменения должны классифицироваться на стандартные, обычные и экстренные с соответствующим маршрутом одобрения: для стандартных изменений с пройденными автопроверками и ревью дополнительный ручной комитет не требуется.

Needs: impl, itest
Tags: change

## Обоснование
Единый тяжёлый процесс для всех правок побуждает обходить контроль и снижает скорость поставки.

## Критерии приёмки
- Описаны критерии отнесения изменения к стандартному, обычному или экстренному
- Экстренные изменения проходят обязательный ретроспективный разбор
