---
tags: [information-theory, divergence, gan]
status: complete
---

# f-Divergences and Jensen-Shannon

## f-divergences
For convex $f$ with $f(1)=0$: $D_f(p\Vert q)=\int q(x)\,f\big(\frac{p(x)}{q(x)}\big)dx\ge0$ (Jensen). Examples:
| Divergence | $f(t)$ |
|---|---|
| KL | $t\ln t$ |
| Reverse KL | $-\ln t$ |
| Total variation | $\tfrac12\lvert t-1\rvert$ |
| Squared Hellinger | $(\sqrt t-1)^2$ |
| Pearson $\chi^2$ | $(t-1)^2$ |

## Jensen-Shannon
$\mathrm{JS}(p,q)=\tfrac12\mathrm{KL}(p\Vert m)+\tfrac12\mathrm{KL}(q\Vert m)$, $m=\tfrac12(p+q)$. Symmetric, bounded by $\ln2$, always finite; $\sqrt{\mathrm{JS}}$ is a metric.

## GAN connection
The original GAN with the optimal discriminator $D^*=\frac{p_{\text{data}}}{p_{\text{data}}+p_g}$ minimizes $2\,\mathrm{JS}(p_{\text{data}}\Vert p_g)-\ln4$ (Goodfellow et al. 2014). f-GANs generalize to any f-divergence via the variational form $D_f(p\Vert q)\ge\sup_T\mathbb E_p[T]-\mathbb E_q[f^*(T)]$ (Nowozin et al. 2016). When $p$ and $q$ have disjoint supports (low-dimensional manifolds), JS is constant ($\ln2$) and gives no gradient, motivating Wasserstein losses ([[Wasserstein and Optimal Transport]], [[GAN Training Failures]]).

## Pitfalls
Different divergences encode different notions of "close" (mode covering vs seeking); estimating them from finite samples is difficult, and the variational form requires restricting $T$.

## Links
Related: [[KL Divergence]], [[Mutual Information]].
