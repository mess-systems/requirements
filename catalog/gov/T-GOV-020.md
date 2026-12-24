---
id: T-GOV-020
title: Учёт жизненного цикла аппаратных и программных активов
type: GOV
scope: gov
capability: cmdb
status: draft
version: 1
owner: role-asset-manager
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-CMDB-ITAM «Управление активами и конфигурациями (ITAM и CMDB)»'
- 'COBIT 7: BAI09, BAI10; ITIL (Version 5) / ITIL 4: IT asset management, Service configuration management; NIST CSF 2.0: ID.AM'
tags:
- itam
- assets
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-GOV-020: Учёт жизненного цикла аппаратных и программных активов

## Требование
`req~T-GOV-020~1`

Аппаратное обеспечение, конечные устройства и программные лицензии должны учитываться на всех этапах жизненного цикла: заказ, приёмка, назначение владельцу, эксплуатация, продление лицензий и безопасное списание.

Needs: impl, itest
Tags: itam, assets

## Обоснование
Утраченные устройства и неучтённые лицензии создают финансовые и правовые риски.

## Критерии приёмки
- У каждого устройства и корпоративной лицензии есть ответственный и статус
- При списании выполняется отзыв прав и подтверждённая очистка носителей
