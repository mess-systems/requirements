# Divergences from the refactor/v1-clean plan

Comparison date: 2026-11-29. The `refactor/v1-clean` branch exists in a local clone of [linked-workspace](https://github.com/mess-systems/linked-workspace) and points to the same commit as `origin/main` (`d4d53ed`). The branch does not exist on origin. The plan documents are in the working tree and are not committed to git.

Read: `docs/refactor/README.md`, `assessment.md`, `target-architecture.md`, `ui-redesign.md`, `adr/ADR-001-single-model-format.md`, `adr/ADR-002-keep-stack.md`.

The same documents refer to `plan.md` and to ADR-003…ADR-009. These files are not in the tree. The comparison does not include them.

The requirements take precedence over the plan. Below are only divergences and clarifications. Agreements are listed at the end to show what is already aligned.

## Divergences

| # | Plan | Requirement | What to do |
|---|---|---|---|
| 1 | Plan ADR-001: the session cache of old rooms is not migrated, and persistence directories are considered disposable. The plan does not require a separate history of model changes. The plan's data section title is "one format, no history": it refers to format history. | LW-FR-DAT-002 and LW-FR-REV-004 require save history: who, when, which identifiers, and rollback to a document that passes the schema. LW-FR-DAT-008 requires that the workspace files are enough after a save. | No format history is introduced. Content history is a requirement. The session cache can be deleted. |
| 2 | Plan section 3.3 postpones the MCP server "for later" and describes only reusing settings. | LW-FR-AGT-005 is a Must of phase v0.2: read and validate through MCP, writes only as a proposal. | MCP is part of v0.2, not an undefined "later". |
| 3 | `ui-redesign.md`, section 5: PNG and SVG export stays in the light palette; a theme option is outside the plan's scope. | LW-FR-RND-006 is a Should of phase v0.2: export in Light and in Dark, Light by default. | Light export by default matches. Theme choice is a v0.2 requirement, not a rejection. |
| 4 | Plan section 7: the compose example is an illustration, not a supported stack. The gateway overlay is removed. | LW-NFR-OPS-003 is a Must of phase v0.2: a supported docker compose example with the application and four external services, and `docker compose config` passes. LW-NFR-OPS-002 forbids putting them into the image. | Do not put them into the image. Support the four-service example instead of leaving it as an illustration. |
| 5 | Plan ADR-002 fixes the [AI SDK](https://ai-sdk.dev/docs/introduction) and a Chat Completions client as part of the stack. | LW-FR-AGT-001 and LW-FR-AGT-004 fix an API compatible with OpenAI Chat Completions and the agentgateway address in the compose contour. The client library is not named. | The contract matters more than the library. Changing the SDK needs no new requirement if the acceptance stays the same. |
| 6 | The plan does not describe three UI languages, WCAG 2.2 AA for pages, comments, review states, the catalog adapter, lineage, the quality report, the restore check, `/ready`, OpenTelemetry, SBOM and prompt injection fixtures. | The corresponding LW-FR and LW-NFR. The list is in the area tables. | This does not dispute a recorded decision. The requirements add scope that the plan does not have. |
| 7 | Plan section 3.3 says the application does not call Keycloak. Section 3.1 describes an `oidc` adapter that verifies a JWT against JWKS. | LW-FR-ACC-002 requires the `oidc` adapter. LW-NFR-OPS-002 forbids putting Keycloak into the image. | The adapter wording is correct: the application verifies the token and does not contain an identity server. |
| 8 | Plan ADR-002 keeps Bun as the only runtime. | The requirements do not name a runtime. | Decided on 2026-11-29: the runtime is a choice of the plan, not a requirement. Acceptance is not tied to Bun. |
| 9 | The keyboard table in `ui-redesign.md` writes the modifier as Ctrl. | The "Keyboard" section in `functional/edt.md`: Ctrl on Linux and Windows, Command on macOS. | A clarification, not a change of actions. |

## Agreements

- One `.archjson` file, without a format version field, without an old-shape reader and without migration: plan ADR-001 and LW-FR-MDL-001, LW-FR-MDL-009.
- The baseline is editable, and a time layer stores a delta. The plan refers to ADR-008; that ADR file is not in the tree. Requirement LW-FR-EDT-001 records this.
- Authentication ports `no-auth`, `oidc`, `proxy-headers` and policy ports `allow-all`, `opa`. An Open Policy Agent error results in a denial by default.
- The agent is off without settings, there is no default provider address, and a person applies the change.
- The `arch-*` packages do not read the environment. Configuration is entry point variables.
- The runtime remains a choice of the plan. The requirements do not fix it (item 8, decided on 2026-11-29).
- Collaborative editing on Yjs. The requirements allow a replacement if the COL area criteria are met.
- The image does not contain Keycloak, Apache APISIX, agentgateway or Open Policy Agent.
- System, Light and Dark themes from the mess-systems/brand tokens. One signal-color element per screen.
- The screen layout from `ui-redesign.md` is accepted as the acceptance for LW-FR-EDT-002 and the keyboard table, with clarification 9.
