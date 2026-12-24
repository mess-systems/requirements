---
id: T-BIZ-003
title: 'Реестр поставщиков с оценкой критичности, SLA и плана выхода'
type: BIZ
scope: biz
capability: crm
status: draft
version: 1
owner: role-procurement
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-FIN-VENDOR «Бюджет, затраты и поставщики»'
- 'COBIT 7: APO06, APO10; ITIL (Version 5) / ITIL 4: Service financial management, Supplier management'
tags:
- vendors
- supply-chain
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-BIZ-003: Реестр поставщиков с оценкой критичности, SLA и плана выхода

## Требование
`req~T-BIZ-003~1`

Все поставщики ИТ-услуг, программного обеспечения и аутсорсинга должны учитываться в реестре с указанием владельца договора, уровня критичности, SLA, сроков продления и плана выхода для критичных поставщиков.

Needs: impl, itest
Tags: vendors, supply-chain

## Обоснование
Неучтённые договоры приводят к автоматическим продлениям, просрочкам и неуправляемым рискам поставщиков.

## Критерии приёмки
- Каждый действующий договор внесён в реестр с датой окончания и ответственным
- Для критичных поставщиков проводится оценка выполнения SLA не реже раза в полугодие
