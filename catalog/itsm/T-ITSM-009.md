---
id: T-ITSM-009
title: Каталог типовых запросов на обслуживание с моделями исполнения
type: ITSM
scope: itsm
capability: service-desk
status: draft
version: 1
owner: role-service-desk
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-ITSM-IRP «Инциденты, запросы и управление проблемами»'
- 'COBIT 7: DSS02, DSS03; ITIL (Version 5) / ITIL 4: Incident management, Service request management, Service desk, Problem management'
tags:
- request
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-009: Каталог типовых запросов на обслуживание с моделями исполнения

## Требование
`req~T-ITSM-009~1`

Часто повторяющиеся запросы пользователей должны быть оформлены шаблонами с полями, правилами согласования, сроком исполнения и возможностью автоматического выполнения.

Needs: impl, itest
Tags: request

## Обоснование
Стандартизация запросов снижает долю ручных ошибок и высвобождает время специалистов.

## Критерии приёмки
- Топ-10 типов запросов имеют формализованный маршрут согласования и исполнения
- Выполнение стандартного запроса отслеживается по целевому времени
