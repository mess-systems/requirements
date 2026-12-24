---
id: T-SEC-017
title: 'Укрепление конфигураций ОС, кластеров и контейнеров по базовым профилям'
type: SEC
scope: sec
capability: ids
status: draft
version: 1
owner: role-platform-engineering
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-RUNTIME-SEC «Безопасность платформ, сетей и среды исполнения»'
- 'NIST CSF 2.0: PR.PS, PR.IR; OWASP SAMM v2.2.0: Environment Management, Operational Management; DevSecOps Assessment Framework: T-PROD-NETWORK, T-PROD-RUN'
basis:
- cis-controls-v8-1
tags:
- hardening
- baseline
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-017: Укрепление конфигураций ОС, кластеров и контейнеров по базовым профилям

## Требование
`req~T-SEC-017~1`

Узлы, оркестраторы и запускаемые контейнеры должны соответствовать утверждённым базовым профилям безопасности (запрет привилегированных контейнеров, запуск не от root, файловая система только для чтения там, где возможно) с автоматической проверкой отклонений.

Needs: impl, itest
Tags: hardening, baseline

## Обоснование
Стандартные настройки ОС и кластеров содержат избыточные возможности, облегчающие атаку.

## Критерии приёмки
- Контейнеры без явного исключения не могут запускаться с правами root или привилегированно
- Отклонения конфигураций регулярно фиксируются и устраняются
