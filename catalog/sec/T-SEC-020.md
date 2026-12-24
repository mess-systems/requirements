---
id: T-SEC-020
title: Непрерывный сбор и корреляция событий безопасности (SIEM)
type: SEC
scope: sec
capability: siem
status: draft
version: 1
owner: role-secops
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-SECOPS-IR «Мониторинг ИБ, реагирование и восстановление»'
- 'NIST CSF 2.0: DE.CM, DE.AE, RS.MA, RS.AN, RS.CO, RS.MI, RC.RP, RC.CO; OWASP SAMM v2.2.0: Incident Management; COBIT 7: DSS05'
basis:
- nist-800-92
tags:
- siem
- monitoring
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-020: Непрерывный сбор и корреляция событий безопасности (SIEM)

## Требование
`req~T-SEC-020~1`

События аутентификации, привилегированных операций, сетей, хранилищ секретов и критичных приложений должны поступать в SIEM с синхронизированным временем, защитой от удаления и правилами корреляции атак.

Needs: impl, itest
Tags: siem, monitoring

## Обоснование
Без централизованной корреляции невозможно связать разрозненные признаки атаки в единую картину.

## Критерии приёмки
- Критичные источники из CMDB подключены к SIEM с контролем потери логов
- Правила корреляции версионируются и периодически проверяются тестовыми событиями
