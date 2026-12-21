---
tags: [data, documentation, mlops]
status: complete
---

# Dataset Documentation and Versioning

## Documentation
- **Datasheets for datasets** (Gebru et al. 2021): motivation, composition (instances, labels, splits, sensitive attributes), collection process (who, how, consent, sampling), preprocessing/cleaning, uses and non-uses, distribution, maintenance. **Data statements** (NLP), **dataset nutrition labels**, **model cards** for models (Mitchell et al. 2019).
- Record: provenance and licenses, annotation protocol and agreement ([[Label Noise and Annotation Quality]]), known biases and limitations ([[Data Collection and Sampling Bias]]), intended uses, splits and their construction ([[Train Validation Test Splits]]), privacy/PII handling, ethical review.
- Documentation enables detection of mismatches between data and use, accountability, and reproducibility.

## Versioning and lineage
Treat data like code: immutable, content-addressed snapshots (DVC, lakeFS, Delta/Iceberg tables with time travel), with checksums; version raw data, processed data, features, splits and labels; log **lineage** (which sources, transformations, code versions and parameters produced each artifact); tie each trained model to dataset and code versions ([[Reproducibility and Seed Variance]]).

## Quality gates
Schema validation, range and null checks, distribution checks versus a reference, uniqueness/duplicate checks ([[Duplicate and Near-Duplicate Detection]]), label audits; data contracts between producers and consumers; automated tests in pipelines; monitoring in production ([[Production Degradation]], [[Distribution Shift Detection]]).

## Practices
Stable identifiers for examples; frozen test sets with controlled access ([[Benchmark Design and Test Set Reuse]]); change logs when labels are corrected; privacy governance (access control, retention, deletion/right to be forgotten); license compliance; document synthetic components ([[Synthetic Data]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Cannot reproduce past results | Unversioned data/features | Snapshot and lineage |
| Silent label changes alter metrics | No change tracking | Versioned labels |
| Misuse of dataset | Missing documentation | Datasheet |

## Links
Related: [[Data Leakage]], [[Model Performance Diagnosis Flowchart]].
