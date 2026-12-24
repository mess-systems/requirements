---
id: T-IAM-042
title: Федеративный выход из сессий (single logout) при отзыве доступа
type: IAM
scope: iam
capability: sso
status: draft
version: 1
owner: role-iam-engineers
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-IAM «Управление идентичностями и доступом (IAM)»'
- 'NIST CSF 2.0: PR.AA; COBIT 7: DSS05; ITIL (Version 5) / ITIL 4: Information security management'
basis:
- oidc-backchannel-logout
tags:
- sso
- logout
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-IAM-042: Федеративный выход из сессий (single logout) при отзыве доступа

## Требование
`req~T-IAM-042~1`

При блокировке учётной записи или принудительном завершении сеанса в поставщике идентичностей подключённые приложения должны завершать активные пользовательские сессии в установленный короткий срок.

Needs: impl, itest
Tags: sso, logout

## Обоснование
Без централизованного отзыва сессий заблокированный пользователь сохраняет доступ до истечения локальных токенов.

## Критерии приёмки
- Критичные приложения поддерживают back-channel logout или короткий TTL токенов доступа
- Тест блокировки подтверждает прекращение доступа в целевой срок
