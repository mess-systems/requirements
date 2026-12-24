---
id: T-SEC-025
title: Актуальная база знаний и практических руководств по ИБ
type: SEC
scope: sec
capability: scan
status: draft
version: 1
owner: role-appsec
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-SEC-EDU «Обучение, осведомлённость и культура ИБ»'
- 'NIST CSF 2.0: PR.AT; OWASP SAMM v2.2.0: Education & Guidance; DevSecOps Assessment Framework: P-EDU-AWR, P-EDU-KB'
tags:
- knowledge-base
- guidance
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-025: Актуальная база знаний и практических руководств по ИБ

## Требование
`req~T-SEC-025~1`

Внутренняя база знаний должна содержать краткие практические памятки, безопасные шаблоны кода и конфигурации, инструкции по устранению типовых находок и порядок взаимодействия с командой ИБ.

Needs: impl, itest
Tags: knowledge-base, guidance

## Обоснование
Доступные эталоны сокращают число ошибок и разгружают команду безопасности от однотипных вопросов.

## Критерии приёмки
- Статьи имеют владельца, примеры кода и дату последней ревизии
- Типовые уведомления сканеров ссылаются на конкретные статьи базы знаний
