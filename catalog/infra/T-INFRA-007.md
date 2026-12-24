---
id: T-INFRA-007
title: Регулярные учения по восстановлению с замером фактических RTO/RPO
type: INFRA
scope: infra
capability: backup
status: draft
version: 1
owner: role-continuity-manager
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-CONTINUITY «Непрерывность ИТ-услуг и аварийное восстановление»'
- 'COBIT 7: DSS04; ITIL (Version 5) / ITIL 4: Service continuity management; NIST CSF 2.0: PR.IR, RC.RP'
tags:
- dr-drill
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-INFRA-007: Регулярные учения по восстановлению с замером фактических RTO/RPO

## Требование
`req~T-INFRA-007~1`

Не реже установленной периодичности должны проводиться практические проверки восстановления критичных систем из резервных копий и переключения на резервную конфигурацию с протоколированием фактических RTO/RPO.

Needs: impl, itest
Tags: dr-drill

## Обоснование
Учения вскрывают скрытые зависимости, устаревшие инструкции и повреждённые архивы до реального кризиса.

## Критерии приёмки
- Оформлен протокол учений с замером времени и перечнем дефектов
- Найденные пробелы в инструкциях устраняются с назначенным сроком
