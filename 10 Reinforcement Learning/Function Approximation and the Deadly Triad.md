---
tags: [reinforcement-learning, theory, stability]
status: complete
---

# Function Approximation and the Deadly Triad

## Function approximation
Large/continuous state spaces require parametric $V_\theta(s)$ or $Q_\theta(s,a)$ (linear in features, neural nets), generalizing across states. TD-style semi-gradient update: $\theta\leftarrow\theta+\alpha[r+\gamma\hat V_\theta(s')-\hat V_\theta(s)]\nabla_\theta\hat V_\theta(s)$ — the target is treated as a constant ("semi-gradient"), so this is not gradient descent on any fixed objective ([[Temporal Difference Learning]]).

## The deadly triad
Sutton and Barto: instability and divergence arise when **all three** are combined:
1. **Function approximation** (generalization couples updates across states),
2. **Bootstrapping** (targets depend on current estimates),
3. **Off-policy training** (data distribution differs from the target policy's).
Any two are generally safe (e.g. on-policy TD with linear approximation converges; MC off-policy converges; tabular Q-learning). **Baird's counterexample** shows divergence of off-policy linear TD even with exact representability.

## Why
The **projected Bellman operator** $\Pi\mathcal T^\pi$ is a contraction only in the norm weighted by the on-policy state distribution $d^\pi$ (which makes $\Pi$ non-expansive in that norm); off-policy weighting breaks this ([[Bellman Equations]], [[Orthogonality and Projections]]). Semi-gradient updates then may have unstable eigenvalues ([[Eigendecomposition]]).

## Remedies
- **Gradient TD** methods (GTD2, TDC): true gradient of the projected Bellman error, convergent off-policy, at extra cost.
- **Emphatic TD**: reweight updates to restore stability.
- **Target networks, replay buffers, clipping, double Q-learning** (practical stabilizers; no general guarantees) ([[DQN and Extensions]]).
- Regularization, normalization (LayerNorm in critics), conservative methods in offline settings ([[Offline RL]]); smaller learning rates; avoiding excessive bootstrapping (use $n$-step returns).
- Monitor Q-value magnitude and TD-error statistics ([[RL Failure Modes and Debugging]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Q-values grow without bound | Triad divergence | Target network, clipping, regularization |
| Instability after changing replay ratio | More off-policy data | Lower update-to-data ratio |
| Brittle across seeds | Marginal stability | Normalization, ensembles |

## Links
Related: [[Q-Learning]], [[Gradient Descent]].
