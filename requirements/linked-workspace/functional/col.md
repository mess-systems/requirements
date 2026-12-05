# Collaborative editing (COL)

This area is implemented with [Yjs](https://github.com/yjs/yjs): CRDT, presence, local undo, a separate read projection. A replacement is allowed if it passes all criteria on this page and constraint C-10. Changing the library does not change the `.archjson` file.

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-FR-COL-001 | Two participants with write access edit one view in one session. The converged session state matches what is then written to `.archjson`. | Two-client test: each creates its own element. After synchronization both documents contain both identifiers. | Must | v0.1 |
| LW-FR-COL-002 | A participant sees the other participant's display name and their cursor or selection on the canvas. | In a local session, the second client appears in the presence list within 2 seconds after joining. | Must | v0.1 |
| LW-FR-COL-003 | Undo removes only the steps of the participant who invoked it. | In a two-client test, undo by the first client keeps the element created by the second. | Must | v0.1 |
| LW-FR-COL-004 | The server decides about writes. A client without write access receives a read-only projection and does not change the document on the server. | A write message from a client without access does not change the server snapshot. The projection does not contain an element that the policy has hidden. | Must | v0.2 |
| LW-FR-COL-005 | Simultaneous edits of different elements lose neither of them. | Two clients rename different elements in the same tick. The result contains both new names. | Must | v0.1 |
