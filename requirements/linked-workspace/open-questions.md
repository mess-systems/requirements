# Open questions

Decision date: 2026-11-29. All questions below are resolved. The answers do not use people's names.

| ID | Status | Answer |
|---|---|---|
| Q-1 | resolved, 2026-11-29 | The product code in resource names is `linked-workspace`. The code `arch` is not used. The namespace has the form `linked-workspace-<env>`, and the label `mess.systems/product` equals `linked-workspace`. |
| Q-2 | resolved, 2026-11-29 | The naming standard domain is `gov`, the capability is `archrepo`. `service.name` equals `linked-workspace`. |
| Q-3 | resolved, 2026-11-29 | The `LW-FR-<area>-NNN` identifiers stay while the set is kept as tables. After v0.1 is fixed, the rows move into template files. The former identifier is written to `source`, because the package schema cannot fit the area into a file identifier. |
| Q-4 | resolved, 2026-11-29 | The `narrative_sets` exception stays temporarily. After v0.1 is fixed it is removed together with moving the rows. The task is recorded in [LW-NFR-TST-005](non-functional/tst.md) and in the "After v0.1 is fixed" section of [README.md](README.md). |
| Q-5 | resolved, 2026-11-29 | The language code of the Chinese UI is `zh-CN`. |
| Q-6 | resolved, 2026-11-29 | The v0.1 scope is accepted. The wiki (area WIK) and the data quality report (LW-FR-DAT-003) moved to v0.2. |
| Q-7 | resolved, 2026-11-29 | The first data catalog adapter is OpenMetadata. The OpenMetadata server is not part of the image. |
| Q-8 | resolved, 2026-11-29 | An incompatible schema is declared through `$schema` with the schema version URI. The document has no format version field. Reflected in LW-FR-MDL-006 and LW-FR-MDL-009. |
| Q-9 | resolved, 2026-11-29 | The runtime is a choice of the refactoring plan, not a requirement. Acceptance is not tied to it. |
| Q-10 | resolved, 2026-11-29 | In v0.1 there is one instance per organization boundary. No built-in multi-tenancy. |
| Q-11 | resolved, 2026-11-29 | Comments are stored in a separate workspace file next to the model and are versioned in git. They are not part of `.archjson`. |
| Q-12 | resolved, 2026-11-29 | The licence list for CI is approved by the maintainer. The list contains no person's name. |
| Q-13 | resolved, 2026-11-29 | A separate `adoption.yaml` for linked-workspace is not needed. The `adoption.yaml` file in the repository root still refers to the fictional product x. |
| Q-14 | resolved, 2026-11-29 | The value of the `mess.systems/owner` label is `team-architecture`. This is a neutral name, not a real access group. |
