---
tags: [deep-learning, optimization, initialization, diagnostics]
status: complete
---

# Vanishing and Exploding Gradients

## Mechanism
From [[Backpropagation]]: $\delta^l=\mathrm{diag}\big(\phi'(z^l)\big)\,(W^{l+1})^\top\delta^{l+1}$. Unrolling to the first layer gives a product of $L-1$ such factors. If each factor shrinks vectors by a typical ratio $r<1$, the gradient decays like $r^{L}$ (vanishing); if $r>1$ it grows like $r^L$ (exploding). Depth turns small per-layer deviations from 1 into exponentially large effects.

Derivative bounds: sigmoid $\phi'\le 1/4$ (maximum at 0), tanh $\phi'\le1$, ReLU $\phi'\in\{0,1\}$. A deep sigmoid network therefore shrinks signals by at least a factor 4 per layer unless weights compensate.

## Recurrent networks
For $h_k=\phi(W h_{k-1}+Ux_k)$: $\partial h_k/\partial h_{k-1}=\mathrm{diag}(\phi'(z_k))\,W$. If $\lvert\phi'\rvert\le\gamma$,
$$\Big\lVert\frac{\partial h_T}{\partial h_t}\Big\rVert\le(\gamma\lVert W\rVert_2)^{T-t}.$$
So $\gamma\lVert W\rVert_2<1$ guarantees exponential vanishing of long-range gradient contributions. Pascanu et al. (2013) give a fuller analysis. See [[Backpropagation Through Time]], [[LSTM]].

## Initialization derivation (variance preservation)
Layer $z_j=\sum_{i=1}^{n_{in}}w_{ji}a_i$ with zero-mean i.i.d. weights independent of inputs:
$$\mathrm{Var}(z)=n_{in}\,\mathrm{Var}(w)\,\mathbb E[a^2].$$
- Linear or tanh near zero: $\mathbb E[a^2]\approx\mathrm{Var}(a)$, so keep $\mathrm{Var}(w)=1/n_{in}$ for forward variance and $1/n_{out}$ for backward. **Xavier/Glorot** compromise: $\mathrm{Var}(w)=\dfrac{2}{n_{in}+n_{out}}$.
- ReLU with symmetric zero-mean $z$: $\mathbb E[a^2]=\tfrac12\mathrm{Var}(z)$, so $\mathrm{Var}(z^l)=\tfrac12 n_{in}\mathrm{Var}(w)\mathrm{Var}(z^{l-1})$. Preserving variance needs $\mathrm{Var}(w)=\dfrac{2}{n_{in}}$ (**He initialization**).

See [[Weight Initialization]].

## Symptoms
- Loss stuck near its initial value (for $C$-class cross-entropy, $\ln C$).
- Early layers' gradient norms orders of magnitude smaller than late layers' (vanishing); loss jumps to NaN or huge values, gradient norm spikes (exploding).
- Activations saturating at the extremes (sigmoid/tanh) or many exact zeros (ReLU).
- RNN: model ignores inputs far in the past.

## Diagnostics
Log per-layer: gradient norm, activation mean and std, fraction of zeros (ReLU) or saturated units (tanh), and the update-to-weight ratio (heuristic target about $10^{-3}$). See [[Activation and Gradient Monitoring]], [[Gradient Pathology Diagnosis]], [[Update-to-Weight Ratio]], [[Dead ReLUs and Saturated Units]].

## Remedies
| Remedy | Why it works | Fixes |
|---|---|---|
| Correct initialization (He, Xavier, orthogonal for RNNs) | keeps per-layer variance near 1 | both |
| ReLU-family activations | derivative 1 on the active side | vanishing |
| Normalization layers ([[Batch Normalization]], [[Layer Norm RMSNorm Group Norm Instance Norm]]) | re-standardize activations | both |
| Residual connections ([[Residual Connections]]) | $\partial(x+F(x))/\partial x=I+\partial F/\partial x$ keeps an identity path | vanishing |
| Gated recurrence (LSTM, GRU) | additive cell-state path | vanishing in time |
| Gradient clipping, $g\leftarrow g\cdot\min(1,c/\lVert g\rVert)$ ([[Gradient Clipping]]) | bounds step size | exploding only |
| Lower learning rate, warmup | smaller steps while statistics settle | exploding |
| Pre-LN transformers ([[Pre-LN versus Post-LN]]) | gradient scale less depth-dependent | both |

Clipping does not cure vanishing gradients.

## Links
Related: [[Activation Functions]], [[Loss Not Decreasing]], [[NaN and Inf Losses]], [[Training Debugging Playbook]].

## References
Glorot and Bengio (2010); He et al. (2015), Delving Deep into Rectifiers; Pascanu, Mikolov, Bengio (2013), On the difficulty of training recurrent neural networks; Hochreiter and Schmidhuber (1997).
