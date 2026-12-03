---
id: T-IAM-017
title: Автоматическая блокировка неиспользуемых учётных записей
type: IAM
scope: iam
capability: directory
status: proposed
version: 1
owner: role-security-engineers
level: SHOULD
applies_to:
- corp
- product
params:
  inactive_days:
    type: integer
    default: 90
    unit: дн
    description: срок без входов до блокировки
source:
- Типовая архитектура iam-access-management, раздел 5.1, пункт 7
- Справочник, разделы 2.5, 4.4
basis:
- cis-controls-v8-1
- nist-800-53r5
checks:
- iam-access-management#M13
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-IAM-017: Автоматическая блокировка неиспользуемых учётных записей

## Требование
`req~T-IAM-017~1`

Система должна автоматически блокировать учётные записи, у которых не было входов в течение заданного срока.

Needs: impl, itest
Tags: directory

## Обоснование
Неиспользуемые учётные записи остаются целями подбора и перехвата без владельца, который заметил бы вход.

## Критерии приёмки
- Ежемесячный отчёт показывает учётные записи без входов дольше `{inactive_days}` дней
- Учётная запись без входов дольше `{inactive_days}` дней блокируется автоматически, данные не удаляются
- Исключения оформляются записью с владельцем и сроком

## Параметры

| Параметр | По умолчанию | Смысл |
|---|---|---|
| `inactive_days` | 90 дн | срок без входов до блокировки |
