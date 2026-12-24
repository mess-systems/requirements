---
id: T-GOV-012
title: Матрица внутренних контролей и применимых внешних требований
type: GOV
scope: gov
capability: audit
status: draft
version: 1
owner: role-compliance
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-GRC-AUDIT «Качество, риски ИТ, соответствие и аудит»'
- 'COBIT 7: EDM03, APO11, APO12, DSS06, MEA01, MEA02, MEA03, MEA04; ITIL (Version 5) / ITIL 4: Risk management, Measurement and reporting, Continual improvement; NIST CSF 2.0: GV.RM, ID.IM'
tags:
- compliance
- controls
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-GOV-012: Матрица внутренних контролей и применимых внешних требований

## Требование
`req~T-GOV-012~1`

Применимые законодательные, отраслевые и договорные требования должны сопоставляться с внутренними контролями бизнес-процессов с указанием способа проверки, периодичности и места хранения свидетельств.

Needs: impl, itest
Tags: compliance, controls

## Обоснование
Отсутствие матрицы соответствия приводит к штрафам, нарушениям договоров и повторным проверкам.

## Критерии приёмки
- Для каждого применимого внешнего требования указан владелец и связанный контроль
- Свидетельства выполнения контролей хранятся с защитой от несанкционированного изменения
