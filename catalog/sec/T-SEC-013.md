---
id: T-SEC-013
title: Непрерывное сканирование уязвимостей и консолидация результатов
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
basis:
- cis-controls-v8-1
tags:
- vulnerability-management
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-013: Непрерывное сканирование уязвимостей и консолидация результатов

## Требование
`req~T-SEC-013~1`

Инфраструктура, контейнеры, предпродуктивные и продуктивные среды должны сканироваться по расписанию и по событиям, а все находки передаваться в единую систему консолидации с автоматической дедупликацией и привязкой к владельцу актива.

Needs: impl, itest
Tags: vulnerability-management

## Обоснование
Разрозненные отчёты сканеров приводят к потере критичных находок и повторной работе команд.

## Критерии приёмки
- Охвачены все критичные активы из CMDB и реестра образов
- Находки автоматически сопоставляются с владельцем сервиса
