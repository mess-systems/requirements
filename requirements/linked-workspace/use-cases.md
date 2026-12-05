# Use cases

A step that is not in the listed requirements is not a requirement. People's names are not used: roles come from [stakeholders.md](stakeholders.md).

## UC-01. An architect describes the baseline and a time layer

Related: LW-FR-MDL-001…005, LW-FR-MDL-009, LW-FR-META-001…003, LW-FR-EDT-001, LW-FR-EDT-005, LW-FR-EDT-008.

1. The architect opens the workspace locally (UC-06).
2. Creates an element and a relation on the baseline. Coordinates are written to the view, not to the element.
3. Adds a time layer and renames an element in it. The baseline does not change. The composed graph on this layer shows the new name.
4. Saves the file. `mess-arch` accepts the document. The document has no format version field.

## UC-02. An architect publishes a view

Related: LW-FR-RND-002…005, LW-FR-RND-007, LW-FR-WIK-001, LW-FR-WIK-002.

1. The architect exports the active view to PNG, SVG, Markdown and Mermaid through separate menu items.
2. Exports `.archjson`. Loading this file again gives the same elements, relations and views.
3. On a wiki page, adds a link to a page, a link to an element and a view embed.
4. A reader of the page follows the element link and sees it selected on the canvas.

## UC-03. Two people edit one view

Related: LW-FR-COL-001…005, LW-FR-EDT-005.

1. Two participants open one view.
2. Each sees the other's presence: name and cursor or selection.
3. They change different elements. Both changes are kept.
4. Undo by the first removes only their own step and not the step of the second.

## UC-04. Reviewing a proposal

Related: LW-FR-REV-001…004, LW-FR-AGT-002, LW-FR-AGT-003, LW-FR-AUD-002.

1. An author or the agent submits a proposal. A document that does not pass the schema is not offered for application.
2. The reviewer sees the diff and a comment attached to an element, relation or view.
3. The reviewer applies the proposal with a separate action or rejects it. The model changes only on application.
4. The audit log has both the subject who proposed and the person who applied.

## UC-05. The agent reads the model and proposes an edit

Related: LW-FR-AGT-001…014, LW-FR-ACC-009, LW-FR-REV-005, LW-FR-MDL-006, LW-NFR-SEC-004, LW-FR-ACC-008.

1. Without an API address, key and model identifier the agent is off; the rest of the product works.
2. Through MCP or the HTTP API the agent reads the current workspace to the extent of the request.
3. Model field text reaches the model request as data, in a separate block.
4. The agent returns a proposal. MCP and the API do not write the file or the canvas by themselves.
5. In the compose contour the model call goes to agentgateway.

## UC-06. Local start

Related: LW-NFR-OPS-001, LW-NFR-OPS-004, LW-NFR-OPS-005, LW-FR-ACC-001, LW-FR-ACC-004, LW-FR-DAT-008.

1. The operator runs one documented command. No external services are needed.
2. `AUTH_MODE` defaults to `no-auth`, `POLICY_MODE` defaults to `allow-all`.
3. `GET /health` returns 200. `GET /ready` returns 200 after the data directory is open.
4. After a save, deleting the session cache and starting again shows the same files.

## UC-07. Start in the compose contour

Related: LW-NFR-OPS-002, LW-NFR-OPS-003, LW-FR-ACC-002, LW-FR-ACC-003, LW-FR-ACC-005, LW-FR-ACC-006, LW-FR-AGT-004, LW-NFR-OPS-006.

1. The application image does not contain Keycloak, Apache APISIX, agentgateway or Open Policy Agent.
2. The docker compose example brings them up as separate services. The application gets their addresses from the environment.
3. The browser goes to Apache APISIX. The application accepts either a verified JWT (`oidc`) or principal headers (`proxy-headers`) if this is explicitly enabled.
4. Model writes through REST, WebSocket, the agent and MCP ask the same policy point. An Open Policy Agent error results in a denial unless fail-open is explicitly enabled.
5. Metrics, logs and traces go out over OpenTelemetry (OTLP).

## UC-08. Write denial and the log

Related: LW-FR-ACC-005, LW-FR-ACC-006, LW-FR-AUD-001, LW-NFR-SEC-001, LW-NFR-SEC-005.

1. The policy forbids anonymous writes to the baseline.
2. The write request is denied. The file does not change.
3. The log contains the subject, action, object, time, result and source (`ui`, `api`, `mcp` or `agent`). The log contains no model request text.
4. No secret value appears in the log or in the API response.

## UC-09. Quality, lineage and catalog

Related: LW-FR-DAT-003…006.

1. A data steward opens the report: elements without a description, relations with a broken end (the schema already rejects those), elements without a catalog type.
2. For a selected element, sees the chain of incoming and outgoing relations.
3. Exports catalog records: identifier, name, type, description. The external catalog identifier comes back in `properties` and does not replace the element identifier.
4. The catalog product is not built into the application. The first export is a JSON file of a published shape.

## UC-10. Backup and upgrade

Related: LW-NFR-OPS-007, LW-NFR-OPS-008, LW-FR-DAT-002, LW-NFR-SEC-007.

1. The operator copies the data directory and brings it up on an empty `DATA_DIR`. The models and pages are the same, and the documents pass the schema.
2. The image of the new version does not run as root.
3. A file that the new version's schema does not accept is not rewritten. `/ready` reports the error and leaves the file in place.
4. Rolling back to a previous save restores a document that the schema of that version accepts.
