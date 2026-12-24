---
id: T-SEC-005
title: Классификация данных по уровню конфиденциальности
type: SEC
scope: sec
capability: scan
status: draft
version: 1
owner: role-security-engineers
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-DATA-SEC «Безопасность данных и криптография»'
- 'NIST CSF 2.0: PR.DS; COBIT 7: DSS05, APO14; ITIL (Version 5) / ITIL 4: Information security management'
basis:
- iso-27001-2022
tags:
- data-security
- classification
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-005: Классификация данных по уровню конфиденциальности

## Требование
`req~T-SEC-005~1`

Хранилища данных, витрины и потоки обмена должны быть классифицированы по утверждённой шкале конфиденциальности с привязкой требований к шифрованию, доступу, журналированию и срокам хранения для каждого уровня.

Needs: impl, itest
Tags: data-security, classification

## Обоснование
Без классификации невозможно отличить публичные сведения от критичных и применить соразмерные меры защиты.

## Критерии приёмки
- Определены уровни классификации и требования защиты для каждого уровня
- Продуктивные базы и бакеты имеют метку классификации в каталоге
