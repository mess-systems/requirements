---
id: T-ADLC-006
title: 'Ограничение автономности, прав и лимитов действий агентов'
type: ADLC
scope: adlc
capability: delivery
status: draft
version: 1
owner: role-ai-engineering
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-AI-GUARD «Защита ИИ в эксплуатации, guardrails и мониторинг»'
- 'NIST AI RMF 1.0: MANAGE; ISO/IEC 42001:2023: A.9; DevSecOps Assessment Framework: T-MLGUARD-VLN, T-MLGUARD-DEF'
tags:
- agents
- autonomy
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ADLC-006: Ограничение автономности, прав и лимитов действий агентов

## Требование
`req~T-ADLC-006~1`

Автономные агенты должны исполняться с минимальными делегированными правами (OBO/RBAC), лимитами числа шагов, времени и бюджета, а для необратимых или внешне видимых операций требовать явного подтверждения человеком.

Needs: impl, itest
Tags: agents, autonomy

## Обоснование
Ошибка агента с широкими правами может привести к массовому удалению данных или отправке несанкционированных сообщений.

## Критерии приёмки
- Заданы жёсткие лимиты шагов, времени и расхода на один прогон агента
- Опасные действия перехватываются механизмом подтверждения человеком
