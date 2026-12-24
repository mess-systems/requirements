---
id: T-GOV-013
title: План независимых проверок и отслеживание замечаний аудита
type: GOV
scope: gov
capability: audit
status: draft
version: 1
owner: role-internal-audit
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-GRC-AUDIT «Качество, риски ИТ, соответствие и аудит»'
- 'COBIT 7: EDM03, APO11, APO12, DSS06, MEA01, MEA02, MEA03, MEA04; ITIL (Version 5) / ITIL 4: Risk management, Measurement and reporting, Continual improvement; NIST CSF 2.0: GV.RM, ID.IM'
tags:
- audit
- assurance
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-GOV-013: План независимых проверок и отслеживание замечаний аудита

## Требование
`req~T-GOV-013~1`

Независимые проверки и внутренние аудиты должны выполняться по утверждённому графику с регистрацией замечаний, оценкой критичности, планом устранения и повторной проверкой закрытия.

Needs: impl, itest
Tags: audit, assurance

## Обоснование
Без независимой проверки контроли формализуются и перестают отражать реальную практику.

## Критерии приёмки
- Замечания аудита регистрируются в едином трекере с владельцем и сроком
- Закрытие замечания подтверждается независимой проверкой свидетельств
