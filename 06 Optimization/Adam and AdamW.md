---
tags: [optimization, deep-learning, optimizers]
status: complete
---

# Adam and AdamW

## Update rule
With gradient $g_t$ at step $t$:
$$m_t=\beta_1 m_{t-1}+(1-\beta_1)g_t,\qquad v_t=\beta_2 v_{t-1}+(1-\beta_2)g_t^{\odot2},$$
$$\hat m_t=\frac{m_t}{1-\beta_1^t},\qquad\hat v_t=\frac{v_t}{1-\beta_2^t},\qquad\theta_t=\theta_{t-1}-\alpha\,\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}.$$
Original defaults (Kingma and Ba 2015): $\alpha=10^{-3}$, $\beta_1=0.9$, $\beta_2=0.999$, $\epsilon=10^{-8}$.

## Why bias correction
Initialize $m_0=v_0=0$. If $\mathbb E[g_t]=\mu$ is constant, $\mathbb E[m_t]=(1-\beta_1^t)\mu$, so early moments are biased toward 0. Dividing by $1-\beta_1^t$ removes this; the same holds for $v_t$ with $\beta_2$. Because $\beta_2$ is close to 1, correction matters for many steps.

## Behavior
- $m$ is a momentum-like average of gradients ($\approx$ last $1/(1-\beta_1)$ steps); $\sqrt v$ is a running RMS of gradients.
- When gradients are consistent, $\hat m/\sqrt{\hat v}\approx\pm1$, so each coordinate moves about $\alpha$ per step regardless of gradient scale. Adam is invariant to diagonal rescaling of gradients, and $\alpha$ sets the step scale in parameter units.
- When gradients are noisy with zero mean, $\lvert\hat m\rvert\ll\sqrt{\hat v}$ and steps shrink.
- Memory: two extra states per parameter (8 bytes per parameter in fp32 for $m,v$). See [[Gradient Checkpointing and Memory Accounting]].

## L2 penalty versus decoupled weight decay (AdamW)
Adam with an L2 term adds $\lambda\theta$ to $g_t$, and that term is then divided by $\sqrt{\hat v_t}$: parameters with large gradient history are regularized less. AdamW (Loshchilov and Hutter 2019) decouples decay from the adaptive step:
$$\theta_t=\theta_{t-1}-\alpha\Big(\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}+\lambda\theta_{t-1}\Big).$$
Decay is then uniform, and the optimal $\lambda$ becomes less coupled to the learning rate. Typically exclude biases and normalization parameters from decay. See [[Weight Decay in Deep Networks]] and [[Regularization as MAP Estimation]].

## Hyperparameters in practice
| Parameter | Notes |
|---|---|
| $\alpha$ | most sensitive; tune on a log scale with a schedule ([[Learning Rate Schedules]]) and warmup |
| $\beta_2$ | lowering it (e.g. 0.95, as reported for LLaMA-style pretraining) makes $v$ adapt faster and can reduce loss spikes |
| $\epsilon$ | affects steps when $\sqrt{\hat v}$ is tiny; values from $10^{-8}$ to $10^{-6}$ appear in practice; with bf16/fp16 it can matter |
| $\lambda$ (AdamW) | values around 0.01 to 0.1 are common |

## Known issues
- **Convergence**: Reddi et al. (2018) show convex counterexamples where Adam fails to converge; AMSGrad fixes this by using a running max of $v$. See [[Adam Variants]].
- **Early instability**: the variance of the adaptive term is high in the first steps; warmup or RAdam mitigates.
- **Generalization**: adaptive methods sometimes generalize worse than tuned SGD with momentum on some vision tasks (Wilson et al. 2017); the evidence is task-dependent.
- **Loss spikes**: sudden gradient changes while $v$ is small produce large steps; try lower $\beta_2$, clipping, warmup. See [[Loss Spikes and Instability]].

## Minimal code
```python
def adamw_step(p, g, m, v, t, lr=1e-3, b1=0.9, b2=0.999, eps=1e-8, wd=0.01):
    m = b1*m + (1-b1)*g
    v = b2*v + (1-b2)*g*g
    mh, vh = m/(1-b1**t), v/(1-b2**t)
    p = p - lr*(mh/(vh**0.5 + eps) + wd*p)
    return p, m, v
```

## Links
Related: [[AdaGrad and RMSProp]], [[Momentum and Nesterov]], [[Gradient Clipping]], [[Learning Rate Diagnosis]].
