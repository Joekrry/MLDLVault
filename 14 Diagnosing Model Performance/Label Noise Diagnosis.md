---
tags: [diagnostics, data, label-noise]
status: complete
---

# Label Noise Diagnosis

## Types
Random (class-independent) noise, class-conditional noise (e.g. cat mislabeled dog), instance-dependent noise (hard or ambiguous examples more often mislabeled), systematic annotation bias. Typical real rates: about 3.3% on average across ten popular benchmark test sets, up to about 6% for the ImageNet validation set (first preprint reported 3.4%) (Northcutt et al. 2021, [[Benchmark Design and Test Set Reuse]]), higher in web-scraped data.

## Effects
Raises the achievable error floor; memorization of noisy labels late in training harms generalization (networks fit clean labels first, then noise; Arpit et al. 2017; [[Overparameterization and Lottery Ticket]]); distorts metrics, rankings and calibration ([[Calibration]]); unbounded losses (cross-entropy, exponential) are noise-sensitive ([[Surrogate Losses and Calibration]]).

## Detection
- **Loss-based / small-loss criterion:** early in training, mislabeled examples have larger loss; track per-example loss across epochs (forgetting events, AUM, training dynamics maps).
- **Confident learning** (Northcutt et al. 2021): with out-of-sample predicted probabilities $\hat p(y=k\mid x)$, estimate a **confident joint** $C_{\tilde y,y^*}$ counting examples whose given label $\tilde y$ differs from the class the model is confident about (per-class threshold = mean self-confidence); prune off-diagonal examples ranked by self-confidence margin (the `cleanlab` approach). Requires cross-validated predictions.
- Disagreement among models/annotators, kNN label disagreement in embedding space, duplicates with conflicting labels ([[Establishing Baselines and Bayes Error Estimates]]).
- Manual review of the highest-loss/most-confident-disagreement examples.

## Remedies
Fix or remove flagged labels; robust losses (symmetric cross-entropy, bounded/truncated losses, label smoothing; [[Label Smoothing]]); noise-transition (forward/backward) correction; sample selection (co-teaching); early stopping ([[Early Stopping]]); regularization; collect more annotations per item with adjudication; evaluate on a cleaned test set.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Training loss plateaus above zero while val is similar | Noise floor | Disagreement rate | Clean labels |
| Large train-val gap grows late | Memorizing noise | Loss curves | Early stopping, robust loss |
| Rare-class "errors" are label errors | Systematic annotation bias | Error review | Re-annotate |

## Links
Related: [[Error Analysis and Slice Discovery]], [[Bias-Variance Diagnosis in Practice]].
