---
id: T-ITSM-010
title: Анализ первопричин и база известных ошибок
type: ITSM
scope: itsm
capability: service-desk
status: draft
version: 1
owner: role-problem-manager
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-ITSM-IRP «Инциденты, запросы и управление проблемами»'
- 'COBIT 7: DSS02, DSS03; ITIL (Version 5) / ITIL 4: Incident management, Service request management, Service desk, Problem management'
tags:
- problem
- rca
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-010: Анализ первопричин и база известных ошибок

## Требование
`req~T-ITSM-010~1`

По каждому критичному или повторяющемуся инциденту должен проводиться разбор первопричин с записью временного обхода в базу известных ошибок и созданием задач на постоянное устранение.

Needs: impl, itest
Tags: problem, rca

## Обоснование
Без управления проблемами эксплуатация остаётся в режиме постоянного тушения пожаров.

## Критерии приёмки
- Отчёт о разборе первопричины публикуется в заданный срок после закрытия критичного инцидента
- Корректирующие действия имеют владельца, срок и проверку эффективности
