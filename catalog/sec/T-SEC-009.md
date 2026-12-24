---
id: T-SEC-009
title: Моделирование угроз и требования ИБ на этапе проектирования
type: SEC
scope: sec
capability: scan
status: draft
version: 1
owner: role-appsec
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-APPSEC «Безопасная разработка (AppSec)»'
- 'NIST SSDF 1.1: PO.4, PW.1, PW.2, PW.4, PW.5, PW.6, PW.7, PW.8, PW.9; OWASP SAMM v2.2.0: Threat Assessment, Security Requirements, Secure Architecture, Secure Build, Secure Deployment, Architecture Assessment, Requirements-driven Testing, Security Testing; DevSecOps Assessment Framework: T-DEV-COMP, T-DEV-SRC, T-CODE-SPC, T-CODE-SST, T-CODE-SC, T-PREPROD-DAST, T-PREPROD-PENTEST, T-PREPROD-SECTEST, T-PREPROD-MANSEC, P-REQ-TM, P-REQ-RD, P-REQ-CR, P-REQ-STDR-App, P-REQ-STDR-Infr'
basis:
- nist-800-53r5
tags:
- appsec
- threat-modeling
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-009: Моделирование угроз и требования ИБ на этапе проектирования

## Требование
`req~T-SEC-009~1`

Для новых систем и значимых изменений архитектуры должны формироваться требования ИБ на базе утверждённых стандартов разработки и инфраструктуры, проводиться моделирование угроз и ревью безопасной архитектуры до начала реализации.

Needs: impl, itest
Tags: appsec, threat-modeling

## Обоснование
Архитектурные просчёты невозможно закрыть автоматическими сканерами кода после завершения разработки.

## Критерии приёмки
- Утверждены базовые стандарты ИБ для приложений и инфраструктуры
- Для критичных изменений зафиксированы угрозы, меры защиты и результат архитектурного ревью
