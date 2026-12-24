---
id: T-INFRA-004
title: 'Логическая и сетевая изоляция сред разработки, теста и продуктива'
type: INFRA
scope: infra
capability: storage
status: draft
version: 1
owner: role-platform-engineering
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-PLATFORM «Платформенная инженерия и инфраструктура»'
- 'ITIL (Version 5) / ITIL 4: Infrastructure and platform management; DORA: Flexible infrastructure, Platform engineering'
tags:
- environments
- isolation
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-INFRA-004: Логическая и сетевая изоляция сред разработки, теста и продуктива

## Требование
`req~T-INFRA-004~1`

Среды разработки, тестирования и промышленной эксплуатации должны быть изолированы по учётным записям, хранилищам, секретам и сетевой доступности, исключая несанкционированное влияние тестовых нагрузок на продуктив.

Needs: impl, itest
Tags: environments, isolation

## Обоснование
Общие ресурсы и права между средами приводят к утечкам данных и авариям от тестовых запусков.

## Критерии приёмки
- У каждой среды отдельные пространства имён, хранилища и учётные данные
- Прямой доступ из тестовых сред к продуктивным базам данных заблокирован
