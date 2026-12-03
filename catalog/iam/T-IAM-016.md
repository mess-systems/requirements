---
id: T-IAM-016
title: Блокировка доступа при увольнении и окончании договора
type: IAM
scope: iam
capability: directory
status: proposed
version: 1
owner: role-security-engineers
level: MUST
applies_to:
- corp
- product
params:
  privileged_revoke_days:
    type: integer
    default: 1
    unit: раб. дн
    description: срок отзыва привилегированных ролей и ключей
  ownership_transfer_days:
    type: integer
    default: 3
    unit: раб. дн
    description: срок передачи владения
source:
- Типовая архитектура iam-access-management, раздел 5.1, пункт 6
- Справочник, раздел 4.3, 10.6
basis:
- nist-800-53r5
- cis-controls-v8-1
checks:
- iam-access-management#M12
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-IAM-016: Блокировка доступа при увольнении и окончании договора

## Требование
`req~T-IAM-016~1`

Система должна блокировать вход и отзывать сессии уходящего работника или подрядчика в момент окончания его отношений с организацией.

Needs: impl, itest
Tags: directory

## Обоснование
Доступ уволенного даёт возможность утечки и вредных действий. Срок отзыва определяется кадровым событием, а не обращением администратора.

## Критерии приёмки
- Вход блокируется, сессии и refresh-токены отзываются в момент окончания
- Привилегированные роли и ключи отзываются не позднее `{privileged_revoke_days}` рабочего дня
- Владение репозиториями, сервисными учётными записями и секретами передаётся не позднее `{ownership_transfer_days}` рабочих дней
- Дата окончания внешней учётной записи совпадает с датой окончания договора

## Параметры

| Параметр | По умолчанию | Смысл |
|---|---|---|
| `privileged_revoke_days` | 1 раб. дн | срок отзыва привилегированных ролей и ключей |
| `ownership_transfer_days` | 3 раб. дн | срок передачи владения |
