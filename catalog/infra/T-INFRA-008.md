---
id: T-INFRA-008
title: Актуальный план непрерывности и аварийного восстановления (DRP)
type: INFRA
scope: infra
capability: compute
status: draft
version: 1
owner: role-continuity-manager
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-CONTINUITY «Непрерывность ИТ-услуг и аварийное восстановление»'
- 'COBIT 7: DSS04; ITIL (Version 5) / ITIL 4: Service continuity management; NIST CSF 2.0: PR.IR, RC.RP'
tags:
- drp
- continuity
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-INFRA-008: Актуальный план непрерывности и аварийного восстановления (DRP)

## Требование
`req~T-INFRA-008~1`

Для критичных услуг должен поддерживаться план аварийного восстановления с критериями активации, ролями кризисной команды, порядком подъёма зависимостей, резервными каналами связи и контактами поставщиков.

Needs: impl, itest
Tags: drp, continuity

## Обоснование
В момент крупной аварии недоступность документации или неясность очередности подъёма затягивает простой.

## Критерии приёмки
- Копия DRP доступна независимо от основной инфраструктуры
- План пересматривается после значимых изменений архитектуры и учений
