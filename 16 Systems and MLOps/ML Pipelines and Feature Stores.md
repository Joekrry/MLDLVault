---
tags: [mlops, pipelines, features]
status: complete
---

# ML Pipelines and Feature Stores

## Pipelines
Automate the workflow: data ingestion → validation → feature computation → training → evaluation → registration → deployment, as a directed acyclic graph of idempotent, versioned steps (Airflow, Kubeflow, Dagster, Prefect, Metaflow, TFX, cloud pipelines). Benefits: reproducibility, scheduled retraining, caching of unchanged steps, auditability. Include **data validation** (schema, ranges, null rates, distribution checks against a reference; [[Distribution Shift Detection]]), **model validation** gates (metrics vs baseline/champion, slice checks, fairness tests; [[Error Analysis and Slice Discovery]]), and CI/CD for code, data and models (automated tests on pipeline code, shape/determinism checks; [[Sanity Checks for Models]]).

## Feature stores
A system for defining, computing, storing and serving features consistently for training and inference (Feast, Tecton, cloud feature stores).
- **Offline store** (warehouse/lake) for training: **point-in-time correct joins** return feature values as of each example's timestamp to prevent leakage ([[Data Leakage]]).
- **Online store** (low-latency key-value) serving the latest feature values.
- **Single feature definition** executed in batch and streaming paths, eliminating duplicated logic that causes skew ([[Training-Serving Skew]]).
- Registry/metadata: ownership, lineage, versions, documentation, monitoring ([[Dataset Documentation and Versioning]]); feature reuse across teams.

## Challenges
Training-serving consistency, backfills and late-arriving data, streaming aggregations, freshness vs cost, schema evolution, access control and privacy, governance.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Offline metric ≫ online | Time-travel leakage / skew | Point-in-time audit | Correct joins |
| Pipeline silently produces stale data | Missing freshness checks | Data age metrics | Alerts, SLAs |
| Features differ in batch vs online | Duplicated logic | Compare values | Shared definitions |

## Links
Related: [[Feature Engineering]], [[Model Deployment Patterns]].
