---
tags: [unsupervised, anomaly-detection, trees]
status: complete
---

# Isolation Forest

## Idea
Anomalies are "few and different", so they are isolated by random axis-aligned splits in fewer steps than normal points (Liu, Ting and Zhou 2008). Build an **isolation tree**: pick a random feature and a random split value between its min and max in the node, recurse until each point is isolated or depth limit $\lceil\log_2\psi\rceil$ is reached. Anomalies end up at shallow depths.

## Score
Average path length $E[h(x)]$ over $t$ trees (each built on a random subsample of size $\psi$, typically 256). Normalize by $c(\psi)=2H(\psi-1)-\frac{2(\psi-1)}\psi$ ($H$ the harmonic number, the average unsuccessful-search path length in a binary search tree):
$$s(x,\psi)=2^{-E[h(x)]/c(\psi)}.$$
$s\to1$ for anomalies, $s\ll0.5$ for normal points, $\approx0.5$ if no distinction.

## Properties
Linear time $O(t\psi\log\psi)$ to train and low memory; subsampling reduces swamping (normal points near anomalies) and masking (clustered anomalies); no distance computation, works in moderately high dimension. Contamination parameter sets a threshold; scores are rank-based, not calibrated probabilities.

## Limitations
Axis-parallel splits create score artifacts (ghost regions along axes); extended isolation forest uses random hyperplanes. Irrelevant features dilute the score; local anomalies in varying density are missed ([[Local Outlier Factor]]); categorical data need encoding.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Axis-aligned score bands | Split geometry | Extended IF |
| Many false alarms | Contamination threshold misset | Calibrate on validation anomalies |
| Misses local anomalies | Global method | LOF, density-based |
| Unstable scores | Few trees/small samples | More trees |

## Links
Related: [[One-Class SVM]], [[Random Forests]].
