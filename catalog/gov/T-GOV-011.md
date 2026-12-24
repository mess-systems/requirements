---
id: T-GOV-011
title: Единый реестр рисков ИТ и критерии приемлемости риска
type: GOV
scope: gov
capability: policy
status: draft
version: 1
owner: role-risk-manager
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-GRC-AUDIT «Качество, риски ИТ, соответствие и аудит»'
- 'COBIT 7: EDM03, APO11, APO12, DSS06, MEA01, MEA02, MEA03, MEA04; ITIL (Version 5) / ITIL 4: Risk management, Measurement and reporting, Continual improvement; NIST CSF 2.0: GV.RM, ID.IM'
basis:
- iso-27001-2022
tags:
- risk
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-GOV-011: Единый реестр рисков ИТ и критерии приемлемости риска

## Требование
`req~T-GOV-011~1`

Организация должна вести единый реестр рисков ИТ с описанием угрозы, вероятности, ущерба, владельца, меры обработки и срока пересмотра, а также утверждённый аппетит к риску.

Needs: impl, itest
Tags: risk

## Обоснование
Фрагментарный учёт рисков приводит к пропуску системных угроз и несогласованному принятию риска.

## Критерии приёмки
- Каждый высокий риск имеет план снижения или документальное принятие уполномоченным лицом
- Реестр рисков пересматривается не реже одного раза в квартал
