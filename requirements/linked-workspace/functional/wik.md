# Wiki (WIK)

Pages live in the same workspace as the models.

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-FR-WIK-001 | A page is a Markdown file in the workspace directory. Creating, editing and deleting a page is available in the side panel. | A new page is visible after a process restart. Deleting removes the file from the directory. | Must | v0.2 |
| LW-FR-WIK-002 | Page text accepts a link to another page and a link to an element. Following an element link opens the model and selects that element. | The `[[Page]]` fixture opens the page. The `[[el:id]]` fixture selects element `id` on the canvas. An unknown identifier shows a message and does not change the model. | Must | v0.2 |
| LW-FR-WIK-003 | A page has an edit mode and a preview mode. The preview shows headings, lists, links and view embeds. | Switching modes does not lose unsaved text. Previewing a link does not execute markup as page code. | Must | v0.2 |
| LW-FR-WIK-004 | Workspace search finds a page by title and an element by name. | A query with an element name from the fixture returns that identifier. An empty directory shows an empty result, not an error. | Should | v0.2 |
