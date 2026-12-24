---
id: T-SEC-023
title: Разбор уроков и обновление детектов после инцидента ИБ
type: SEC
scope: sec
capability: siem
status: draft
version: 1
owner: role-secops
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-SECOPS-IR «Мониторинг ИБ, реагирование и восстановление»'
- 'NIST CSF 2.0: DE.CM, DE.AE, RS.MA, RS.AN, RS.CO, RS.MI, RC.RP, RC.CO; OWASP SAMM v2.2.0: Incident Management; COBIT 7: DSS05'
tags:
- lessons-learned
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-023: Разбор уроков и обновление детектов после инцидента ИБ

## Требование
`req~T-SEC-023~1`

После каждого критичного инцидента ИБ и проведённых учений должен оформляться разбор уроков с новыми правилами обнаружения, корректирующими задачами и проверкой их выполнения.

Needs: impl, itest
Tags: lessons-learned

## Обоснование
Без обратной связи аналогичные атаки снова остаются незамеченными.

## Критерии приёмки
- По результатам разбора обновлены правила корреляции и соответствующие плейбуки
- Статус корректирующих мер отслеживается до полного закрытия
