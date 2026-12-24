---
id: T-COLLAB-001
title: Реестр статей базы знаний с владельцем и сроком пересмотра
type: COLLAB
scope: collab
capability: wiki
status: draft
version: 1
owner: role-knowledge-manager
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-ORG-KM «Организационные изменения, кадры и знания»'
- 'COBIT 7: APO07, BAI05, BAI08; ITIL (Version 5) / ITIL 4: Workforce and talent management, Organizational change management, Knowledge management'
tags:
- knowledge
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-COLLAB-001: Реестр статей базы знаний с владельцем и сроком пересмотра

## Требование
`req~T-COLLAB-001~1`

Операционные инструкции, регламенты и решения типовых задач должны храниться в централизованной базе знаний с указанием владельца, даты последнего пересмотра, статуса актуальности и срока следующей проверки.

Needs: impl, itest
Tags: knowledge

## Обоснование
Устаревшие инструкции вводят команды в заблуждение и приводят к ошибкам при сбоях.

## Критерии приёмки
- Каждая статья эксплуатации содержит владельца и дату ревизии
- Просроченные статьи автоматически помечаются для пересмотра или архивирования
