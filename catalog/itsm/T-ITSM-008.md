---
id: T-ITSM-008
title: Процесс реагирования и коммуникации при инцидентах
type: ITSM
scope: itsm
capability: service-desk
status: draft
version: 1
owner: role-incident-manager
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-ITSM-IRP «Инциденты, запросы и управление проблемами»'
- 'COBIT 7: DSS02, DSS03; ITIL (Version 5) / ITIL 4: Incident management, Service request management, Service desk, Problem management'
tags:
- incident
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-008: Процесс реагирования и коммуникации при инцидентах

## Требование
`req~T-ITSM-008~1`

Для инцидентов высокого приоритета должны быть определены роль координатора, порядок эскалации, периодичность статусных сообщений пользователям и целевые сроки восстановления.

Needs: impl, itest
Tags: incident

## Обоснование
Хаотичное реагирование увеличивает простой и перегружает поддержку повторными вопросами.

## Критерии приёмки
- Задан регламент назначения дежурного и координатора критичного инцидента
- Хронология действий и коммуникаций сохраняется в карточке инцидента
