---
id: T-BIZ-002
title: Разнесение стоимости ИТ-ресурсов по услугам и продуктам
type: BIZ
scope: biz
capability: billing
status: draft
version: 1
owner: role-it-finance
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-FIN-VENDOR «Бюджет, затраты и поставщики»'
- 'COBIT 7: APO06, APO10; ITIL (Version 5) / ITIL 4: Service financial management, Supplier management'
tags:
- finops
- showback
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-BIZ-002: Разнесение стоимости ИТ-ресурсов по услугам и продуктам

## Требование
`req~T-BIZ-002~1`

Затраты на облачные ресурсы, вычислительные мощности и подписки должны размечаться идентификаторами услуги или продукта для расчёта совокупной стоимости владения.

Needs: impl, itest
Tags: finops, showback

## Обоснование
Без привязки к услугам владельцы продуктов не видят реальной цены своих архитектурных решений.

## Критерии приёмки
- Не менее 90 % регулярных инфраструктурных расходов имеют метку владельца или услуги
- Неиспользуемые ресурсы выявляются и выводятся по результатам регулярного обзора
