# Glossary

The term is given as in its source. If a word of the naming standard means something else, this is stated here and in [open-questions.md](open-questions.md).

| Term | Definition |
|---|---|
| `.archjson` | The only model file. A JSON document accepted by the published schema. |
| element | A semantic node of the model: a stable identifier, a type from the catalog, a name. Carries no coordinates. |
| relation | A directed link between two elements. Its type comes from the catalog. |
| view | A presentation: which elements and relations are shown and how they are laid out. A diagram is a view, not a separate drawing. |
| baseline | The base state of the model before time layers. It can be edited directly. |
| time layer | An optional delta on top of the baseline: add, patch, remove, deprecate. Layers are applied in one order. |
| type catalog | The supplied list of element and relation types: short name, layer, label. Not specification text. |
| metamodel | The rules by which the catalog and the schema constrain the model: which types exist and which relations are allowed. |
| workspace | The file directory of one workplace: `.archjson` models, Markdown pages, views. |
| proposal | A proposed model change. It reaches the file and the canvas only after an action by a person with write access. |
| principal | An access subject: `human`, `agent` or `anonymous`. It has an identifier and a role. |
| AuthProvider | The authentication port. Adapters: `no-auth`, `oidc`, `proxy-headers`. |
| PolicyEngine | The authorization port. Adapters: `allow-all`, `opa`. |
| organization boundary | The data boundary of one organization: its own instance, its own storage, its own accounts. The product ADRs call the same thing a "contour". In the [naming standard](https://github.com/mess-systems/naming-standard/blob/main/07-deployment-and-tenants.md) the word contour means only `corp` or `product` and is not put into a resource name. This set uses organization boundary. |
| compose contour | A docker compose start example in which the application runs next to Keycloak, Apache APISIX, agentgateway and Open Policy Agent. Not a resource name. |
| agentgateway | The LLM and MCP gateway per [agentgateway.dev](https://agentgateway.dev/). In the compose contour only this traffic goes through it. |
| Open Policy Agent | The decision point. The application calls an adapter and does not embed the engine. Documentation: [openpolicyagent.org](https://www.openpolicyagent.org/). |
| MCP | Model Context Protocol, [modelcontextprotocol.io](https://modelcontextprotocol.io/). |
| Yjs | A CRDT library for collaborative editing, [github.com/yjs/yjs](https://github.com/yjs/yjs). The chosen COL implementation until a replacement meets the same criteria. |
| durable copy | The workspace files after a successful save. The collaborative session cache is restored from them and is not the source of truth. |
| lineage | The chain of elements along relations: from the selected element to those it depends on and to those that depend on it. |
| MoSCoW | Must, Should, Could, Won't. Package letters: M, S, C, W. |
| v0.1, v0.2, v1.0 | Delivery phases. v0.1 is the first version after the refactoring, not a file format number. |
