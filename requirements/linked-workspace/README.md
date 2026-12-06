# linked-workspace: requirements

Date: 2026-11-29. Status: draft, revision 1. English translation: 2026-12-05 (identifiers, structure, priorities, phases and statuses unchanged). Product: [linked-workspace from mess.systems](https://github.com/mess-systems/linked-workspace), repository `mess-systems/linked-workspace`. The product code is licensed AGPL-3.0-only, the product documentation CC BY 4.0. The texts in this directory are part of the [mess-systems/requirements](https://github.com/mess-systems/requirements) repository and are distributed under its CC BY 4.0.

Form template: the [skills-registry requirements, revision 2](https://github.com/mess-systems/skills-registry/blob/main/docs/requirements/skills-registry-requirements.ru.md): identifier, statement, acceptance criterion, MoSCoW, phase. Resource names, owners and environment codes follow the [mess.systems naming standard](https://github.com/mess-systems/naming-standard) and the package's link to the standard in [docs/naming-standard.md](https://github.com/mess-systems/requirements/blob/main/docs/naming-standard.md). Answers to the set's questions are recorded in [open-questions.md](open-questions.md); all of them were resolved on 2026-11-29.

The requirements describe what the product must be. The current code does not define them. Code matters only for [coverage.md](coverage.md): present, partial, missing. The comparison with the refactoring plan is in [refactor-divergences.md](refactor-divergences.md). The requirements take precedence over the plan.

## What the product is

linked-workspace is an open workplace for describing architecture that an organization runs itself. The model, views and wiki pages are linked: a view is a view of the model, not a separate drawing. The model is stored as `.archjson` files that can be kept in git and checked in CI. Several people edit the canvas at the same time. An agent can propose a change; a person applies it.

One process serves the UI, the wiki, the model and collaborative editing. External components (identity provider, HTTP gateway, LLM/MCP gateway, policy decision point) are not built into the application. They are connected through configuration and adapters.

## Scope

In scope: the `.archjson` format and its schema; the type catalog; the editor and themes; collaborative editing; comments and proposal review; rendering and export; the wiki; the agent, MCP and HTTP API; authentication and authorization; audit; history, import, export, quality and lineage; local start and start next to external components; observability; backup; accessibility; internationalization; testability.

Out of scope: see the section below.

## How to read identifiers

- `LW-FR-<AREA>-NNN`: functional requirement.
- `LW-NFR-<AREA>-NNN`: non-functional requirement.
- The area is a short code from the table below. The number has three digits and is not reused within an area.
- MoSCoW priority: Must, Should, Could, Won't. This revision has no Won't rows: rejected functions are listed in "Out of scope". The package letters `M`, `S`, `C`, `W` mean the same.
- Phase: `v0.1` is the first version after the refactoring; `v0.2` adds the wiki, the quality report, the contour with external components, MCP, audit, UI accessibility and moving the set to template files; `v1.0` adds the OpenMetadata catalog, lineage, review as a process, and scale. A Must of a later phase is not part of v0.1. The v0.1 scope is in [v0.1-scope.md](v0.1-scope.md).

## After v0.1 is fixed

Until the v0.1 scope is fixed, the set stays as tables and the directory is listed in `narrative_sets`. After it is fixed, the rows move into template files, the former identifier is written to `source`, and the directory is removed from `narrative_sets`. This is [LW-NFR-TST-005](non-functional/tst.md).

## Areas

| Code | File | Subject |
|---|---|---|
| MDL | [functional/mdl.md](functional/mdl.md) | model and the `.archjson` format |
| META | [functional/meta.md](functional/meta.md) | metamodel and type catalog |
| EDT | [functional/edt.md](functional/edt.md) | editor and action layout |
| COL | [functional/col.md](functional/col.md) | collaborative editing |
| REV | [functional/rev.md](functional/rev.md) | comments and review |
| RND | [functional/rnd.md](functional/rnd.md) | rendering and export |
| WIK | [functional/wik.md](functional/wik.md) | wiki |
| AGT | [functional/agt.md](functional/agt.md) | agent, MCP, HTTP API, LLM contract |
| ACC | [functional/acc.md](functional/acc.md) | authentication and authorization |
| AUD | [functional/aud.md](functional/aud.md) | audit |
| DAT | [functional/dat.md](functional/dat.md) | history, import, catalogs, quality, lineage |
| I18N | [functional/i18n.md](functional/i18n.md) | internationalization |
| A11Y | [non-functional/a11y.md](non-functional/a11y.md) | accessibility |
| PERF | [non-functional/perf.md](non-functional/perf.md) | performance and scale |
| OPS | [non-functional/ops.md](non-functional/ops.md) | operations |
| SEC | [non-functional/sec.md](non-functional/sec.md) | cybersecurity |
| TST | [non-functional/tst.md](non-functional/tst.md) | testability |

The totals are at the end of this file. Recount them when the tables change.

## Documents of the set

| File | Contents |
|---|---|
| [stakeholders.md](stakeholders.md) | stakeholders: goals, scenarios, their requirements |
| [use-cases.md](use-cases.md) | step-by-step scenarios |
| [glossary.md](glossary.md) | terms |
| [architecture-constraints.md](architecture-constraints.md) | auth, policy and AI gateway seams, run modes |
| [functional/](functional/mdl.md) | functional requirements by area |
| [non-functional/](non-functional/ops.md) | non-functional requirements by area |
| [coverage.md](coverage.md) | status in the `main` code at commit `d4d53ed` |
| [v0.1-scope.md](v0.1-scope.md) | Musts of phase v0.1 |
| [refactor-divergences.md](refactor-divergences.md) | divergences from the `refactor/v1-clean` plan |
| [open-questions.md](open-questions.md) | questions and decisions of 2026-11-29 |

## Out of scope

- A public service that mess.systems hosts for other people's models. How an instance is published is the organization's decision and is not part of this set.
- Built-in multi-tenancy. Confirmed for v0.1: one organization boundary, one instance. A second organization gets a second instance.
- Built-in Keycloak, Apache APISIX, agentgateway, Open Policy Agent, an own password store, an own model provider.
- A second model format, reading the old shape, document migration and a format version field.
- Automatic application of agent changes without a person.
- ArchiMate certification and The Open Group specification text. "ArchiMate" is used only as an adjective for the style of the type catalog. The trademark belongs to The Open Group ([ArchiMate overview](https://www.opengroup.org/archimate-forum/archimate-overview)).
- Billing, pricing plans and a public internet hub of models.
- A mandatory database as the source of truth. The durable copy is the workspace files.

## Sources

Product names were checked against these pages. In the requirements they mean what is written there, not a neighbouring implementation.

| Name | Source |
|---|---|
| linked-workspace, CLI `mess-arch` | [product README](https://github.com/mess-systems/linked-workspace) |
| mess.systems brand, tokens | [mess-systems/brand](https://github.com/mess-systems/brand) |
| Naming standard | [naming-standard](https://github.com/mess-systems/naming-standard) |
| Keycloak | [keycloak.org](https://www.keycloak.org/) |
| Apache APISIX | [apisix.apache.org](https://apisix.apache.org/) |
| agentgateway | [agentgateway.dev](https://agentgateway.dev/), [repository](https://github.com/agentgateway/agentgateway) |
| Open Policy Agent | [openpolicyagent.org](https://www.openpolicyagent.org/) |
| OpenTelemetry | [opentelemetry.io, signals](https://opentelemetry.io/docs/concepts/signals/) |
| Model Context Protocol | [modelcontextprotocol.io](https://modelcontextprotocol.io/) |
| Yjs | [github.com/yjs/yjs](https://github.com/yjs/yjs) |
| WCAG 2.2 | [W3C Recommendation](https://www.w3.org/TR/WCAG22/) |
| Twelve-Factor App, config | [12factor.net/config](https://12factor.net/config) |
| JSON Schema | [json-schema.org](https://json-schema.org/) |
| Docker Compose | [docs.docker.com/compose](https://docs.docker.com/compose/) |
| CycloneDX, ECMA-424 | [cyclonedx.org/specification/overview](https://cyclonedx.org/specification/overview/) |
| gitleaks | [github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) |
| public npm registry | [docs.npmjs.com, registry](https://docs.npmjs.com/cli/v10/using-npm/registry) |
| OpenMetadata | [open-metadata.org](https://open-metadata.org/) |
| OWASP LLM01 Prompt Injection | [genai.owasp.org](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) |
| Bun | [bun.sh](https://bun.sh/) |

## Totals

Counted from the area tables. Recount when rows change.

| Area | Total | Must | Should | Could |
|---|---|---|---|---|
| FR-MDL | 9 | 8 | 1 | 0 |
| FR-META | 5 | 3 | 1 | 1 |
| FR-EDT | 10 | 7 | 3 | 0 |
| FR-COL | 5 | 5 | 0 | 0 |
| FR-REV | 7 | 4 | 3 | 0 |
| FR-RND | 11 | 6 | 5 | 0 |
| FR-WIK | 4 | 3 | 1 | 0 |
| FR-AGT | 21 | 16 | 4 | 1 |
| FR-ACC | 9 | 8 | 1 | 0 |
| FR-AUD | 4 | 2 | 2 | 0 |
| FR-DAT | 8 | 4 | 3 | 1 |
| FR-I18N | 4 | 4 | 0 | 0 |
| NFR-A11Y | 4 | 3 | 1 | 0 |
| NFR-PERF | 4 | 2 | 2 | 0 |
| NFR-OPS | 9 | 8 | 1 | 0 |
| NFR-SEC | 8 | 6 | 2 | 0 |
| NFR-TST | 6 | 4 | 2 | 0 |
| **Total** | **128** | **93** | **32** | **3** |

| Phase | Requirements |
|---|---|
| v0.1 | 49 |
| v0.2 | 66 |
| v1.0 | 13 |
