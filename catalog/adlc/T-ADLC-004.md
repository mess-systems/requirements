---
id: T-ADLC-004
title: Обязательный прогон evals качества и безопасности в CI перед выпуском
type: ADLC
scope: adlc
capability: evals
status: draft
version: 1
owner: role-ml-engineering
level: MUST
applies_to:
- corp
- product
source:
- 'Каталог возможностей: модуль M-AI-MLSECOPS «Жизненный цикл моделей ИИ, evals и MLSecOps»'
- 'NIST AI RMF 1.0: MEASURE; ISO/IEC 42001:2023: A.6; DevSecOps Assessment Framework: T-MLMODEL-FILE, T-MLMODEL-VLN, T-MLMODEL-ROB'
tags:
- evals
- harness
links:
  adr: []
  depends_on: []
  verified_by: []
---
# T-ADLC-004: Обязательный прогон evals качества и безопасности в CI перед выпуском

## Требование
`req~T-ADLC-004~1`

Изменение модели, системного промпта, конфигурации поиска (RAG) или логики агента должно автоматически проверяться на версионируемом наборе оценок (evals) с блокировкой выпуска при падении ниже заданного порога.

Needs: impl, itest
Tags: evals, harness

## Обоснование
Правки в промптах и инструментах непредсказуемо влияют на поведение без регрессионного набора оценок.

## Критерии приёмки
- Набор evals хранится под контролем версий и включает сценарии качества и безопасности
- Сравнение метрик с базовой версией публикуется в результате запуска CI
