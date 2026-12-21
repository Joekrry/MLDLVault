---
tags: [mlops, skew, data]
status: complete
---

# Training-Serving Skew

**Skew:** the model sees different inputs or features in production than during training, though the underlying data source is the same. It is a pipeline/implementation discrepancy, not true distribution drift ([[Train-Test Mismatch]], [[Distribution Shift Detection]]).

## Causes
| Cause | Example |
|---|---|
| **Different code paths** | Offline features in SQL/Spark, online in application code (rounding, null handling, tokenization, image resize differences) |
| **Data availability/timing** | Features computed with full-day aggregates offline but partial data online; time-travel leakage ([[Data Leakage]]) |
| **Staleness and latency** | Online features cached or delayed; batch features updated daily |
| **Missing-value handling** | Defaults/imputation differ ([[Missing Data]]) |
| **Preprocessing parameters** | Different normalization statistics or vocabulary versions ([[Feature Scaling and Normalization]], [[Categorical Encoding]]) |
| **Library/version differences** | Image decoders, tokenizers, numerics |
| **Feedback loops** | Training data collected under older policies; logged features altered by the model itself ([[Bias in Recommender Feedback]]) |
| **Sampling differences** | Training on subsampled/rebalanced data without prior correction ([[Handling Class Imbalance]]) |

## Detection
**Log serving features** and compare their distributions with training features (PSI, per-feature summaries); **replay** logged requests through the offline pipeline and diff outputs; **shadow evaluation**; unit tests comparing batch vs online computations on the same entities and timestamps; monitor feature missingness and value ranges ([[Monitoring and Drift Detection]]); evaluate the deployed model on logged serving data once labeled (Google's ML test score checks).

## Prevention
Single feature definition via a feature store ([[ML Pipelines and Feature Stores]]); share preprocessing code/artifacts between training and serving (export preprocessing in the model graph: serialization of tokenizers, scalers); same library versions in containers; log-and-reuse serving features for training data ("feature logging"); contract tests; schema enforcement; document feature semantics ([[Dataset Documentation and Versioning]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Good offline, poor online immediately after launch | Skew | Replay diff | Align pipelines |
| Subtle accuracy loss | Minor numeric differences | Distribution comparison | Same code/library |
| Intermittent errors | Missing online features | Null rates | Defaults consistent with training |

## Links
Related: [[Model Deployment Patterns]], [[Sanity Checks for Models]].
