---
id: T-SDLC-007
title: Автоматизированное развёртывание одного и того же артефакта по средам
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
- cd
- deployment
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SDLC-007: Автоматизированное развёртывание одного и того же артефакта по средам

## Требование
`req~T-SDLC-007~1`

Продвижение приложения из тестовой среды в продуктивную должно выполняться автоматически с использованием неизменяемого артефакта по его дайджесту, без повторной пересборки.

Needs: impl, itest
Tags: cd, deployment

## Обоснование
Пересборка для продуктива лишает смысла проверки, пройденные на тестовом стенде.

## Критерии приёмки
- Версия в продуктиве идентифицируется неизменяемым хешем артефакта
- История развёртываний и инициатор фиксируются в журнале
