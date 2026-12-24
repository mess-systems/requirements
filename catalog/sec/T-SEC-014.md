---
id: T-SEC-014
title: Приоритизация уязвимостей по риску и SLA устранения
type: SEC
scope: sec
capability: vuln
status: draft
version: 1
owner: role-security-engineers
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-VULN-MGT «Управление уязвимостями и дефектами ИБ»'
- 'NIST SSDF 1.1: RV.1, RV.2, RV.3; OWASP SAMM v2.2.0: Defect Management; DevSecOps Assessment Framework: T-PREPROD-VULN, T-PROD-VULN, T-PROD-DAST, T-PROD-PENTEST, P-DEFECT-MNG, P-DEFECT-CNS'
tags:
- sla
- triage
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-014: Приоритизация уязвимостей по риску и SLA устранения

## Требование
`req~T-SEC-014~1`

Каждой подтверждённой уязвимости должны назначаться приоритет с учётом критичности актива, сетевой доступности и признаков эксплуатации, а также целевой срок устранения (SLA) с эскалацией при просрочке.

Needs: impl, itest
Tags: sla, triage

## Обоснование
Устранение только по баллу CVSS тратит усилия на недостижимые компоненты и пропускает реальные угрозы.

## Критерии приёмки
- Утверждена таблица SLA по уровням критичности
- Просроченные критичные дефекты автоматически эскалируются руководству
