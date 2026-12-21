---
tags: [reference, code, recipes]
status: complete
---

# Code Recipes

Minimal, from-scratch implementations. Each is small enough to read in full and was written to be checked against a library or a known value (see the test line in each).

## Stable softmax and cross-entropy (NumPy)
```python
import numpy as np

def log_softmax(z):                      # z: (n, C)
    z = z - z.max(axis=1, keepdims=True)
    return z - np.log(np.exp(z).sum(axis=1, keepdims=True))

def cross_entropy(z, y):                 # y: (n,) integer labels
    return -log_softmax(z)[np.arange(len(y)), y].mean()

# test: uniform logits give ln C
assert abs(cross_entropy(np.zeros((4, 10)), np.array([0, 1, 2, 3])) - np.log(10)) < 1e-12
```
See [[Numerical Stability Tricks]], [[Classification Loss Functions]].

## Linear and ridge regression (closed form via a stable solver)
```python
def ridge(X, y, lam=0.0):
    d = X.shape[1]
    A = X.T @ X + lam * np.eye(d)
    return np.linalg.solve(A, X.T @ y)   # solve, never invert
```
Prefer `np.linalg.lstsq` or QR for ill-conditioned $X$ ([[Condition Number and Numerical Linear Algebra]], [[Ridge Regression]]).

## Logistic regression by Newton / IRLS
```python
def sigmoid(z): return 1 / (1 + np.exp(-z))

def logistic_newton(X, y, iters=25, lam=1e-6):
    w = np.zeros(X.shape[1])
    for _ in range(iters):
        p = sigmoid(X @ w)
        g = X.T @ (p - y) + lam * w
        H = X.T @ (X * (p * (1 - p))[:, None]) + lam * np.eye(len(w))
        w -= np.linalg.solve(H, g)
    return w
```
Small `lam` guards separable data ([[Logistic Regression]]).

## Two-layer MLP with manual backprop
```python
def mlp_step(X, y, W1, b1, W2, b2, lr):
    Z1 = X @ W1 + b1; A1 = np.maximum(Z1, 0)
    Z2 = A1 @ W2 + b2
    p = np.exp(log_softmax(Z2)); n = len(y)
    dZ2 = p.copy(); dZ2[np.arange(n), y] -= 1; dZ2 /= n        # softmax-CE gradient p - y
    dW2 = A1.T @ dZ2; db2 = dZ2.sum(0)
    dA1 = dZ2 @ W2.T; dZ1 = dA1 * (Z1 > 0)
    dW1 = X.T @ dZ1; db1 = dZ1.sum(0)
    return W1 - lr*dW1, b1 - lr*db1, W2 - lr*dW2, b2 - lr*db2
```
Verify with finite differences ([[Gradient Checking]], [[Backpropagation]]).

## Adam / AdamW step
```python
def adamw(p, g, m, v, t, lr=1e-3, b1=0.9, b2=0.999, eps=1e-8, wd=0.01):
    m = b1*m + (1-b1)*g
    v = b2*v + (1-b2)*g*g
    mh, vh = m/(1-b1**t), v/(1-b2**t)
    return p - lr*(mh/(np.sqrt(vh)+eps) + wd*p), m, v
```
([[Adam and AdamW]]; $t$ starts at 1.)

## k-means (Lloyd) with k-means++ seeding
```python
def kmeans(X, k, iters=100, seed=0):
    rng = np.random.default_rng(seed)
    C = [X[rng.integers(len(X))]]
    for _ in range(k - 1):                       # k-means++: D^2 sampling
        D2 = np.min([((X - c)**2).sum(1) for c in C], axis=0)
        C.append(X[rng.choice(len(X), p=D2 / D2.sum())])
    C = np.array(C)
    for _ in range(iters):
        lab = ((X[:, None, :] - C[None])**2).sum(2).argmin(1)
        newC = np.array([X[lab == j].mean(0) if (lab == j).any() else C[j] for j in range(k)])
        if np.allclose(newC, C): break
        C = newC
    return C, lab
```
([[k-Means and k-Means++]]).

## PCA via SVD
```python
def pca(X, k):
    Xc = X - X.mean(0)
    U, S, Vt = np.linalg.svd(Xc, full_matrices=False)
    return Xc @ Vt[:k].T, S**2 / (len(X) - 1)    # scores, explained variances
```
([[Principal Component Analysis]]).

## Scaled dot-product attention (PyTorch)
```python
import torch, math

def attention(Q, K, V, mask=None):               # (B, h, n, d)
    s = Q @ K.transpose(-2, -1) / math.sqrt(Q.size(-1))
    if mask is not None:
        s = s.masked_fill(~mask, float("-inf"))
    return torch.softmax(s, dim=-1) @ V
# causal mask: torch.tril(torch.ones(n, n, dtype=torch.bool))
```
([[Self-Attention and Multi-Head Attention]]).

## Minimal PyTorch training loop
```python
def train(model, loader, opt, loss_fn, device, clip=1.0):
    model.train()
    for x, y in loader:
        x, y = x.to(device), y.to(device)
        opt.zero_grad(set_to_none=True)
        loss = loss_fn(model(x), y)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), clip)
        opt.step()
```
Add a scheduler step, eval mode for validation, and checkpoints ([[Training Loop Anatomy]]).

## Bootstrap confidence interval
```python
def bootstrap_ci(metric, y, p, B=2000, alpha=0.05, seed=0):
    rng = np.random.default_rng(seed); n = len(y)
    vals = [metric(y[i], p[i]) for i in (rng.integers(0, n, n) for _ in range(B))]
    return np.quantile(vals, [alpha/2, 1 - alpha/2])
```
([[Bootstrap and Resampling]], [[Confidence Intervals for Metrics]]).

## Pitfalls
Seed everything you compare ([[Reproducibility and Seed Variance]]); keep dtype float64 for gradient checks; do not use these for production (no batching, no numerical hardening beyond what is shown).

## Links
Related: [[Exercises and Problem Sets]], [[Debugging Cheatsheet]].
