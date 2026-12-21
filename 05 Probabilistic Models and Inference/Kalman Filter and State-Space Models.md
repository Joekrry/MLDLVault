---
tags: [probabilistic-models, state-space, filtering]
status: complete
---

# Kalman Filter and State-Space Models

## Linear Gaussian state-space model
$x_t=Fx_{t-1}+w_t$, $w_t\sim\mathcal N(0,Q)$ (dynamics); $y_t=Hx_t+v_t$, $v_t\sim\mathcal N(0,R)$ (observation); $x_0\sim\mathcal N(m_0,P_0)$. It is a continuous-state analogue of the HMM ([[Hidden Markov Models]]).

## Kalman filter
Everything stays Gaussian: filtering distribution $p(x_t\mid y_{1:t})=\mathcal N(m_t,P_t)$.
- **Predict:** $m_t^-=Fm_{t-1}$, $P_t^-=FP_{t-1}F^\top+Q$.
- **Update:** innovation $e_t=y_t-Hm_t^-$, $S_t=HP_t^-H^\top+R$, **Kalman gain** $K_t=P_t^-H^\top S_t^{-1}$, $m_t=m_t^-+K_te_t$, $P_t=(I-K_tH)P_t^-$.
Derivation: the joint of $(x_t,y_t)$ given the past is Gaussian; conditioning on $y_t$ gives the update ([[Multivariate Gaussian]]). The gain balances prior uncertainty against measurement noise; $K\to H^{-1}$ if $R\to0$, $K\to0$ if $R\to\infty$. The filter is the minimum-MSE estimator (optimal for linear Gaussian; best linear estimator otherwise). **RTS smoother** adds a backward pass for $p(x_t\mid y_{1:T})$. Log-likelihood from innovations enables parameter learning by EM or gradient ([[Expectation Maximization]]).

## Nonlinear extensions
- **Extended Kalman filter:** linearize $f,h$ by Jacobians at the current estimate ([[Taylor Expansion]]); fails with strong nonlinearity and can diverge.
- **Unscented Kalman filter:** propagate deterministic sigma points through the nonlinear function and refit a Gaussian; captures mean and covariance to second order without Jacobians.
- Strongly nonlinear or multimodal posteriors: particle filters ([[Particle Filters]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Filter diverges | Wrong $Q,R$, model mismatch | Innovation whiteness, NIS | Tune noise, adaptive filtering |
| Covariance loses symmetry/PSD | Numerics | Eigenvalues | Joseph form, square-root filter |
| Overconfident | $Q$ too small | Normalized innovation squared | Inflate $Q$ |
| EKF failure | Nonlinearity | Compare to UKF/particle | UKF, particle filter |

## Links
Related: [[Time Series Statistics]], [[Gaussian Processes]].
