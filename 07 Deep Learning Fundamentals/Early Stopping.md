---
tags: [deep-learning, regularization, training]
status: complete
---

# Early Stopping

## Idea
Stop training when validation performance stops improving and restore the best checkpoint. Training error keeps falling while validation error eventually rises as the model fits noise ([[Learning Curves]]).

## Procedure
1. Evaluate on a validation set every $k$ steps or epochs.
2. Track the best value of the monitored metric and save that checkpoint.
3. Stop when no improvement of at least $\delta$ for `patience` evaluations.
4. Restore the best weights; report test performance once.

## Why it regularizes
For gradient descent on least squares starting at zero, the iterate after $t$ steps is a spectrally filtered version of the least-squares solution, and the filter damps small-eigenvalue directions, behaving like ridge regression with $\lambda\approx1/(\eta t)$ (see [[Regularization as MAP Estimation]]; Friedman and Popescu 2003). Fewer steps means stronger regularization, so $t$ is a hyperparameter selected by validation.

## Choices
- Monitor a metric aligned with the goal; validation loss and accuracy can peak at different epochs, particularly with overconfident models ([[Calibration]]).
- Patience of a few epochs for noisy curves; larger for plateaus followed by drops (learning-rate schedules).
- Smooth the monitored value or use enough validation data; noise in a small validation set causes spurious stops ([[Confidence Intervals for Metrics]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Stops too early | Noisy validation, plateau before drop, warmup | Plot metric trend | More patience, longer minimum epochs |
| Validation set overfit | Many stopping/tuning decisions on it | Test gap ([[Train-Validation-Test Gap Interpretation]]) | Separate test set |
| Interaction with LR schedule | Schedule length tied to total epochs | Cosine schedule fixed horizon | Choose horizon, not early stop |
| Double descent in epochs | Non-monotone validation | Long runs | [[Double Descent and Interpolation]] |

## Pitfalls
Early stopping is not a substitute for fixing the cause of overfitting ([[Overfitting Playbook]]). Large pretrained models are often trained for a fixed budget instead.

## References
- Friedman and Popescu (2003). Gradient directed regularization. Technical report, Stanford.

## Links
Related: [[Weight Decay in Deep Networks]].
