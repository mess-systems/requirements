# Coverage by the current code

Date: 2026-12-22 (partial update for #125 / PRs #129-#132 and #127 / PR #133 at commit `cbfa58c`; other rows retain the 2026-11-29 baseline at commit `d4d53ed`). Code: [mess-systems/linked-workspace](https://github.com/mess-systems/linked-workspace), branch `main`. Paths in the "Where" column are relative to the root of that repository. The `refactor/v1-clean` plan is not part of the coverage: it is not code yet.

Statuses:

- **present**: the behavior of the requirement exists in the code or in already accepted product documentation;
- **partial**: only part of the acceptance is done; the comment says which part;
- **missing**: not started.

The summary counts all requirements of the set. Must only is shown separately.

| Slice | Total | present | partial | missing |
|---|---|---|---|---|
| All requirements | 134 | 33 | 43 | 58 |
| Must only | 95 | 24 | 39 | 32 |
| Must of phase v0.1 | 49 | 19 | 24 | 6 |

## MDL

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-MDL-001](functional/mdl.md) | v0.1 | Must | partial | packages/arch-core/src/schema/load.ts | Reading the old shape is rejected, but packages/arch-core/src/schema/diagram-spec.ts remains a second file parser. |
| [LW-FR-MDL-002](functional/mdl.md) | v0.1 | Must | present | packages/arch-core/src/schema/arch-project.ts | Elements have no coordinates; coordinates live in the view. |
| [LW-FR-MDL-003](functional/mdl.md) | v0.1 | Must | present | packages/arch-core/src/schema/arch-project.ts | Reference checks and schema tests exist. |
| [LW-FR-MDL-004](functional/mdl.md) | v0.1 | Must | present | packages/arch-core/src/schema/arch-project.ts | A duplicate identifier is rejected. |
| [LW-FR-MDL-005](functional/mdl.md) | v0.1 | Must | present | packages/arch-core/src/schema/compose-time-layers.ts | Layer deltas and a composition test exist. |
| [LW-FR-MDL-006](functional/mdl.md) | v0.1 | Must | partial | docs/ARCHJSON-LLM-PLAYBOOK.md | Text for LLMs exists. There is no published JSON Schema with a URI in `$schema`, and the text still mentions the version field. |
| [LW-FR-MDL-007](functional/mdl.md) | v0.1 | Must | present | packages/arch-cli | The validate:archjson command returns a non-zero code on a schema error. |
| [LW-FR-MDL-008](functional/mdl.md) | v0.2 | Should | present | packages/arch-core/src/schema/arch-types.ts | At most 100 non-empty string keys. |
| [LW-FR-MDL-009](functional/mdl.md) | v0.1 | Must | missing | packages/arch-core/src/schema/arch-project.ts | The format version field is required. There is no revision URI in `$schema`. Old-shape branches exist in the code. |
| [LW-FR-MDL-010](functional/mdl.md) | v0.2 | Must | present | schemas/archjson/1.json, packages/arch-core/src/arch-project.ts, apps/workspace/src/workspace/proposal-decide.ts | Optional service-catalog metadata (`owner`, `lifecycle`, `trustBoundary`, `resourceAttrs`, `externalRefs`, `evidence[]`) validated and preserved on proposal accept (#127, PR #133). |

## META

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-META-001](functional/meta.md) | v0.1 | Must | present | metamodel/archimate-3.2.json | The catalog example has names and layers, without specification text. See metamodel/README.md. |
| [LW-FR-META-002](functional/meta.md) | v0.1 | Must | present | packages/arch-core/src/schema/arch-types.ts | A type outside the enumeration is rejected. |
| [LW-FR-META-003](functional/meta.md) | v0.1 | Must | partial | packages/arch-core/src/schema/metamodel-catalog.test.ts | A test comparing the file and the table exists. The table in code remains a second copy; replacing the file does not switch types by itself. |
| [LW-FR-META-004](functional/meta.md) | v0.2 | Should | missing |  | No rules for allowed type pairs. |
| [LW-FR-META-005](functional/meta.md) | v1.0 | Could | missing |  | A model does not refer to a selected catalog. |

