---
id: T-ITSM-007
title: Единая точка приёма и классификации обращений
type: ITSM
scope: itsm
capability: service-desk
status: draft
version: 1
owner: role-service-desk
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-ITSM-IRP «Инциденты, запросы и управление проблемами»'
- 'COBIT 7: DSS02, DSS03; ITIL (Version 5) / ITIL 4: Incident management, Service request management, Service desk, Problem management'
tags:
- service-desk
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-007: Единая точка приёма и классификации обращений

## Требование
`req~T-ITSM-007~1`

Все обращения пользователей и сигналы о сбоях должны регистрироваться через единый Service Desk с обязательной классификацией типа (инцидент или запрос), приоритета, затронутой услуги и ответственной группы.

Needs: impl, itest
Tags: service-desk

## Обоснование
Обращения в личных сообщениях теряются, не учитываются в метриках и нарушают SLA.

## Критерии приёмки
- Определены каналы приёма с автоматическим созданием заявки в системе
- Установлена матрица приоритетов по влиянию и срочности
