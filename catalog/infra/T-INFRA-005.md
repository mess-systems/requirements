---
id: T-INFRA-005
title: Определение RTO и RPO по критичности бизнес-услуг
type: INFRA
scope: infra
capability: backup
status: draft
version: 1
owner: role-continuity-manager
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-CONTINUITY «Непрерывность ИТ-услуг и аварийное восстановление»'
- 'COBIT 7: DSS04; ITIL (Version 5) / ITIL 4: Service continuity management; NIST CSF 2.0: PR.IR, RC.RP'
tags:
- bcp
- dr
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-INFRA-005: Определение RTO и RPO по критичности бизнес-услуг

## Требование
`req~T-INFRA-005~1`

Для каждой критичной системы должны быть утверждены целевое время восстановления (RTO) и допустимая потеря данных (RPO), согласованные с владельцем бизнес-услуги и отражающие анализ влияния сбоя.

Needs: impl, itest
Tags: bcp, dr

## Обоснование
Без согласованных RTO/RPO невозможно выбрать корректную архитектуру резервирования и частоту копирования.

## Критерии приёмки
- RTO и RPO зафиксированы в карточке системы в каталоге
- Техническая схема резервирования соответствует утверждённым показателям
