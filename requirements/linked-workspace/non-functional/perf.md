# Performance and scale (PERF)

Thresholds are measured on the machine class that runs the product CI (a hosted Linux runner), without external network. The numbers apply to the repository fixtures, not to an arbitrary customer model.

| ID | Requirement | Acceptance | MoSCoW | Phase |
|---|---|---|---|---|
| LW-NFR-PERF-001 | Validating a document with 2,000 elements and 4,000 relations finishes in at most 2 seconds. | A fixture of this size is validated in CI. The time is printed. A run longer than 2 seconds fails. | Must | v0.2 |
| LW-NFR-PERF-002 | Moving one node on a view of 500 nodes fits into a 50 millisecond frame in 9 out of 10 measurements. | A scenario without browser network moves one node and records the durations. The ninth result in ascending order is at most 50 milliseconds. | Must | v0.2 |
| LW-NFR-PERF-003 | In a local session of 5 clients, an edit of one element in a document of 500 elements is visible to the others within 1 second. | A five-client setup measures the time from the write until the new name appears at the fourth client. The threshold is 1 second. | Should | v1.0 |
| LW-NFR-PERF-004 | A PNG of a view with 200 nodes is built without a browser in at most 5 seconds. | The fixture render command in CI finishes in at most 5 seconds and writes a non-empty file. | Should | v1.0 |
