# Metamodel and type catalog (META)

The catalog is data that the organization supplies. The core contains no ArchiMate specification text. The name "ArchiMate" is allowed only as an adjective for the style of an example. The trademark belongs to The Open Group: [ArchiMate overview](https://www.opengroup.org/archimate-forum/archimate-overview).

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-FR-META-001 | The type catalog is a document with collections of elements and relations. A type has a short name, a layer and a label. The example in the repository lists names and layers and contains no specification text. | The example has no excerpts from the specification. A type from the example has a name, a layer and a label. | Must | v0.1 |
| LW-FR-META-002 | An element or relation type outside the active catalog is rejected by validation. | A fixture with the type `NOT_A_TYPE` fails, and the message names the `type` field. | Must | v0.1 |
| LW-FR-META-003 | The catalog file is the source of the list of types. A build in which the table in code differs from the file is not released. Replacing the file changes the allowed types without editing the validator message texts. | The test comparing the file and the table fails on a mismatch. After replacing the file with a one-type catalog, validation accepts that type and rejects the previous one. | Must | v0.1 |
| LW-FR-META-004 | The catalog can restrict which relation types are allowed between which element types. A pair outside the rule is rejected. | The rule "this relation only between two named types" rejects a third type at an end. A catalog without rules accepts any pair of known types. | Should | v0.2 |
| LW-FR-META-005 | One workspace can contain several catalogs. A model refers to one catalog explicitly. | Two models in one workspace are each validated against their own catalog. A model without a catalog reference is not released if there is more than one catalog. | Could | v1.0 |
