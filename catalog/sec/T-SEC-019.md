---
id: T-SEC-019
title: Регулярная проверка защищённости периметра и устойчивости продуктивных сервисов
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
- 'Каталог возможностей: модуль M-RUNTIME-SEC «Безопасность платформ, сетей и среды исполнения»'
- 'NIST CSF 2.0: PR.PS, PR.IR; OWASP SAMM v2.2.0: Environment Management, Operational Management; DevSecOps Assessment Framework: T-PROD-NETWORK, T-PROD-RUN'
tags:
- resilience
- waf
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-019: Регулярная проверка защищённости периметра и устойчивости продуктивных сервисов

## Требование
`req~T-SEC-019~1`

Внешне доступные сервисы должны защищаться фильтрацией трафика и ограничениями частоты запросов, а их устойчивость к сбоям и внешним атакам периодически проверяться.

Needs: impl, itest
Tags: resilience, waf

## Обоснование
Публичные интерфейсы подвергаются автоматизированному сканированию и атакам на отказ в обслуживании постоянно.

## Критерии приёмки
- На точках входа включены лимиты запросов и базовые правила фильтрации
- Периодически проводится аудит открытых портов и внешних точек входа
