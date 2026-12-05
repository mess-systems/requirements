# Agent, MCP and API (AGT)

The agent talks to any API compatible with OpenAI Chat Completions. In the compose contour this address points to [agentgateway](https://agentgateway.dev/). The document contract is LW-FR-MDL-006. The external tool protocol is the [Model Context Protocol](https://modelcontextprotocol.io/).

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-FR-AGT-001 | The agent is off until the API address, key and model identifier are set. Without them the UI, wiki and canvas work. There is no default provider or address. | Starting without the three variables makes no outgoing call. The `arch-*` package tree contains no provider address literal. | Must | v0.1 |
| LW-FR-AGT-002 | The agent's result is a proposal. The agent does not write `.archjson` and does not change the canvas. | A run on a fixture leaves the file unchanged until a person acts. The apply button calls the LW-FR-REV-002 path. | Must | v0.1 |
| LW-FR-AGT-003 | A proposal is shown to a person only if the document passes the schema. | A model response with a broken reference does not reach the proposal list. The person sees the validation error. | Must | v0.1 |
| LW-FR-AGT-004 | In the compose contour, the API address variable points to agentgateway. The application contains no separate model provider client. | The compose example sets the agent address to the agentgateway service name. The agent package accepts the address only as a parameter. | Must | v0.2 |
| LW-FR-AGT-005 | The MCP server reads the model and validates the document. An MCP write operation creates a proposal and does not change the file. | `tools/list` contains read and validate. A write call leaves the file unchanged and returns a proposal identifier. | Must | v0.2 |
| LW-FR-AGT-006 | The HTTP API reads models and pages and accepts proposals. Each operation goes through the same AuthProvider and PolicyEngine as the UI. | A write without permission gets the same denial as a write from the canvas. The denial body contains no other model. | Must | v0.2 |
| LW-FR-AGT-007 | Agent tools read and write only inside the workspace directory passed at startup. The LW-FR-MDL-006 contract is part of the system instructions. | A tool call with a path outside the directory returns a denial and does not create a file. | Must | v0.1 |
| LW-FR-AGT-008 | A model request includes the current workspace and only the fragment needed for the request: the active view, the selected identifiers and their relations. | A request with one selected element does not contain the documentation of the other elements of the fixture. | Should | v0.2 |
| LW-FR-AGT-009 | The distribution includes a set of reference requests and expected deltas. An organization runs it against its own model. | The run command prints how many references matched by delta identifiers. The set makes no network call if the API address is not set. | Could | v1.0 |
