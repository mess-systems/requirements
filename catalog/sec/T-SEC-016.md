---
id: T-SEC-016
title: Анализ причин повторяющихся уязвимостей и информирование
type: SEC
scope: sec
capability: vuln
status: draft
version: 1
owner: role-security-engineers
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-VULN-MGT «Управление уязвимостями и дефектами ИБ»'
- 'NIST SSDF 1.1: RV.1, RV.2, RV.3; OWASP SAMM v2.2.0: Defect Management; DevSecOps Assessment Framework: T-PREPROD-VULN, T-PROD-VULN, T-PROD-DAST, T-PROD-PENTEST, P-DEFECT-MNG, P-DEFECT-CNS'
tags:
- rca
- advisory
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-016: Анализ причин повторяющихся уязвимостей и информирование

## Требование
`req~T-SEC-016~1`

Команда безопасности должна регулярно анализировать классы повторяющихся уязвимостей для обновления шаблонов и правил CI, а при подтверждённой уязвимости в поставляемых продуктах — уведомлять затронутых потребителей.

Needs: impl, itest
Tags: rca, advisory

## Обоснование
Устранение только отдельных экземпляров без системных мер порождает бесконечный поток одинаковых дефектов.

## Критерии приёмки
- Ежеквартально разбираются топ-категории дефектов и обновляются базовые правила
- Утверждён порядок публикации рекомендаций по устранению для пользователей
