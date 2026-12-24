---
id: T-SEC-006
title: Шифрование данных при передаче и хранении
type: SEC
scope: sec
capability: scan
status: draft
version: 1
owner: role-security-engineers
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-DATA-SEC «Безопасность данных и криптография»'
- 'NIST CSF 2.0: PR.DS; COBIT 7: DSS05, APO14; ITIL (Version 5) / ITIL 4: Information security management'
basis:
- nist-800-53r5
tags:
- encryption
- tls
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-006: Шифрование данных при передаче и хранении

## Требование
`req~T-SEC-006~1`

Все сетевые соединения с чувствительными данными должны использовать актуальные версии TLS, а базы данных, объектные хранилища, диски и резервные копии — стойкое шифрование при хранении.

Needs: impl, itest
Tags: encryption, tls

## Обоснование
Передача или хранение данных в открытом виде делает их доступными при перехвате или краже носителя.

## Критерии приёмки
- Устаревшие протоколы шифрования отключены на точках входа
- Проверено включение шифрования на продуктивных БД, дисках и резервных копиях
