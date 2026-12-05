# Data: history, exchange, quality, lineage (DAT)

The model schema is the MDL area. This area covers what an organization does with an already accepted document: keeps its history, moves it, assesses it and links it to a catalog. A data catalog is not built into the application.

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-FR-DAT-001 | Loading an exported `.archjson` restores elements, relations, views and time layers. | The LW-FR-RND-005 round-trip test passes on a fixture with two views and one time layer. | Must | v0.1 |
| LW-FR-DAT-002 | Each successful save can be matched to a principal and a time. Rolling back to a selected save returns a document that passes the schema of this product version. | Two saves give two history entries. Rolling back to the first returns the element names of the first entry. | Must | v0.2 |
| LW-FR-DAT-003 | The quality report lists elements without a description and elements whose type is missing from the catalog. A broken reference does not appear in the report: LW-FR-MDL-003 rejects it. | A fixture with one element without a description gives that identifier in the report and a zero exit code. | Should | v0.2 |
| LW-FR-DAT-004 | For an element, the UI and a command show incoming and outgoing relations: identifier, type, the other end. | A chain of three elements in a fixture lists both steps from the middle one. | Should | v1.0 |
| LW-FR-DAT-005 | The first catalog adapter is OpenMetadata. It exports the element identifier, name, type and description and writes the external identifier back into `properties` without changing the element identifier. The OpenMetadata server is not part of the image. | A round-trip exchange on a fixture keeps the original element identifiers. The image contains no OpenMetadata server. | Should | v1.0 |
| LW-FR-DAT-006 | An element can store the key of an external dataset in `properties`. The lineage export includes this key next to the element identifier. | A fixture with a key returns it in the lineage JSON and does not create a relation by itself. | Could | v1.0 |
| LW-FR-DAT-007 | Docker compose import creates elements and relations that pass the schema, and does not overwrite the already open model on a parse error. | A valid compose example gives a document that `mess-arch` accepts. A truncated compose file leaves the previous document unchanged. | Must | v0.1 |
| LW-FR-DAT-008 | After a successful save, the workspace files are enough to open the same models and pages. The collaborative session cache can be deleted. | The test saves a model, deletes the cache directory, starts the process again and compares element identifiers. | Must | v0.1 |

The relation chain export of LW-FR-DAT-004 and LW-FR-DAT-006 is the product's own JSON. The first catalog the adapter talks to is [OpenMetadata](https://open-metadata.org/).