## EDT

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-EDT-001](functional/edt.md) | v0.1 | Must | partial | apps/workspace/src/client/collab-app.ts | Canvas editing exists. The baseline is read-only; the delta is written to a layer. |
| [LW-FR-EDT-002](functional/edt.md) | v0.1 | Must | missing | apps/workspace/public/index.html | Several rows of buttons; some actions are repeated. |
| [LW-FR-EDT-003](functional/edt.md) | v0.1 | Must | partial | apps/workspace/src/client/collab-app.ts | Some shortcuts are handled. No registry and no help on "?". |
| [LW-FR-EDT-004](functional/edt.md) | v0.1 | Must | partial | apps/workspace/src/client/theme.ts | System, Light and Dark and the brand token check exist. Sizes are hard-coded numbers; the one-signal budget is not checked. |
| [LW-FR-EDT-005](functional/edt.md) | v0.1 | Must | present | apps/workspace/src/client/collab-app.ts | Selection, moving, connecting and undoing one's own step exist. |
| [LW-FR-EDT-006](functional/edt.md) | v0.2 | Should | partial | apps/workspace/src/client/collab-app.ts | Popover editing of nodes and edges exists, not all inspector fields. |
| [LW-FR-EDT-007](functional/edt.md) | v0.2 | Should | present | apps/workspace/src/client/collab-app.ts | elkjs layout writes view coordinates. |
| [LW-FR-EDT-008](functional/edt.md) | v0.1 | Must | present | packages/arch-render/src/editor/grid.ts | Grid, snapping, zoom, fit and minimap exist. |
| [LW-FR-EDT-009](functional/edt.md) | v0.2 | Must | partial | apps/workspace/src/client/collab-app.ts | Some buttons are disabled without write access. Not every action shows a reason. |
| [LW-FR-EDT-010](functional/edt.md) | v0.2 | Should | missing |  | Import and export exist only in the editor. |

## COL

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-COL-001](functional/col.md) | v0.1 | Must | partial | packages/arch-collab/src/y-arch-sync.ts | A Yjs session exists. No two-client test that checks the written file. The document wire is duplicated. |
| [LW-FR-COL-002](functional/col.md) | v0.1 | Must | present | apps/workspace/src/client/collab-app.ts | The other participant's name and cursor are sent through awareness. |
| [LW-FR-COL-003](functional/col.md) | v0.1 | Must | present | apps/workspace/src/client/collab-app.ts | UndoManager rolls back the local client's steps. |
| [LW-FR-COL-004](functional/col.md) | v0.2 | Must | partial | apps/workspace/src/main.ts | A read-only projection exists for WebSocket. REST writes do not ask the policy. |
| [LW-FR-COL-005](functional/col.md) | v0.1 | Must | partial | packages/arch-collab/src/y-arch-sync.test.ts | Document convergence is tested. No scenario with two clients in one tick. |

## REV

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-REV-001](functional/rev.md) | v0.2 | Must | missing |  | No separate comments file next to the model. |
| [LW-FR-REV-002](functional/rev.md) | v0.1 | Must | partial | packages/arch-agent | The agent returns a proposal and a person applies it. No common diff for any proposal. |
| [LW-FR-REV-003](functional/rev.md) | v1.0 | Should | partial | apps/workspace/src/workspace/proposals.ts, apps/workspace/src/workspace/proposal-decide.ts | Proposal states `pending`, `accepted`, `partially-accepted`, `rejected` and `stale` (decided proposals are never stale) implemented in #129; two-person author-separation policy check is not yet enforced. |
| [LW-FR-REV-004](functional/rev.md) | v0.2 | Should | missing |  | Save history is not shown in the UI. |
| [LW-FR-REV-005](functional/rev.md) | v0.2 | Must | missing |  | No review panel for MCP proposals. Accept all and reject are not implemented. |
| [LW-FR-REV-006](functional/rev.md) | v0.2 | Should | missing |  | No base revision, so no stale state. |
| [LW-FR-REV-007](functional/rev.md) | v0.2 | Must | missing |  | No partial accept of a proposal. |

