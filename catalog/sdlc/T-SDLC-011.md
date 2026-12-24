---
id: T-SDLC-011
title: 'Контроль внешних зависимостей, доверенные реестры и проверка Dockerfile'
type: SDLC
scope: sdlc
capability: packages
status: draft
version: 1
owner: role-platform-engineering
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-SUPPLY-CHAIN «Безопасность цепочки поставок, зависимостей и артефактов»'
- 'NIST CSF 2.0: GV.SC; NIST SSDF 1.1: PO.3, PS.2, PS.3; OWASP SAMM v2.2.0: Secure Build'
tags:
- dependencies
- containers
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SDLC-011: Контроль внешних зависимостей, доверенные реестры и проверка Dockerfile

## Требование
`req~T-SDLC-011~1`

Получение внешних пакетов и базовых образов должно выполняться через контролируемые прокси-реестры с фиксацией контрольных сумм (lock-файлы), проверкой лицензий и статической проверкой описаний сборки образов (Dockerfile).

Needs: impl, itest
Tags: dependencies, containers

## Обоснование
Прямое скачивание непроверенных пакетов и запуск образов от root увеличивают риск атаки на цепочку поставки.

## Критерии приёмки
- Сборки используют lock-файлы и одобренные базовые образы
- Проверка образов и Dockerfile выполняется в CI с блокировкой критичных дефектов
