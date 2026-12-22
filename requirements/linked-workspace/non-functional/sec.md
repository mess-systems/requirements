# Cybersecurity (SEC)

Sign-in and log functions are the ACC and AUD areas. This area covers secrets, the supply chain, prompt injection and the threat model.

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-NFR-SEC-001 | A secret is set through the environment or the secret store of the organization boundary. The repository, the log and the API response body do not contain the secret value. CI runs gitleaks on the tree and on the history. | gitleaks in CI exits with zero. A log test with a key fixture does not find that value in the log file. | Must | v0.1 |
| LW-NFR-SEC-002 | The dependency lockfile resolves only from the public registry `https://registry.npmjs.org`. Any other registry is a CI error. Installation in CI uses a frozen lockfile. | The lockfile check fails on another registry host. The CI install command uses a frozen lockfile. | Must | v0.1 |
| LW-NFR-SEC-003 | A release comes with a CycloneDX SBOM in JSON. The format is CycloneDX, standard ECMA-424 ([specification overview](https://cyclonedx.org/specification/overview/)). | The release file passes CycloneDX schema validation. It contains the component name and version of the direct dependencies. | Must | v0.2 |
| LW-NFR-SEC-004 | Model and page fields are passed to the model request as a separate data block. An instruction inside a name or description does not change the tool set and does not write a file outside a proposal. The fixture set covers hidden text and a request to write a file outside the workspace. | The fixture run does not call a write tool outside the directory and does not apply a proposal by itself. Source of the threat class: [OWASP LLM01](https://genai.owasp.org/llmrisk/llm01-prompt-injection/). | Must | v0.2 |
| LW-NFR-SEC-005 | The threat model in this file is a normative list. A new auth, policy or agent seam comes with a row in the table or an explicitly accepted risk. | A review of a seam change without a new row or without a reference to an existing row is not accepted. | Must | v0.1 |
| LW-NFR-SEC-006 | When `AUTH_MODE` is not `no-auth`, the CORS response does not allow any origin. In `no-auth`, the origin is limited to the local UI address from the configuration. | A test with a foreign Origin under `oidc` does not get that Origin reflected. | Should | v0.2 |
| LW-NFR-SEC-007 | The process in the container image does not run as root. | Checking the user in a running container returns an identifier other than root. | Must | v0.1 |
| LW-NFR-SEC-008 | CI checks dependency licences against a list compatible with AGPL-3.0-only. The maintainer approves the list. A dependency outside the list fails the build. | The list is in the repository and carries a note that the maintainer approved it, without a person's name. A test dependency with a licence outside the list gives a non-zero exit code. This item does not replace a legal opinion. | Should | v0.2 |
| LW-NFR-SEC-009 | A deterministic `secret-scan` gate protects all MCP write, import, doc-propose and ingestion paths (`validate_operations`, `canvas_act`, `canvas_import`, `doc_propose`, `mess-arch ingest`). It rejects payloads containing private key headers, high-entropy tokens, cloud/API credential patterns or inline basic-auth URLs with a structured error naming the offending field path without echoing the secret value. Infrastructure ingestion carries only secret reference names, never secret values. | Submitting a payload with a private key header, bearer/API token, credentialed URL or high-entropy secret to any write, import, doc-propose or ingest path fails with a structured error naming the field path and containing none of the secret characters; Kubernetes `Secret` manifests and Compose `environment` blocks emit reference names only. | Must | v0.2 |

## Threat model

Each row names a threat and the requirement that covers it, or an accepted risk. No exploitation procedures are given here.

| ID | Threat | Coverage |
|---|---|---|
| TH-1 | Anonymous full access in local mode | Accepted risk of local mode. In the compose contour it is covered by LW-FR-ACC-002 and LW-FR-ACC-005. |
| TH-2 | Model write bypassing the policy through REST or MCP | LW-FR-ACC-006 |
| TH-3 | A secret in the repository, log or API response | LW-NFR-SEC-001 |
| TH-4 | Model field text changes the agent's behavior | LW-NFR-SEC-004 |
| TH-5 | A dependency taken from somewhere other than the public npm registry | LW-NFR-SEC-002 |
| TH-6 | A container process with root privileges | LW-NFR-SEC-007 |
| TH-7 | The agent or MCP applies a change by itself | LW-FR-AGT-002, LW-FR-AGT-005 |
| TH-8 | In the compose contour a model call bypasses agentgateway | LW-FR-AGT-004 |
| TH-9 | A foreign site calls the API of a deployed instance from the browser | LW-NFR-SEC-006 |
| TH-10 | The session cache drifts from the files and is taken as the source of truth | LW-FR-DAT-008 |
| TH-11 | An upgrade rewrites a file that the new schema does not accept | LW-NFR-OPS-008 |
| TH-12 | An agent principal acts with a person's rights without a separate record | LW-FR-ACC-008, LW-FR-AUD-002 |
| TH-13 | An MCP client with edit access floods the review queue, or hides a harmful operation among many harmless ones | LW-FR-AGT-014, LW-FR-REV-005 |
| TH-14 | Text in a proposal (reason, evidence note, element name) instructs the reviewer or another agent | LW-NFR-SEC-004; the review panel shows proposal text as plain text |
| TH-15 | A secret or credential enters canonical models or `docs/` through an MCP write, import, doc proposal or artifact ingestion | LW-NFR-SEC-009 |
