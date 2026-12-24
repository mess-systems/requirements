---
id: T-SDLC-008
title: Поддержка постепенного выката и управляемого отката
type: SDLC
scope: sdlc
capability: gitops
status: draft
version: 1
owner: role-platform-engineering
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-CICD «CI/CD и автоматизация поставки»'
- 'ITIL (Version 5) / ITIL 4: Deployment management; DORA: Continuous integration, Test automation, Deployment automation, Continuous delivery'
tags:
- gitops
- rollback
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SDLC-008: Поддержка постепенного выката и управляемого отката

## Требование
`req~T-SDLC-008~1`

Механизм доставки должен поддерживать декларативное описание целевого состояния в git (GitOps), стратегии безопасного выката (blue-green или canary) и возврат к предыдущей рабочей версии одной операцией.

Needs: impl, itest
Tags: gitops, rollback

## Обоснование
Возможность безопасного отката резко снижает масштаб влияния неудачного релиза.

## Критерии приёмки
- Для критичных сервисов проверена процедура возврата на прошлую версию
- Состояние среды сверяется с декларативным репозиторием конфигурации
