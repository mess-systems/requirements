---
id: T-SEC-024
title: Ролевое обучение безопасной разработке для инженеров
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
- secure-coding
- training
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-024: Ролевое обучение безопасной разработке для инженеров

## Требование
`req~T-SEC-024~1`

Разработчики, тестировщики и платформенные инженеры должны проходить регулярное практическое обучение по актуальным уязвимостям своего стека, работе с секретами, защите API и разбору находок сканеров.

Needs: impl, itest
Tags: secure-coding, training

## Обоснование
Обученные команды предотвращают уязвимости на этапе написания кода, а не исправляют их после сканирования.

## Критерии приёмки
- Программа обучения разделена по ролям (разработка, инфраструктура, анализ)
- Обновление тем учитывает частые дефекты из собственного трекера ИБ
