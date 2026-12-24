---
id: T-IAM-039
title: Отзыв и замена найденного секрета в заданный срок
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
params:
  revoke_hours:
    type: integer
    default: 24
    unit: ч
    description: срок отзыва и замены найденного секрета
source:
- 'Пилот каталога возможностей: модуль M-SECRETS «Управление секретами»'
- 'DevSecOps Assessment Framework: T-DEV-SM, T-PROD-SM, T-CODE-SECDN'
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-IAM-039: Отзыв и замена найденного секрета в заданный срок

## Требование
`req~T-IAM-039~1`

Секрет, найденный вне хранилища секретов, должен быть отозван и заменён в течение `{revoke_hours}` часов с момента обнаружения.

Needs: impl, itest
Tags: secrets

## Обоснование
Найденный секрет нужно считать раскрытым; удаление из кода без отзыва не закрывает доступ.

## Критерии приёмки
- Для каждого найденного действующего секрета есть запись об отзыве и времени отзыва
- Время от отзыва до обнаружения не больше `{revoke_hours}` часов

## Параметры

| Параметр | По умолчанию | Смысл |
|---|---|---|
| `revoke_hours` | 24 ч | срок отзыва и замены найденного секрета |
