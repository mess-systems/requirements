# Rendering and export (RND)

The canvas, browserless PNG and SVG are drawn by one pipeline. Export does not create a second model format.

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-FR-RND-001 | Canvas, PNG and SVG call one layout and shape pipeline. | A test compares the shape sets of the canvas and SVG for one fixture: the same node and edge identifiers. | Must | v0.1 |
| LW-FR-RND-002 | The active view is exported to PNG and to SVG. | Both files are non-empty. PNG is built without a browser by a command in the distribution. | Must | v0.1 |
| LW-FR-RND-003 | Markdown export has two explicit items: the active view and all views. The button has no hidden modifier. | The menu contains both items. The "all views" file contains the name of every view in the fixture. | Must | v0.1 |
| LW-FR-RND-004 | The active view is exported to Mermaid. Type labels in the export legend are in English; element names stay as in the model. | The result contains a relation identifier and an element name. The block is parsed by the Mermaid parser without a syntax error. | Must | v0.1 |
| LW-FR-RND-005 | Exporting `.archjson` and loading it again preserves the set of elements, relations and views, their identifiers and names. | A round-trip test on a fixture with a time layer compares the composed graph before and after. | Must | v0.1 |
| LW-FR-RND-006 | PNG and SVG can be captured in the Light theme and in the Dark theme. Light remains the default. | Two PNGs of one fixture differ in background color, and both read as images. | Should | v0.2 |
| LW-FR-RND-007 | A wiki page can embed a view: the embed syntax draws the view on the page, not only a link to open the model. | A page with an embed contains a node shape of that view in the preview. | Should | v0.2 |
