# Architecture constraints

A constraint is mandatory for all phases, even if the covering requirement is in v0.2. The implementation does not embed an external product "until configuration exists".

| ID | Constraint | Covered by |
|---|---|---|
| C-1 | Code is AGPL-3.0-only. Documentation, ADRs and example models are CC BY 4.0. | product ADR-001 |
| C-2 | One model format: `.archjson`. No second shape, no reading of the old shape, no migration, no format version field. | LW-FR-MDL-001, LW-FR-MDL-009 |
| C-3 | The durable copy is the workspace files. The collaborative session cache is restored from the files. | LW-FR-DAT-008, LW-NFR-OPS-007 |
| C-4 | In the default mode one process serves the UI, the wiki, the model and collaborative editing. | LW-NFR-OPS-001 |
| C-5 | Authentication is the AuthProvider port. Adapters: `no-auth`, `oidc`, `proxy-headers`. No own password store. Keycloak is not part of the image. | LW-FR-ACC-001…003 |
| C-6 | Authorization is the PolicyEngine port. Adapters: `allow-all`, `opa`. Open Policy Agent is not part of the image. An `opa` adapter error results in a denial unless fail-open is explicitly enabled. | LW-FR-ACC-004…006 |
| C-7 | In the compose contour LLM and MCP traffic goes only to agentgateway. There is no default model provider address. | LW-FR-AGT-001, LW-FR-AGT-004 |
| C-8 | Keycloak, Apache APISIX, agentgateway and Open Policy Agent are connected through the environment. The application image does not contain them. | LW-NFR-OPS-002, LW-NFR-OPS-003 |
| C-9 | Process configuration is environment variables only ([12factor.net/config](https://12factor.net/config)). The `arch-*` packages do not read the environment. | LW-NFR-OPS-004 |
| C-10 | Collaborative editing is Yjs until a replacement passes the LW-FR-COL-001…005 criteria. | LW-FR-COL-001 |
| C-11 | By default the process sends no telemetry outside the organization boundary. The operator sets where OTLP goes. | LW-NFR-OPS-006 |
| C-12 | UI colors and typography are [mess-systems/brand](https://github.com/mess-systems/brand) tokens and derived semantic tokens. No own set of hexadecimal colors is introduced. | LW-FR-EDT-004 |
| C-13 | The public repository contains no secrets, internal network addresses, home paths or employer data. The lockfile uses only the public npm registry. | LW-NFR-SEC-001, LW-NFR-SEC-002 |
| C-14 | The agent, MCP and artifact ingestion propose a change (to models or `docs/`). A person with write access applies it. | LW-FR-AGT-002, LW-FR-AGT-005, LW-FR-AGT-012, LW-FR-REV-005, LW-FR-WIK-006, LW-FR-DAT-009 |

## Run modes

### Local

One command. `AUTH_MODE=no-auth`, `POLICY_MODE=allow-all`, the agent is off. No external processes. Data is a directory on disk.

```mermaid
flowchart LR
  Person["Person"] --> UI["Workspace UI"]
  UI --> App["linked-workspace process"]
  App --> Files["Workspace files"]
```

### Compose contour

The application and four external components are separate services. The browser enters through Apache APISIX. Accounts: Keycloak (OIDC). Decisions: Open Policy Agent. LLM and MCP: agentgateway. The application sees them through adapters and variables, not through built-in clients of these products.

Deployment resource names follow the standard. The product code is `linked-workspace`: namespace `linked-workspace-<env>`, image `<registry>/linked-workspace/linked-workspace:<tag>`. The standard domain is `gov`, the capability is `archrepo`. `service.name` is `linked-workspace`. Labels: `mess.systems/product` = `linked-workspace`, `mess.systems/owner` = `team-architecture`, `mess.systems/env` = the environment code. `team-architecture` is a neutral name, not a real access group. The acceptance criteria contain no address, IP or secret path. Environment codes: `dev`, `tst`, `stg`, `prd`, plus `sbx` for the product sandbox. The owner is a group, not a person.

```mermaid
flowchart LR
  Browser["Browser"] --> APISIX["Apache APISIX"]
  APISIX --> App["linked-workspace process"]
  APISIX -.->|"OIDC"| Keycloak["Keycloak"]
  App -->|"oidc or proxy-headers"| Keycloak
  App -->|"policy adapter"| OPA["Open Policy Agent"]
  App -->|"LLM and MCP"| AGW["agentgateway"]
  AGW --> Model["Model provider"]
  App --> Files["Workspace files"]
```

The operator chooses `oidc` or `proxy-headers`. Both adapters are part of the product. Apache APISIX does not replace the PolicyEngine: the gateway authenticates at the entrance, and the policy adapter decides about actions on the model.
