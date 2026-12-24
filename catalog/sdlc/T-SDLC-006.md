---
id: T-SDLC-006
title: Автоматизированное тестирование как обязательный этап конвейера
type: SDLC
scope: sdlc
capability: ci
status: draft
version: 1
owner: role-qa-engineering
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-CICD «CI/CD и автоматизация поставки»'
- 'ITIL (Version 5) / ITIL 4: Deployment management; DORA: Continuous integration, Test automation, Deployment automation, Continuous delivery'
tags:
- testing
- ci
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SDLC-006: Автоматизированное тестирование как обязательный этап конвейера

## Требование
`req~T-SDLC-006~1`

Конвейер должен автоматически выполнять модульные и интеграционные тесты и блокировать публикацию артефакта или слияние при падении обязательных проверок.

Needs: impl, itest
Tags: testing, ci

## Обоснование
Ручное тестирование не успевает за частыми изменениями и пропускает регрессии.

## Критерии приёмки
- Отчёт о результатах тестов сохраняется в запуске конвейера
- Сбой обязательного теста автоматически останавливает продвижение релиза
