---
tags: [architectures, cnn, gradients]
status: complete
---

# CNN Backpropagation

## Gradients of convolution
For $y=x\star w$ (cross-correlation, 1D): $y_i=\sum_mw_mx_{i+m}$. With upstream gradient $g_i=\partial\mathcal L/\partial y_i$:
- **Weight gradient:** $\frac{\partial\mathcal L}{\partial w_m}=\sum_ig_i\,x_{i+m}$: cross-correlation of the input with the output gradient (sum over all positions and batch because weights are shared).
- **Input gradient:** $\frac{\partial\mathcal L}{\partial x_j}=\sum_mg_{j-m}\,w_m$: a **full convolution** of $g$ with the kernel, i.e. cross-correlation with the flipped kernel (transposed convolution, [[Transposed Convolution and Upsampling]]).
- **Bias gradient:** sum of $g$ over positions.
Both are convolutions again, so backward costs about 2× forward ([[Backpropagation]]). With multiple channels, sum over $C_{out}$ (input gradient) or over positions (weights).

## im2col
Unroll every input patch into a column: $X_{col}\in\mathbb R^{(C_{in}k^2)\times(H_{out}W_{out})}$, flatten filters into $W_{mat}\in\mathbb R^{C_{out}\times C_{in}k^2}$; then $Y=W_{mat}X_{col}$ is one matrix multiplication (GEMM). Backward: $\nabla W=G\,X_{col}^\top$, $\nabla X_{col}=W^\top G$, then **col2im** accumulates overlapping patches back (summing contributions). Cost: memory blow-up by about $k^2$ for overlapping patches.

## Other algorithms
FFT-based convolution for large kernels, Winograd transforms for small $3\times3$ kernels (fewer multiplications, numerical issues in low precision), direct implicit-GEMM kernels in cuDNN avoiding explicit im2col; chosen by autotuning.

## Pitfalls
Nondeterministic GPU backward kernels (atomic adds) affect reproducibility ([[Pseudo-Random Numbers and Reproducibility]]); verify custom ops with [[Gradient Checking]]; flipped-kernel conventions are a common bug.

## Links
Related: [[Convolution Operation]], [[Computational Graphs and Autodiff in Practice]].
