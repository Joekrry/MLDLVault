---
tags: [diagnostics, model-selection, hyperparameters]
status: complete
---

# Validation Curves

A validation curve plots training and validation score against one hyperparameter, with everything else fixed. Where a learning curve varies data size or training time ([[Learning Curves]]), a validation curve varies capacity or regularization strength.

## Construction
1. Choose one hyperparameter: model capacity (depth, width, polynomial degree, number of trees, $k$ in $k$-NN) or regularization strength ($\lambda$, dropout rate, kernel width, $C$).
2. Sweep it on a sensible scale (log for $\lambda$, $C$, learning rate).
3. For each value, train and record training and validation error. Use cross-validation or several seeds to get error bars ([[Reproducibility and Seed Variance]]).
4. Plot both curves with uncertainty bands.

## Reading the curve
| Region | Training error | Validation error | Meaning |
|---|---|---|---|
| Low capacity / strong regularization | High | High, close to training | Underfitting ([[Underfitting Playbook]]) |
| Middle | Falling | Minimum | Best bias-variance balance |
| High capacity / weak regularization | Low | Rising | Overfitting ([[Overfitting Playbook]]) |

Choose the setting at the validation minimum, or the simplest setting within one standard error of it (the "one-standard-error rule", Hastie et al., *Elements of Statistical Learning*).

## Cautions
- Interior optimum: if the best value is at the edge of the sweep, extend the range.
- The shape need not be U-shaped. Deep networks can show double descent in width or epochs ([[Double Descent and Interpolation]]).
- Interactions: the optimum for one hyperparameter shifts with others (learning rate with batch size, weight decay with learning rate), so single-axis sweeps can mislead ([[Hyperparameter Sensitivity Analysis]]).
- Selecting by validation error optimistically biases that estimate; report final performance on a separate test set.
- Do not sweep on the test set.

## Code sketch
```python
from sklearn.model_selection import validation_curve
import numpy as np
train, val = validation_curve(model, X, y, param_name="C",
                              param_range=np.logspace(-3, 3, 13), cv=5)
# mean and std over axis=1 give the curves and their bands
```

## Links
Related: [[Bias-Variance Diagnosis in Practice]], [[Regularization as MAP Estimation]], [[Model Performance Diagnosis Flowchart]].
