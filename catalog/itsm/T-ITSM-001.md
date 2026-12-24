---
id: T-ITSM-001
title: Единый каталог услуг с владельцами и условиями предоставления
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
- catalog
- itil
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-001: Единый каталог услуг с владельцами и условиями предоставления

## Требование
`req~T-ITSM-001~1`

Организация должна вести единый каталог предоставляемых ИТ-услуг с описанием, владельцем, целевой аудиторией, окном обслуживания, порядком заказа и каналом поддержки для каждой услуги.

Needs: impl, itest
Tags: catalog, itil

## Обоснование
Без каталога потребители не знают доступных возможностей, а служба поддержки тратит время на ручную маршрутизацию.

## Критерии приёмки
- Каждая услуга в промышленной эксплуатации имеет карточку в каталоге
- Карточки услуг пересматриваются при существенных изменениях и не реже раза в год
