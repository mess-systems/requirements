---
id: T-SEC-011
title: Динамическое тестирование (DAST) и проверки требований ИБ в preprod
type: SEC
scope: sec
capability: scan
status: draft
version: 1
owner: role-appsec
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-APPSEC «Безопасная разработка (AppSec)»'
- 'NIST SSDF 1.1: PO.4, PW.1, PW.2, PW.4, PW.5, PW.6, PW.7, PW.8, PW.9; OWASP SAMM v2.2.0: Threat Assessment, Security Requirements, Secure Architecture, Secure Build, Secure Deployment, Architecture Assessment, Requirements-driven Testing, Security Testing; DevSecOps Assessment Framework: T-DEV-COMP, T-DEV-SRC, T-CODE-SPC, T-CODE-SST, T-CODE-SC, T-PREPROD-DAST, T-PREPROD-PENTEST, T-PREPROD-SECTEST, T-PREPROD-MANSEC, P-REQ-TM, P-REQ-RD, P-REQ-CR, P-REQ-STDR-App, P-REQ-STDR-Infr'
tags:
- dast
- security-testing
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-011: Динамическое тестирование (DAST) и проверки требований ИБ в preprod

## Требование
`req~T-SEC-011~1`

На предпродуктивной среде должны регулярно запускаться динамический анализ (DAST) и автоматизированные функциональные тесты безопасности, проверяющие авторизацию, валидацию ввода и обработку ошибок.

Needs: impl, itest
Tags: dast, security-testing

## Обоснование
Ряд дефектов (ошибки конфигурации, маршрутизации и логики доступа) проявляется только в работающем приложении.

## Критерии приёмки
- DAST настроен для основных веб-интерфейсов и API в предпродуктивной среде
- Критичные требования безопасности покрыты проверяемыми автотестами
