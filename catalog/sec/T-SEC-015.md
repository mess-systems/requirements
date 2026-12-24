---
id: T-SEC-015
title: Подтверждение исправления и временный учёт исключений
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
- remediation
- waiver
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-015: Подтверждение исправления и временный учёт исключений

## Требование
`req~T-SEC-015~1`

Закрытие дефекта ИБ должно подтверждаться повторным сканированием или проверкой; при невозможности исправления в срок оформляется временное принятие риска с компенсирующей мерой, владельцем и датой пересмотра.

Needs: impl, itest
Tags: remediation, waiver

## Обоснование
Формальное закрытие задач без проверки оставляет уязвимости в работающем продуктиве.

## Критерии приёмки
- Статус «исправлено» проверяется автоматическим пересканированием
- Ложные срабатывания и исключения имеют срок действия и историю согласования
