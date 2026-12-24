---
id: T-INFRA-003
title: Платформенные шаблоны самообслуживания с базовыми политиками
type: INFRA
scope: infra
capability: k8s
status: draft
version: 1
owner: role-platform-engineering
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-PLATFORM «Платформенная инженерия и инфраструктура»'
- 'ITIL (Version 5) / ITIL 4: Infrastructure and platform management; DORA: Flexible infrastructure, Platform engineering'
tags:
- idp
- golden-path
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-INFRA-003: Платформенные шаблоны самообслуживания с базовыми политиками

## Требование
`req~T-INFRA-003~1`

Платформа должна предоставлять версионируемые шаблоны типовых сред и сервисов, включающие настройки ресурсов, журналирование, метрики и базовые политики безопасности по умолчанию.

Needs: impl, itest
Tags: idp, golden-path

## Обоснование
Индивидуальная сборка каждой среды замедляет команды и умножает число конфигурационных ошибок.

## Критерии приёмки
- Команда создаёт стандартный сервис из шаблона без ручных действий администраторов
- Обновление шаблона централизованно доводится до подключённых сервисов
