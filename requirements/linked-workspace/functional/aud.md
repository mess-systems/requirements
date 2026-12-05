# Audit (AUD)

The log answers who performed an action. The text of a model request is not part of it: see LW-NFR-SEC-001 and the restriction on request data below.

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-FR-AUD-001 | An audit log entry contains the principal kind and identifier, the action, the object identifier, the time, the result `allow` or `deny`, and the source `ui`, `api`, `mcp` or `agent`. The entry contains neither the text of a model request nor a secret value. | A denied write adds a `deny` line. An allowed save adds an `allow` line. A search of the log file does not find a model request body. | Must | v0.2 |
| LW-FR-AUD-002 | Applying a proposal records two subject references: who proposed it (a person or an agent) and which `human` applied it. | The apply line contains both identifiers. An agent denial line does not contain the identifier of an applying person. | Must | v0.2 |
| LW-FR-AUD-003 | The log can be exported for a closed time interval. The retention period is a deployment parameter. The default is 365 days, as in the typical requirement T-GOV-001, and it changes without code edits. | An export for one day contains only that day's lines. A parameter of 1 day leaves no line older than one day in the active log after the cleanup job. | Should | v1.0 |
| LW-FR-AUD-004 | The application process appends to the log and does not rewrite a line already written. | Re-reading a line after a second event returns the same bytes of the first line. | Should | v1.0 |
