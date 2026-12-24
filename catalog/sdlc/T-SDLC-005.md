---
id: T-SDLC-005
title: Воспроизводимый конвейер непрерывной интеграции
type: SDLC
scope: sdlc
capability: ci
status: draft
version: 1
owner: role-platform-engineering
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-CICD «CI/CD и автоматизация поставки»'
- 'ITIL (Version 5) / ITIL 4: Deployment management; DORA: Continuous integration, Test automation, Deployment automation, Continuous delivery'
tags:
- ci
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SDLC-005: Воспроизводимый конвейер непрерывной интеграции

## Требование
`req~T-SDLC-005~1`

Описание конвейера сборки должно храниться в репозитории рядом с кодом, запускаться автоматически на каждый коммит и запрос на слияние и фиксировать версии сборочных инструментов и зависимостей.

Needs: impl, itest
Tags: ci

## Обоснование
Невоспроизводимые ручные сборки приводят к расхождению между локальной машиной и продуктивным артефактом.

## Критерии приёмки
- Сборка запускается в изолированном эфемерном окружении
- Повторный запуск по одному коммиту даёт согласованный результат
