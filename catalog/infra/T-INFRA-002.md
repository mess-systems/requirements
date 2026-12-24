---
id: T-INFRA-002
title: Декларативное описание инфраструктуры как кода
type: INFRA
scope: infra
capability: compute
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
- iac
- platform
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-INFRA-002: Декларативное описание инфраструктуры как кода

## Требование
`req~T-INFRA-002~1`

Вычислительные ресурсы, сети, хранилища и базовые сервисы платформы должны описываться декларативными манифестами в системе контроля версий и применяться через автоматизированный конвейер с проверкой изменений.

Needs: impl, itest
Tags: iac, platform

## Обоснование
Ручные изменения приводят к дрейфу конфигураций и делают невозможным воспроизведение среды при сбое.

## Критерии приёмки
- Изменение параметров инфраструктуры выполняется через pull request и автоматическое применение
- Дрейф между кодом и фактическим состоянием обнаруживается автоматически
