---
id: T-GOV-009
title: Регламент технологических экспериментов и вывода в стандарт
type: GOV
scope: gov
capability: catalog
status: draft
version: 1
owner: role-enterprise-architect
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-EA-INNOV «Корпоративная архитектура и инновации»'
- 'COBIT 7: APO03, APO04; ITIL (Version 5) / ITIL 4: Architecture management; DORA: Loosely coupled teams'
tags:
- innovation
- tech-radar
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-GOV-009: Регламент технологических экспериментов и вывода в стандарт

## Требование
`req~T-GOV-009~1`

Для новых технологий и архитектурных подходов должен действовать процесс оценки через ограниченный по времени пилот с гипотезой, критериями успеха, ограничениями безопасности и итоговым статусом на радаре технологий.

Needs: impl, itest
Tags: innovation, tech-radar

## Обоснование
Неконтролируемые эксперименты попадают в продуктив без оценки сопровождения и безопасности.

## Критерии приёмки
- У каждого пилота заданы срок, владелец и критерии завершения
- По итогам пилота фиксируется решение: принять, изучать дальше или вывести
