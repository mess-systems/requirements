---
id: T-IAM-036
title: Реестр секретов с владельцем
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
- nist-800-53r5
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-IAM-036: Реестр секретов с владельцем

## Требование
`req~T-IAM-036~1`

Для каждого секрета должна существовать запись в реестре: назначение, система-владелец, ответственный, потребители, срок ротации и способ выдачи.

Needs: impl, itest
Tags: secrets

## Обоснование
Секрет без владельца некому ротировать при утечке или уходе сотрудника, и его нельзя вывести из эксплуатации.

## Критерии приёмки
- У каждого секрета в хранилище есть запись в реестре с заполненным владельцем
- Запись обновляется при смене владельца и при отзыве секрета