## RND

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-RND-001](functional/rnd.md) | v0.1 | Must | present | packages/arch-render/src/editor | Canvas, PNG and SVG go through one pipeline. |
| [LW-FR-RND-002](functional/rnd.md) | v0.1 | Must | present | packages/arch-render/src/headless/render.ts | Browserless PNG and SVG of the active view exist. |
| [LW-FR-RND-003](functional/rnd.md) | v0.1 | Must | partial | packages/arch-export/src/markdown/render-diagram-markdown.ts | Markdown export exists. The two explicit menu items are not separated. |
| [LW-FR-RND-004](functional/rnd.md) | v0.1 | Must | present | packages/arch-export/src/mermaid/render-mermaid.ts | Mermaid export exists. |
| [LW-FR-RND-005](functional/rnd.md) | v0.1 | Must | partial | packages/arch-core/src/io/archjson.ts | The file is written and read. No separate round-trip comparison of the composed graph. |
| [LW-FR-RND-006](functional/rnd.md) | v0.2 | Should | missing | docs/branding.md | PNG and SVG are captured in the light palette. |
| [LW-FR-RND-007](functional/rnd.md) | v0.2 | Should | partial | apps/workspace/src/workspace/wikilinks.ts | The embed syntax exists. The view is not drawn on the page; there is a jump to the model. |
| [LW-FR-RND-008](functional/rnd.md) | v0.2 | Must | missing | apps/workspace/src/client/collab-app.ts | The canvas backing store equals the CSS size. The device pixel ratio is not used, on the canvas or on the minimap. |
| [LW-FR-RND-009](functional/rnd.md) | v0.2 | Should | missing | packages/arch-render/src/editor | Scale is multiplied into fonts and borders without rounding. Zoom steps are 0.9 and 1.1 factors. No minimum label size. |
| [LW-FR-RND-010](functional/rnd.md) | v0.2 | Should | present | packages/arch-render/src/editor/nodes.ts | Node title, subtitle and property line do not overlap across zoom levels and truncate with ellipsis (#125, PR #129). |
| [LW-FR-RND-011](functional/rnd.md) | v0.2 | Should | present | packages/arch-render/src/editor/nodes.ts, packages/arch-render/src/editor/edge-router.ts, apps/workspace/src/workspace/layout-validation.ts | Placement strategies, automatic layout, layout validation, container-first paint order (`GROUPING` before edges) and header-band label avoidance implemented (#125, PRs #129 and #131). |

## WIK

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-WIK-001](functional/wik.md) | v0.2 | Must | present | apps/workspace/src/workspace/pages.ts | Markdown pages are created, edited and deleted. |
| [LW-FR-WIK-002](functional/wik.md) | v0.2 | Must | partial | apps/workspace/src/client/shell.ts | A page link opens the page. An element link shows a message and does not select the node. |
| [LW-FR-WIK-003](functional/wik.md) | v0.2 | Must | partial | apps/workspace/src/client/shell.ts | Page preview exists. Markup completeness and view embeds are not done. |
| [LW-FR-WIK-004](functional/wik.md) | v0.2 | Should | missing |  | No search across pages and element names. |
| [LW-FR-WIK-005](functional/wik.md) | v0.2 | Should | present | apps/workspace/src/workspace/docs-index.ts, apps/workspace/src/workspace/wikilinks.ts, apps/workspace/src/workspace/pages.ts | MADR v4.0.0 ADR and OKF v0.3 note parsing plus deterministic reverse index from frontmatter refs and `[[el:id]]` wikilinks rebuilt from Git files (#127, PR #133). |
| [LW-FR-WIK-006](functional/wik.md) | v0.2 | Should | present | apps/workspace/src/workspace/mcp.ts, apps/workspace/src/workspace/proposals.ts, apps/workspace/src/workspace/proposal-decide.ts | Read-only `doc_list`, `doc_get`, `doc_search` and proposal-gated `doc_propose` with secret-scan gate over MCP (#127, PR #133). |

## AGT

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-AGT-001](functional/agt.md) | v0.1 | Must | partial | packages/arch-agent | Without the three variables the agent is not called. The code still has a default provider address. |
| [LW-FR-AGT-002](functional/agt.md) | v0.1 | Must | present | packages/arch-agent | The agent does not apply a change by itself. |
| [LW-FR-AGT-003](functional/agt.md) | v0.1 | Must | partial | packages/arch-agent | A validation tool exists. No explicit rule against showing an invalid proposal. |
| [LW-FR-AGT-004](functional/agt.md) | v0.2 | Must | missing | docs/DOCKER.md | The start example has no agentgateway service. |
| [LW-FR-AGT-005](functional/agt.md) | v0.2 | Must | partial | apps/workspace/src/workspace/mcp.ts | A hand-written JSON-RPC handler at `/mcp` has read, validate and write tools behind the policy check. A write creates an in-memory proposal and leaves the file unchanged. No MCP SDK, no initialization, no stdio. |
| [LW-FR-AGT-006](functional/agt.md) | v0.2 | Must | partial | apps/workspace/src/main.ts | REST read and write of models and pages exists. No proposal intake and no common policy check. |
| [LW-FR-AGT-007](functional/agt.md) | v0.1 | Must | partial | packages/arch-agent | Tools are limited to the working directory. The contract in the prompt still describes the version field. |
| [LW-FR-AGT-008](functional/agt.md) | v0.2 | Should | missing |  | The request carries a wider snapshot than the selected fragment. |
| [LW-FR-AGT-009](functional/agt.md) | v1.0 | Could | missing |  | No set of reference requests. |
| [LW-FR-AGT-010](functional/agt.md) | v0.2 | Must | present | apps/workspace/src/workspace/mcp.ts, apps/workspace/src/workspace/mcp-sdk.test.ts | Official MCP TypeScript SDK over Streamable HTTP `/mcp` and stdio `mess-arch mcp`, revisions `2025-03-26` through `2026-07-28`, `resources/list` and `prompts/list` (#125, PR #129). |
| [LW-FR-AGT-011](functional/agt.md) | v0.2 | Must | missing |  | `read_model` returns a whole model. No view snapshot, no revision, no operation list. |
| [LW-FR-AGT-012](functional/agt.md) | v0.2 | Must | present | apps/workspace/src/workspace/mcp.ts, apps/workspace/src/workspace/canvas-ops.ts | `canvas_act` reads room-first (`readCurrentModel`), targets active `viewId`, syncs `viewEdges` for placed relations, exposes schema hints, and returns a validated proposal preview (#125, PRs #129-#132). |
| [LW-FR-AGT-013](functional/agt.md) | v0.2 | Must | missing |  | A proposal stores only the model identifier and the time. No principal, client, source, evidence or confidence. |
| [LW-FR-AGT-014](functional/agt.md) | v0.2 | Should | missing |  | Proposals are kept in memory with no limit. |
| [LW-FR-AGT-015](functional/agt.md) | v0.2 | Must | partial | apps/workspace/src/main.ts | `PUT` and `save` write the file and answer `ok` without updating an open room. Proposal accept already applies to the room. |
| [LW-FR-AGT-016](functional/agt.md) | v0.2 | Must | partial | apps/workspace/src/workspace/mcp.ts | `canvas_snapshot` drops relation labels and properties, element tags and documentation, and view containers. |
| [LW-FR-AGT-017](functional/agt.md) | v0.2 | Must | missing |  | Only `canvas_snapshot` and `canvas_act`. No list, get, proposal status, dry run or events. |
| [LW-FR-AGT-018](functional/agt.md) | v0.2 | Must | missing |  | No way to propose a new model over MCP. |
| [LW-FR-AGT-019](functional/agt.md) | v0.2 | Must | partial | apps/workspace/src/workspace/templates.ts | Identifiers carry a random suffix. Errors are plain strings without candidates. |
| [LW-FR-AGT-020](functional/agt.md) | v0.2 | Should | missing |  | The catalog is a list of type names. |
| [LW-FR-AGT-021](functional/agt.md) | v0.2 | Should | missing |  | `canvas_act` is capped at 200 operations; there is no import proposal. |
| [LW-FR-AGT-022](functional/agt.md) | v0.2 | Should | present | apps/workspace/src/workspace/mcp.ts, apps/workspace/src/workspace/docs-index.ts | Read-only `impact_analysis` MCP tool with BFS hop distance, `trustBoundary` crossings, affected owners and linked docs (#127, PR #133). |

## ACC

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-ACC-001](functional/acc.md) | v0.1 | Must | partial | packages/arch-collab/src/auth/verify-principal.ts | Without a token the subject is anonymous. No explicit AUTH_MODE=no-auth mode. |
| [LW-FR-ACC-002](functional/acc.md) | v0.2 | Must | missing | packages/arch-collab/src/auth/verify-principal.ts | No JWT verification against JWKS. |
| [LW-FR-ACC-003](functional/acc.md) | v0.2 | Must | partial | packages/arch-collab/src/auth/verify-principal.ts | Trusting headers is enabled by a flag. The connection peer is not checked. |
| [LW-FR-ACC-004](functional/acc.md) | v0.1 | Must | present | packages/arch-collab/src/auth/opa-client.ts | Without a policy address, actions are allowed. |
| [LW-FR-ACC-005](functional/acc.md) | v0.2 | Must | partial | packages/arch-collab/src/auth/opa-client.ts | Decision point call, timeout and fail-open exist. Not every entry point uses them. |
| [LW-FR-ACC-006](functional/acc.md) | v0.2 | Must | partial | apps/workspace/src/main.ts | WebSocket, the agent and the snapshot ask the policy. REST for models and pages does not. |
| [LW-FR-ACC-007](functional/acc.md) | v1.0 | Should | partial | apps/workspace/src/main.ts | The snapshot can hide fields. No general policy-based redaction of the view. |
| [LW-FR-ACC-008](functional/acc.md) | v0.2 | Must | partial | packages/arch-collab/src/auth/types.ts | Subject kinds are defined. No rule that distinguishes agent from human. |
| [LW-FR-ACC-009](functional/acc.md) | v0.2 | Must | partial | apps/workspace/src/workspace/mcp.ts | Each MCP call asks the policy with `read` or `write`. `tools/list` does not depend on the principal. |

## AUD

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-AUD-001](functional/aud.md) | v0.2 | Must | missing |  | No action log with an allow or deny result. |
| [LW-FR-AUD-002](functional/aud.md) | v0.2 | Must | missing |  | Applying a proposal does not record both subjects. |
| [LW-FR-AUD-003](functional/aud.md) | v1.0 | Should | missing |  | No log export. |
| [LW-FR-AUD-004](functional/aud.md) | v1.0 | Should | missing |  | No append-only log. |

## DAT

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-DAT-001](functional/dat.md) | v0.1 | Must | partial | packages/arch-core/src/io/archjson.ts | The file is read after writing. No round-trip graph comparison with a layer. |
| [LW-FR-DAT-002](functional/dat.md) | v0.2 | Must | missing |  | Save history with author and rollback is not kept. |
| [LW-FR-DAT-003](functional/dat.md) | v0.2 | Should | missing |  | No quality report. |
| [LW-FR-DAT-004](functional/dat.md) | v1.0 | Should | missing |  | No command or screen for the relation chain. |
| [LW-FR-DAT-005](functional/dat.md) | v1.0 | Should | missing |  | No OpenMetadata adapter. |
| [LW-FR-DAT-006](functional/dat.md) | v1.0 | Could | missing |  | The external dataset key in the lineage export is not defined. |
| [LW-FR-DAT-007](functional/dat.md) | v0.1 | Must | present | packages/arch-import/src/compose-to-archjson.ts | Compose import gives a schema document and is covered by a test. |
| [LW-FR-DAT-008](functional/dat.md) | v0.1 | Must | partial | apps/workspace/src/workspace/hydrate.ts | Autosave writes files. No test that deletes the session cache. |
| [LW-FR-DAT-009](functional/dat.md) | v0.2 | Should | present | packages/arch-cli/src/commands/ingest.ts, packages/arch-cli/src/ingest/, packages/arch-cli/src/commands/import-compose.ts | Read-only `IngestAdapter` contract, deterministic delta runner, `compose` (consolidated with `import:compose`), `k8s` (names-only secrets) and `lineage` adapters emitting evidence-backed proposals (#127, PR #133). |

## I18N

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-FR-I18N-001](functional/i18n.md) | v0.2 | Must | missing |  | No EN, RU and zh-CN string catalogs. |
| [LW-FR-I18N-002](functional/i18n.md) | v0.1 | Must | partial |  | Model fields are not translated by anything. No language switcher and no file invariance test. |
| [LW-FR-I18N-003](functional/i18n.md) | v0.1 | Must | partial |  | Language switching is not implemented, so it does not rewrite the file. No check. |
| [LW-FR-I18N-004](functional/i18n.md) | v0.2 | Must | missing | packages/arch-render/src/editor/constants.ts | The canvas uses a system monospace font. The brand fonts serve only the HTML interface, and the Plex Mono files have no Cyrillic. |

## A11Y

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-NFR-A11Y-001](non-functional/a11y.md) | v0.2 | Must | missing |  | No WCAG 2.2 AA check of pages and no text list of the view. |
| [LW-NFR-A11Y-002](non-functional/a11y.md) | v0.1 | Must | partial | packages/arch-render/src/editor/theme-contrast.test.ts | Canvas contrast is computed. Contrast of the whole UI is not. |
| [LW-NFR-A11Y-003](non-functional/a11y.md) | v0.2 | Must | partial | apps/workspace/public/index.html | Some buttons have accessible names. No keyboard traversal of all actions and no 24 CSS pixel threshold. |
| [LW-NFR-A11Y-004](non-functional/a11y.md) | v0.2 | Should | missing |  | No moving nodes with the arrow keys. |

## PERF

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-NFR-PERF-001](non-functional/perf.md) | v0.2 | Must | missing |  | No time threshold on a document of this size. |
| [LW-NFR-PERF-002](non-functional/perf.md) | v0.2 | Must | missing |  | No frame measurement. |
| [LW-NFR-PERF-003](non-functional/perf.md) | v1.0 | Should | missing |  | No five-client setup. |
| [LW-NFR-PERF-004](non-functional/perf.md) | v1.0 | Should | missing |  | No PNG time threshold. |

