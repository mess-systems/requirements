# Model and format (MDL)

The only file contract is the published `.archjson` schema. The words "v1", "v2" and "migration" are not used in the product.

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-FR-MDL-001 | A model file has the extension `.archjson` and is a JSON document of a single schema. A document of any other shape is rejected. | Replacing the keys with a flat list of nodes without elements and views gives an error with the field path. No second file parser exists in the distribution. | Must | v0.1 |
| LW-FR-MDL-002 | Elements and relations carry no coordinates or sizes. Coordinates, sizes and styling live only in the view. | The schema rejects `x` or `y` inside an element. A view without coordinates for a shown element is not accepted. | Must | v0.1 |
| LW-FR-MDL-003 | References are intact in the composed state: baseline plus the selected time layers. `relation.source`, `relation.target`, a view node and a view edge refer to existing identifiers. | A fixture with a dangling relation end fails validation, and the message names the identifier. | Must | v0.1 |
| LW-FR-MDL-004 | An identifier is unique among elements, among relations and among views of one document. | A duplicate element identifier is rejected. | Must | v0.1 |
| LW-FR-MDL-005 | A time layer is an optional delta: `add`, `patch`, `remove` or `deprecate`. Applying the same layers in the same order gives the same composed graph. | Two runs of the composer on one fixture give identical sets of identifiers and identical names. | Must | v0.1 |
| LW-FR-MDL-006 | The contract for people and for LLMs is published next to the product: a JSON Schema with an absolute revision URI, a list of forbidden shapes, and a minimal example with one element and one view. The example contains `$schema` with this URI. | The example passes validation without manual edits. A document that violates an item of the list fails. The example's `$schema` value matches the URI of the published schema. | Must | v0.1 |
| LW-FR-MDL-007 | The `mess-arch` command validates a file and returns a non-zero exit code if the schema check fails. | A call on a valid fixture exits with zero. A call on the LW-FR-MDL-003 fixture exits non-zero and prints the error path. | Must | v0.1 |
| LW-FR-MDL-008 | `properties` on an element and a relation is a map of non-empty string keys to string values, with at most 100 keys. | A 101st key and an empty key are rejected. | Should | v0.2 |
| LW-FR-MDL-009 | A document has no format version field. The schema revision is declared by the `$schema` value: the absolute URI of the published schema of that revision. A document with a different URI is rejected and not rewritten. The distribution has no "if old shape" branch and no migration program. | A search of the distribution tree finds no reader of the old shape and no required `version` field. A fixture with a different `$schema` fails validation, and the file bytes stay unchanged. | Must | v0.1 |
