---
id: T-SEC-012
title: Ручное ревью безопасности и пентест критичных релизов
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
- pentest
- manual-review
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-012: Ручное ревью безопасности и пентест критичных релизов

## Требование
`req~T-SEC-012~1`

Для критичных приложений, изменений аутентификации, криптографии и внешних интерфейсов должны выполняться ручное тестирование безопасности или независимое тестирование на проникновение на preprod до промышленного выпуска.

Needs: impl, itest
Tags: pentest, manual-review

## Обоснование
Сложные логические уязвимости и цепочки атак требуют экспертной оценки, недоступной автосканерам.

## Критерии приёмки
- Определены критерии назначения ручного ревью и пентеста перед релизом
- Отчёт с подтверждёнными находками передаётся в процесс управления дефектами
