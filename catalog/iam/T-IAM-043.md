---
id: T-IAM-043
title: Централизованная точка принятия решений по доступу (PDP/PEP)
type: IAM
scope: iam
capability: authz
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
- nist-800-207
tags:
- authz
- zero-trust
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-IAM-043: Централизованная точка принятия решений по доступу (PDP/PEP)

## Требование
`req~T-IAM-043~1`

Критичные сервисы и API должны проверять правила авторизации через декларативные политики в централизованном механизме или библиотеке политик, отделяя логику прав от бизнес-кода.

Needs: impl, itest
Tags: authz, zero-trust

## Обоснование
Разрозненные проверки прав в коде каждого сервиса трудно аудировать и легко обойти.

## Критерии приёмки
- Политики доступа версионируются в репозитории и проходят ревью
- Отказы авторизации журналируются с идентификатором субъекта, ресурса и правила
