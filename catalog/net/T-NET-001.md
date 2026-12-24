---
id: T-NET-001
title: Сетевая сегментация и политика запрета по умолчанию
type: NET
scope: net
capability: firewall
status: draft
version: 1
owner: role-platform-engineering
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-RUNTIME-SEC «Безопасность платформ, сетей и среды исполнения»'
- 'NIST CSF 2.0: PR.PS, PR.IR; OWASP SAMM v2.2.0: Environment Management, Operational Management; DevSecOps Assessment Framework: T-PROD-NETWORK, T-PROD-RUN'
basis:
- nist-800-207
tags:
- network
- segmentation
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-NET-001: Сетевая сегментация и политика запрета по умолчанию

## Требование
`req~T-NET-001~1`

Сетевой трафик между средами, сегментами и сервисами должен контролироваться политиками с запретом по умолчанию и явным разрешением только документированных потоков, включая исходящий доступ (egress).

Needs: impl, itest
Tags: network, segmentation

## Обоснование
Отсутствие сегментации превращает компрометацию одного вспомогательного сервиса в захват всей инфраструктуры.

## Критерии приёмки
- Межсредовые соединения заблокированы политиками на уровне сети
- Исходящий доступ из продуктивных нагрузок во внешнюю сеть ограничен разрешённым списком
