---
id: T-ITSM-013
title: Управление версиями и заметками о релизах
type: ITSM
scope: itsm
capability: change
status: draft
version: 1
owner: role-release-manager
level: SHOULD
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-CHG-REL «Управление изменениями и релизами»'
- 'COBIT 7: BAI06, BAI07; ITIL (Version 5) / ITIL 4: Change enablement, Release management, Service validation and testing; DORA: Streamlining change approval'
tags:
- release
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ITSM-013: Управление версиями и заметками о релизах

## Требование
`req~T-ITSM-013~1`

Каждый релиз должен получать уникальную версию, список вошедших изменений, известные ограничения и ссылку на подтверждённые артефакты сборки.

Needs: impl, itest
Tags: release

## Обоснование
Прозрачные заметки о релизе упрощают диагностику сбоев и информирование пользователей.

## Критерии приёмки
- Публикуемый changelog формируется автоматически из изменений релиза
- Каждому релизу сопоставлены конкретные версии артефактов и тег в репозитории
