---
id: T-NET-002
title: Шифрование и взаимная аутентификация межсервисного трафика
type: NET
scope: net
capability: mesh
status: draft
version: 1
owner: role-platform-engineering
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-RUNTIME-SEC «Безопасность платформ, сетей и среды исполнения»'
- 'NIST CSF 2.0: PR.PS, PR.IR; OWASP SAMM v2.2.0: Environment Management, Operational Management; DevSecOps Assessment Framework: T-PROD-NETWORK, T-PROD-RUN'
basis:
- spiffe-id
- nist-800-207
tags:
- mtls
- service-mesh
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-NET-002: Шифрование и взаимная аутентификация межсервисного трафика

## Требование
`req~T-NET-002~1`

Межсервисное взаимодействие внутри продуктивных платформ должно защищаться взаимной аутентификацией и шифрованием (mTLS) с автоматическим выпуском краткоживущих сертификатов нагрузок.

Needs: impl, itest
Tags: mtls, service-mesh

## Обоснование
Нешифрованный внутренний трафик уязвим к перехвату и подмене внутри кластера.

## Критерии приёмки
- Продуктивные сервисы в сети взаимодействуют по mTLS
- Сертификаты нагрузок автоматически обновляются без простоя
