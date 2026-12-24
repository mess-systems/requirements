---
id: T-SEC-018
title: Мониторинг и защита среды исполнения (runtime) от аномальной активности
type: SEC
scope: sec
capability: ids
status: draft
version: 1
owner: role-security-engineers
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-RUNTIME-SEC «Безопасность платформ, сетей и среды исполнения»'
- 'NIST CSF 2.0: PR.PS, PR.IR; OWASP SAMM v2.2.0: Environment Management, Operational Management; DevSecOps Assessment Framework: T-PROD-NETWORK, T-PROD-RUN'
tags:
- runtime
- edr
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-018: Мониторинг и защита среды исполнения (runtime) от аномальной активности

## Требование
`req~T-SEC-018~1`

На продуктивных узлах и кластерах должны действовать средства обнаружения аномальных процессов, обращений к чувствительным файлам и подозрительных сетевых вызовов с передачей событий в систему мониторинга ИБ.

Needs: impl, itest
Tags: runtime, edr

## Обоснование
Статический контроль не останавливает атаки нулевого дня и злоупотребления уже запущенными сервисами.

## Критерии приёмки
- Сигналы о подозрительных действиях в контейнерах и на хостах поступают в SIEM
- Протестирован сценарий реакции на запуск неразрешённого процесса
