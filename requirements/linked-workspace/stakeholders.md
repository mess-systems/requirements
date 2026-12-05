# Stakeholders

The normative requirement text is in the area file. Here each stakeholder has goals, scenarios and a list of their requirements. One requirement can appear under two stakeholders if a scenario cannot be done without it. The `mess.systems/owner` label holds `team-architecture`: a neutral group name, not a person and not a real access group.

## Architect

Goals: keep a consistent model rather than a set of drawings; show the baseline and the intended change; publish a view so that a page links to an element.

Scenarios: [UC-01](use-cases.md), [UC-02](use-cases.md).

| ID | Why it matters to this stakeholder |
|---|---|
| LW-FR-MDL-001…009 | one model file that can be validated |
| LW-FR-META-001…005 | their own type catalog, without someone else's specification text |
| LW-FR-EDT-001…009 | draw and edit views |
| LW-FR-RND-001…007 | hand over an image, Markdown, Mermaid and the file |
| LW-FR-WIK-001…004 | a page next to the model |
| LW-FR-I18N-002, LW-FR-I18N-003 | model names are not rewritten by a language change |
| LW-NFR-A11Y-002 | canvas labels are readable in both themes |

## Team

Goals: edit one view together; discuss an element without breaking the model; accept or reject a proposal.

Scenarios: [UC-03](use-cases.md), [UC-04](use-cases.md).

| ID | Why it matters to this stakeholder |
|---|---|
| LW-FR-COL-001…005 | simultaneous editing and one's own undo |
| LW-FR-REV-001…006 | comment, diff, history, review of MCP proposals |
| LW-FR-EDT-003, LW-FR-EDT-009 | keyboard and a clear read-only mode |
| LW-FR-I18N-001 | UI in EN, RU and zh |
| LW-NFR-A11Y-001, LW-NFR-A11Y-003, LW-NFR-A11Y-004 | UI accessibility |
| LW-NFR-PERF-002, LW-NFR-PERF-003 | editing stays responsive |

## AI agent

Goals: read `.archjson`, propose a document that passes the schema, and not write it by itself. Work from the UI, through MCP and through the HTTP API.

Scenarios: [UC-05](use-cases.md).

| ID | Why it matters to this stakeholder |
|---|---|
| LW-FR-MDL-006, LW-FR-MDL-007 | a published contract and a validation command |
| LW-FR-AGT-001…014 | proposal, tool limits, MCP and API, canvas snapshot and act |
| LW-FR-ACC-008 | the agent is a separate principal kind |
| LW-FR-AUD-002 | the log shows both the agent and the person |
| LW-NFR-SEC-004 | model text does not become an instruction |

## Operations

Goals: bring the product up with one command on one's own machine; run the same image next to Keycloak, Apache APISIX, agentgateway and Open Policy Agent; see health, metrics, logs and traces; restore the data directory and upgrade the image without overwriting a file.

Scenarios: [UC-06](use-cases.md), [UC-07](use-cases.md), [UC-10](use-cases.md).

| ID | Why it matters to this stakeholder |
|---|---|
| LW-NFR-OPS-001…009 | start, configuration, health, OTLP, backup, upgrade |
| LW-FR-DAT-008 | files survive the session cache |
| LW-NFR-PERF-001, LW-NFR-PERF-004 | validation and rendering at the stated size |
| LW-NFR-TST-001…004 | requirements can be verified |
| LW-NFR-SEC-007 | the container process does not run as root |

## Cybersecurity

Goals: require no external sign-in locally; know who acts in the compose contour; decide access at one point; tell a person from an agent; not leak a secret; not let model text hijack the agent; build dependencies from the public registry.

Scenarios: [UC-07](use-cases.md), [UC-08](use-cases.md).

| ID | Why it matters to this stakeholder |
|---|---|
| LW-FR-ACC-001…009 | authentication and authorization ports |
| LW-FR-AUD-001…004 | action log |
| LW-NFR-SEC-001…008 | secrets, registry, SBOM, prompt injection, threat model |
| LW-FR-AGT-002, LW-FR-AGT-004 | the agent does not write by itself and does not reach the provider around the gateway |

## Data

Goals: the schema keeps references intact; a change can be found and rolled back; an element can be assessed and traced; a record can be handed to a catalog without embedding the catalog.

Scenarios: [UC-01](use-cases.md), [UC-09](use-cases.md), [UC-10](use-cases.md).

| ID | Why it matters to this stakeholder |
|---|---|
| LW-FR-MDL-002…005, LW-FR-MDL-008 | model shape and the property limit |
| LW-FR-META-004, LW-FR-META-005 | allowed type pairs and several catalogs |
| LW-FR-DAT-001…008 | round trip, history, quality, lineage, catalog, import |
| LW-NFR-OPS-007, LW-NFR-OPS-008 | backup and upgrade do not damage documents |
