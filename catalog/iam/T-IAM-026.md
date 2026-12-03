---
id: T-IAM-026
title: Ротация секретов при уходе владельца и по расписанию
type: IAM
scope: iam
capability: secrets
status: proposed
version: 1
owner: role-security-engineers
level: MUST
applies_to:
- corp
- product
params:
  rotate_after_leave_days:
    type: integer
    default: 3
    unit: раб. дн
    description: срок ротации после ухода владельца
  rotation_days:
    type: integer
    default: 365
    unit: дн
    description: интервал плановой ротации
  leak_rotation_hours:
    type: integer
    default: 1
    unit: ч
    description: срок ротации утёкшего секрета
source:
- Типовая архитектура iam-access-management, раздел 5.1, пункт 9
- Справочник, раздел 6.3
basis:
- nist-800-53r5
checks:
- iam-access-management#M21
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-IAM-026: Ротация секретов при уходе владельца и по расписанию

## Требование
`req~T-IAM-026~1`

Система должна ротировать секреты, известные уходящему сотруднику, и все долгоживущие секреты по расписанию.

Needs: impl, itest
Tags: secrets

## Обоснование
Секрет, который знал ушедший человек, остаётся рабочим. Ротация закрывает этот путь, а плановая смена ограничивает срок утечки.

## Критерии приёмки
- Секреты, известные сотруднику, меняются не позднее `{rotate_after_leave_days}` рабочих дней после ухода
- Долгоживущие секреты меняются по расписанию не реже чем раз в `{rotation_days}` дней
- Утёкший секрет меняется не позднее `{leak_rotation_hours}` часов с момента обнаружения

## Параметры

| Параметр | По умолчанию | Смысл |
|---|---|---|
| `rotate_after_leave_days` | 3 раб. дн | срок ротации после ухода владельца |
| `rotation_days` | 365 дн | интервал плановой ротации |
| `leak_rotation_hours` | 1 ч | срок ротации утёкшего секрета |
