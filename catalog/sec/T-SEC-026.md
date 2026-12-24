---
id: T-SEC-026
title: Регулярная проверка осведомлённости и учебные сценарии
type: SEC
scope: sec
capability: scan
status: draft
version: 1
owner: role-security-engineers
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-SEC-EDU «Обучение, осведомлённость и культура ИБ»'
- 'NIST CSF 2.0: PR.AT; OWASP SAMM v2.2.0: Education & Guidance; DevSecOps Assessment Framework: P-EDU-AWR, P-EDU-KB'
tags:
- awareness
- drills
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-SEC-026: Регулярная проверка осведомлённости и учебные сценарии

## Требование
`req~T-SEC-026~1`

Осведомлённость сотрудников должна периодически проверяться через учебные сценарии (включая распознавание фишинга и сообщение об инциденте) с адресной обратной связью и обновлением программы обучения.

Needs: impl, itest
Tags: awareness, drills

## Обоснование
Однократное чтение правил не формирует устойчивого навыка реакции на реальную атаку.

## Критерии приёмки
- Проводятся регулярные учебные проверки с агрегированным анализом результатов
- По итогам обновляются материалы для наиболее рискованных тем
