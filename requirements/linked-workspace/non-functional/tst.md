# Testability (TST)

Code coverage is tracked in [coverage.md](../coverage.md) until the set moves to template files (LW-NFR-TST-005).

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-NFR-TST-001 | Every Must of phase v0.1 has an automated check in CI or an explicit manual step in [v0.1-scope.md](../v0.1-scope.md). | The v0.1 table contains no Must without a reference to a test or a manual step. | Must | v0.1 |
| LW-NFR-TST-002 | The repository has fixtures: a minimal document, a document with a broken reference, a document of a foreign shape. | The three fixtures are in the tree. The first passes validation, the other two fail. | Must | v0.1 |
| LW-NFR-TST-003 | The `/health` and `/ready` routes, model read, model write and policy denial are covered by a test on a temporary port and a temporary directory. | The test does not use a shared machine port and deletes the directory afterwards. A policy denial does not change the file. | Must | v0.2 |
| LW-NFR-TST-004 | After the move to the package template format, a test refers to a requirement with the OpenFastTrace marker `req~<ID>~1`. | Until LW-NFR-TST-005 is done, the marker is not required. After the move, the trace check finds a marker for every Must of v0.1. | Should | v1.0 |
| LW-NFR-TST-005 | After the v0.1 scope is fixed, the rows of this set move into package template files, one requirement per file. The former `LW-*` identifier is written to `source`. The `requirements/linked-workspace` directory is removed from `narrative_sets`. | `reqs.config.yaml` has no such directory in `narrative_sets`. `make check` passes on the template files. Every moved row has its former identifier in `source`. | Must | v0.2 |
| LW-NFR-TST-006 | Image baselines (PNG goldens and browser screenshots) are produced only with the fonts of the repository, never with fonts installed on the machine. Repository fonts are registered under private font-family aliases so a system-installed font cannot shadow them. One fixture gives the same image on a developer machine and in CI. | The CI workflow has no step that installs system fonts. A test renders the PNG fixture twice, with and without the system font directory visible, and the images are identical within the golden tolerance. The renderer uses private font-family aliases for the repository fonts. | Should | v0.2 |
