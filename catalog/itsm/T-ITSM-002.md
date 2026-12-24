---
id: T-ITSM-002
title: Соглашения SLA с измеримыми показателями и регулярной отчётностью
type: ITSM
scope: itsm
capability: service-desk
status: draft
version: 1
owner: role-service-owner
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-SERVICE-SLA «Каталог услуг, дизайн сервисов и SLA»'
- 'COBIT 7: APO08, APO09; ITIL (Version 5) / ITIL 4: Service level management, Service catalog management, Service design, Relationship management'
tags:
- sla
- itil
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-002: Соглашения SLA с измеримыми показателями и регулярной отчётностью

## Требование
`req~T-ITSM-002~1`

Для каждой критичной услуги должно быть согласовано SLA с показателями доступности и времени реакции, источником данных измерений и порядком действий при нарушении обязательств.

Needs: impl, itest
Tags: sla, itil

## Обоснование
Несогласованные ожидания порождают конфликты и не позволяют объективно оценивать качество сервиса.

## Критерии приёмки
- Показатели SLA рассчитываются по телеметрии или данным системы заявок
- Отчёт о выполнении SLA регулярно обсуждается с представителями потребителей
