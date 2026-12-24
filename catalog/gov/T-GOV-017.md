---
id: T-GOV-017
title: Распределение ролей и ответственности в ИБ и DevSecOps
type: GOV
scope: gov
capability: policy
status: draft
version: 1
owner: role-ciso
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-SEC-GOV «Управление ИБ, политики, роли и риски ИБ»'
- 'COBIT 7: APO13; ITIL (Version 5) / ITIL 4: Information security management; NIST CSF 2.0: GV.OC, GV.RM, GV.RR, GV.PO, GV.OV, ID.RA, ID.IM'
tags:
- roles
- security-champions
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-GOV-017: Распределение ролей и ответственности в ИБ и DevSecOps

## Требование
`req~T-GOV-017~1`

Роли, полномочия и зоны ответственности между ИБ, разработкой, платформенной командой и Security Champions должны быть закреплены документально и поддерживаться при изменении оргструктуры.

Needs: impl, itest
Tags: roles, security-champions

## Обоснование
Неразграниченная ответственность приводит к тому, что критичные проверки и исправления остаются без исполнителя.

## Критерии приёмки
- Утверждена матрица ответственности по ключевым процессам ИБ и AppSec
- Для продуктовых команд определена роль контактного лица по безопасности (Security Champion)
