---
id: T-IAM-040
title: Журнал аудита доступа к секретам
type: IAM
scope: iam
capability: secrets
status: draft
version: 1
owner: role-security-engineers
level: MUST
applies_to:
- corp
- product
source:
- 'Пилот каталога возможностей: модуль M-SECRETS «Управление секретами»'
- 'DevSecOps Assessment Framework: T-DEV-SM, T-PROD-SM, T-CODE-SECDN'
basis:
- nist-800-92
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-IAM-040: Журнал аудита доступа к секретам

## Требование
`req~T-IAM-040~1`

Хранилище секретов должно записывать каждое чтение, создание, изменение и отзыв секрета с указанием субъекта, времени и результата.

Needs: impl, itest
Tags: secrets

## Обоснование
Без журнала нельзя понять, какие секреты были прочитаны при компрометации, и какие нужно заменить.

## Критерии приёмки
- Запись журнала содержит субъект, время, операцию и результат
- Значения секретов в журнале не записываются в открытом виде
