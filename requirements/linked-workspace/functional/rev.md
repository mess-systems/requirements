# Comments and review (REV)

A comment does not change elements and relations. A proposal changes them only after a separate action by a person.

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-FR-REV-001 | A comment is attached to an element, relation or view and lives in a separate workspace file next to the model. The file is versioned in git. Author, text and time are stored. Deleting a comment does not change the model. | A comment on an element is visible after reload. The comments file shows up in the git status of the workspace directory. The `.archjson` file matches the pre-comment copy in elements and relations. | Must | v0.2 |
| LW-FR-REV-002 | A proposal shows a diff of the model. Applying it is a separate action by a principal of kind `human` with write access. Until it is applied, the file and the canvas do not change. | A rejected proposal leaves the same canonical document. An applied proposal gives a document that passes the schema. | Must | v0.1 |
| LW-FR-REV-003 | A change set has the state `open`, `accepted` or `rejected`. If the policy requires a second person, the author of the set cannot move it to `accepted`. | The author without a second person gets a denial. The denial is recorded in the audit log. | Should | v1.0 |
| LW-FR-REV-004 | Save history is visible in the UI: who, when, which identifiers were affected. The source is git of the workspace directory or a log with the same fields. | After two saves the list shows two entries. Selecting an earlier entry restores a document that passes the schema. | Should | v0.2 |
