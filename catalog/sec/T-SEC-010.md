---
id: T-SEC-010
title: 'Автоматический анализ кода, зависимостей и IaC в CI'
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
tags:
- sast
- sca
- iac
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-010: Автоматический анализ кода, зависимостей и IaC в CI

## Требование
`req~T-SEC-010~1`

В конвейерах сборки должны автоматически выполняться статический анализ кода (SAST), композиционный анализ зависимостей (SCA) и проверка конфигураций инфраструктуры как кода с настроенными правилами блокировки критичных находок.

Needs: impl, itest
Tags: sast, sca, iac

## Обоснование
Регулярное автоматическое сканирование предотвращает попадание известных классов уязвимостей в основную ветку.

## Критерии приёмки
- Проверки SAST, SCA и IaC запускаются при каждом запросе на слияние
- Установлены пороги срабатывания, блокирующие новые критичные дефекты
