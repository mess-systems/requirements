# Editor and layout (EDT)

The UI is a browser. Each action lives in one place. UI text in v0.1 may be in English; three languages are required by LW-FR-I18N-001.

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-FR-EDT-001 | An architect creates, changes and deletes elements and relations on the baseline. An edit on a time layer writes a delta and does not change the baseline. | On the baseline, a new element is visible after reload. On a layer, a rename does not change the name in the composed baseline graph. | Must | v0.1 |
| LW-FR-EDT-002 | Layout: a top bar (workspace, model, view, save state, Import, a single Export menu, Agent, theme, identity), one toolbar, a side panel for pages and models, the canvas, one right dock, and a status bar. No action has a second button. | The markup of one screen has no two controls that call the same handler. Export opens a menu with separate items, not a set of buttons on the bar. | Must | v0.1 |
| LW-FR-EDT-003 | Keyboard shortcuts are collected in one registry. Help opens with the `?` key and from the menu. A shortcut from the table below runs when focus is not in an input field. | Registry autotest: every row of the table is bound to an action. Pressing `?` shows the same rows. | Must | v0.1 |
| LW-FR-EDT-004 | Themes System, Light and Dark. System follows `prefers-color-scheme`. Colors and sizes come from the [mess-systems/brand](https://github.com/mess-systems/brand) tokens and from semantic tokens that reference them. One screen has at most one element in the signal color. | Switching the theme changes the canvas without reload. The build check fails if the token copy has drifted from brand. The build check fails on a hexadecimal color outside the token file and on a second signal element on one screen. | Must | v0.1 |
| LW-FR-EDT-005 | The canvas supports selection, moving, resizing, connecting, copying and undoing one's own step. | Moving a node changes its coordinates in the view. Undo restores the previous coordinates of that step. | Must | v0.1 |
| LW-FR-EDT-006 | The element and relation inspector edits name, description, documentation, type, labels and properties. | A name change in the inspector is visible on the canvas and in the saved element. The inspector does not save a type outside the catalog. | Should | v0.2 |
| LW-FR-EDT-007 | The layout command arranges the nodes of the active view and writes the new coordinates to the view. | After layout, the coordinates in the file differ from the original ones and the document passes the schema. | Should | v0.2 |
| LW-FR-EDT-008 | A view has a grid, snap to grid, zoom, fit to screen and a minimap. | Turning grid and snapping on persists for the session. Fit keeps all view nodes inside the visible area. | Must | v0.1 |
| LW-FR-EDT-009 | In read-only mode all write actions are unavailable, and each one shows why. The status bar names the mode. | The create-element button does not perform a write. It has an accessible name and a reason text. | Must | v0.2 |

## Keyboard

The primary modifier is Ctrl on Linux and Windows and Command on macOS. The table writes it as Ctrl.

| Keys | Action |
|---|---|
| Ctrl+Z, Ctrl+Shift+Z, Ctrl+Y | undo and redo one's own step |
| Ctrl+C, Ctrl+V, Ctrl+D | copy, paste, duplicate |
| Ctrl+G, Ctrl+Shift+G | group and ungroup |
| Ctrl+S | save the model or page of the current canvas |
| Delete, Backspace | delete the selection |
| Escape | cancel the mode or clear the selection |
| Space (hold) | pan the canvas |
| Alt (hold) | temporarily disable snapping |
| V, C | selection tool and connection tool |
| N | new element menu |
| G, M, L, A | grid, minimap, library, agent |
| F | fit the view |
| +, −, 0 | zoom in, zoom out, reset |
| ? | shortcut help |
| Ctrl+E | export menu |
| LW-FR-EDT-010 | Import and export have HTTP entry points that mirror the editor actions: import of an `.archjson` document and export of the model as `.archjson`, Markdown or PNG. They use the same validation and write path as the editor. | An HTTP export as `.archjson` passes the schema. An HTTP import goes through the LW-FR-AGT-015 path and is visible in an open tab. | Should | v0.2 |