## OPS

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-NFR-OPS-001](non-functional/ops.md) | v0.1 | Must | present | README.md | bun run start and docker compose up bring up one process. See demo.sh. |
| [LW-NFR-OPS-002](non-functional/ops.md) | v0.1 | Must | present | Dockerfile | The image builds the application. The four external products are not copied into it. |
| [LW-NFR-OPS-003](non-functional/ops.md) | v0.2 | Must | missing | docker-compose.gateway.yml | An HTTP gateway and a policy are described alongside, without Keycloak and agentgateway. The upstream name in the description does not match the service name. |
| [LW-NFR-OPS-004](non-functional/ops.md) | v0.1 | Must | missing | packages/arch-agent | Packages read the environment, there is no single schema per process, and the agent has a default address. |
| [LW-NFR-OPS-005](non-functional/ops.md) | v0.1 | Must | partial | apps/workspace/src/main.ts | GET /health returns 200. No /ready route. |
| [LW-NFR-OPS-006](non-functional/ops.md) | v0.2 | Must | missing |  | No OpenTelemetry export. |
| [LW-NFR-OPS-007](non-functional/ops.md) | v0.2 | Must | missing |  | No restore procedure and no test on an empty directory. |
| [LW-NFR-OPS-008](non-functional/ops.md) | v0.2 | Must | missing |  | Startup does not report a schema rejection through a separate /ready and does not promise to keep a foreign file. |
| [LW-NFR-OPS-009](non-functional/ops.md) | v1.0 | Should | missing |  | No mess.systems/* labels in the deployment example. |

## SEC

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-NFR-SEC-001](non-functional/sec.md) | v0.1 | Must | partial | .github/workflows/ci.yml | gitleaks on the tree and the history runs in CI. No check of the log and API responses for a secret value. |
| [LW-NFR-SEC-002](non-functional/sec.md) | v0.1 | Must | partial | .github/workflows/ci.yml | Installation uses a frozen lockfile. No CI check that the registry is public only. |
| [LW-NFR-SEC-003](non-functional/sec.md) | v0.2 | Must | missing |  | No SBOM is attached to a release. No image release with such an artifact. |
| [LW-NFR-SEC-004](non-functional/sec.md) | v0.2 | Must | missing |  | No prompt injection fixture set. Model fields are not separated into a data block. |
| [LW-NFR-SEC-005](non-functional/sec.md) | v0.1 | Must | missing | SECURITY.md | The product repository has a vulnerability reporting procedure. The TH-1…TH-12 threat table is not there. |
| [LW-NFR-SEC-006](non-functional/sec.md) | v0.2 | Should | missing | apps/workspace/src/main.ts | Any origin is allowed for JSON responses. |
| [LW-NFR-SEC-007](non-functional/sec.md) | v0.1 | Must | missing | Dockerfile | The image sets no user instruction; the process runs as root. |
| [LW-NFR-SEC-008](non-functional/sec.md) | v0.2 | Should | missing |  | No dependency licence check in CI. |
| [LW-NFR-SEC-009](non-functional/sec.md) | v0.2 | Must | present | apps/workspace/src/workspace/secret-scan.ts, apps/workspace/src/workspace/mcp.ts, packages/arch-cli/src/ingest/runner.ts | Deterministic `secret-scan` gate on MCP write, import, `doc_propose` and ingestion paths reporting field paths without echoing values (#127, PR #133). |

## TST

| ID | Phase | MoSCoW | Status | Where | Comment |
|---|---|---|---|---|---|
| [LW-NFR-TST-001](non-functional/tst.md) | v0.1 | Must | missing |  | The identifiers of this set do not appear in the product tests. |
| [LW-NFR-TST-002](non-functional/tst.md) | v0.1 | Must | partial | tools/fixtures | Model fixtures exist. No "minimal, broken reference, foreign shape" triple as acceptance. |
| [LW-NFR-TST-003](non-functional/tst.md) | v0.2 | Must | missing | apps/workspace/src/main.ts | No route test on a temporary port. |
| [LW-NFR-TST-004](non-functional/tst.md) | v1.0 | Should | present |  | Until the move to template files is done, the OpenFastTrace marker is not required. The code has no markers, which matches the current acceptance. |
| [LW-NFR-TST-005](non-functional/tst.md) | v0.2 | Must | missing |  | The set directory is still in narrative_sets. Moving rows to template files has not started. |
| [LW-NFR-TST-006](non-functional/tst.md) | v0.2 | Should | missing | .github/workflows/ci.yml | CI installs a system font package for the PNG goldens. |
