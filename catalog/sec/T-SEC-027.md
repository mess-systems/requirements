---
id: T-SEC-027
title: Оценка и реестр рисков информационной безопасности
type: SEC
scope: sec
capability: vuln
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
basis:
- iso-27001-2022
- nist-800-53r5
tags:
- security-risk
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-027: Оценка и реестр рисков информационной безопасности

## Требование
`req~T-SEC-027~1`

Организация должна регулярно выявлять угрозы и оценивать риски ИБ для критичных систем, данных и цепочек поставки, фиксируя оценки, владельцев, меры снижения и остаточный риск в реестре.

Needs: impl, itest
Tags: security-risk

## Обоснование
Неоценённые риски приводят к недозащите критичных активов и избыточным затратам на второстепенные.

## Критерии приёмки
- Методика оценки рисков учитывает вероятность и потенциальный ущерб
- Реестр рисков ИБ пересматривается после значимых изменений и инцидентов
