---
tags: [deep-learning, activations]
status: complete
---

# Activation Functions

## Intuition
The nonlinearity decides what each unit can express and how gradients pass through it. Good choices keep gradients from shrinking to zero and are cheap to compute.

## Definitions and properties
| Name | $\phi(x)$ | Derivative / notes |
|---|---|---|
| Sigmoid | $\frac1{1+e^{-x}}$ | $\phi(1-\phi)\le\frac14$; saturates; outputs not zero-centered |
| Tanh | $\tanh x$ | $1-\phi^2\le1$; zero-centered; saturates |
| ReLU | $\max(0,x)$ | 0 or 1; cheap; units can "die" if pre-activation stays negative |
| Leaky ReLU | $\max(\alpha x,x)$, $\alpha\approx0.01$ | Nonzero slope on negative side |
| ELU | $x$ if $x>0$, else $\alpha(e^x-1)$ | Smooth; negative saturation |
| GELU | $x\,\Phi(x)$ | $\Phi$ the standard normal CDF (Hendrycks and Gimpel 2016); common in transformers |
| SiLU/Swish | $x\,\sigma(x)$ | Smooth, non-monotone (Ramachandran et al. 2017; Elfwing et al. 2018) |
| Softplus | $\ln(1+e^x)$ | Smooth ReLU; used to keep outputs positive |
| GLU variants | $(xW)\odot\phi(xV)$ | Gated; SwiGLU $=\text{SiLU}(xW)\odot(xV)$ (Shazeer 2020); used in recent language-model feed-forward blocks |

## Mathematics
- **Saturation:** for sigmoid, $\phi'\le1/4$, so a depth-$L$ chain multiplies factors $\le(1/4)^L$ in the activation-derivative part, causing vanishing gradients ([[Vanishing and Exploding Gradients]]).
- **Variance preservation:** under He initialization, ReLU halves second moment, compensated by weight variance $2/n_{\text{in}}$ ([[Weight Initialization]]).
- **Dying ReLU:** if $z<0$ for all inputs, the unit's gradient is zero and it never recovers.

## Choosing
Default hidden activation: ReLU for CNNs and MLPs; GELU or SwiGLU for transformers. Sigmoid or softmax belong at outputs paired with matching losses ([[Classification Loss Functions]]); tanh appears in recurrent gates. Gains among smooth variants are small and often within seed variance ([[Reproducibility and Seed Variance]]).

## Failure modes and diagnostics
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Many zero activations | Dead ReLUs | Fraction of zeros per layer ([[Dead ReLUs and Saturated Units]]) | Lower LR, Leaky ReLU, init |
| Saturated sigmoid/tanh | Large pre-activations | Histogram of $z$ | Normalization, scale inputs |
| NaN with exp-based activation | Overflow | Input range | Clamp, use stable forms |

## Links
Related: [[Multilayer Perceptrons]], [[Backpropagation]].

## References
- Hendrycks and Gimpel (2016). Gaussian Error Linear Units. arXiv:1606.08415.
- Shazeer (2020). GLU Variants Improve Transformer. arXiv:2002.05202.
