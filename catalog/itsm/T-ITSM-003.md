---
id: T-ITSM-003
title: Чек-лист проектирования услуги перед выводом в эксплуатацию
type: ITSM
scope: itsm
capability: service-desk
status: draft
version: 1
owner: role-service-owner
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-SERVICE-SLA «Каталог услуг, дизайн сервисов и SLA»'
- 'COBIT 7: APO08, APO09; ITIL (Version 5) / ITIL 4: Service level management, Service catalog management, Service design, Relationship management'
tags:
- service-design
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-003: Чек-лист проектирования услуги перед выводом в эксплуатацию

## Требование
`req~T-ITSM-003~1`

Перед запуском новой или существенно изменённой услуги должна выполняться проверка готовности дизайна услуги: архитектура, SLA, мониторинг, безопасность, поддержка, резервирование и стоимость.

Needs: impl, itest
Tags: service-design

## Обоснование
Недопроработанная эксплуатационная часть превращает запуск в серию срочных сбоев.

## Критерии приёмки
- Пакет проектирования услуги согласован владельцем, безопасностью и эксплуатацией до релиза
- Выявленные пробелы оформлены задачами с назначенными сроками
