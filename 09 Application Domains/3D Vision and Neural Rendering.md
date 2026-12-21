---
tags: [vision, 3d, rendering]
status: complete
---

# 3D Vision and Neural Rendering

## Representations
Point clouds (PointNet: shared MLP per point + symmetric max-pool for permutation invariance; PointNet++ hierarchical), voxel grids (cubic memory), meshes, signed distance fields, implicit neural fields, depth maps.

## NeRF
Neural radiance fields (Mildenhall et al. 2020): an MLP $F_\theta(\mathbf x,\mathbf d)\to(\sigma,\mathbf c)$ maps a 3D position and viewing direction to density and color. Render a ray $\mathbf r(t)=\mathbf o+t\mathbf d$ by volume rendering:
$$\hat C(\mathbf r)=\int_{t_n}^{t_f}T(t)\,\sigma(\mathbf r(t))\,\mathbf c(\mathbf r(t),\mathbf d)\,dt,\quad T(t)=\exp\Big(-\int_{t_n}^t\sigma\Big),$$
approximated by quadrature over sampled points (stratified sampling, hierarchical coarse-to-fine sampling). Trained by photometric loss against posed input images (poses from COLMAP). **Positional (Fourier) encoding** of inputs overcomes spectral bias ([[Neural Tangent Kernel and Lazy Training]]). Strengths: photorealistic novel-view synthesis, view-dependent effects. Weaknesses: slow training/rendering (original), needs many calibrated views, static scenes.
Acceleration: hash-grid encodings (Instant-NGP), plane/tensor factorizations (TensoRF), mip-NeRF (anti-aliasing), NeRF-W (in the wild), dynamic NeRFs.

## 3D Gaussian splatting
(Kerbl et al. 2023.) Represent the scene as millions of anisotropic 3D Gaussians (position, covariance, opacity, spherical-harmonic color) optimized by differentiable rasterization (project to 2D Gaussians, alpha-composite sorted by depth): real-time rendering at high quality, fast training. Adaptive densification/pruning; memory-heavy; geometry less clean than surfaces; extensions to dynamics and surface reconstruction.

## Related
Structure from motion/SLAM, multi-view stereo, monocular depth estimation foundation models, generative 3D (DreamFusion's score distillation, large reconstruction models) ([[Diffusion Models]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Blurry/cloudy artifacts ("floaters") | Few views, ambiguity | Held-out view PSNR | Regularization, more views |
| Wrong geometry despite good renders | Radiance-geometry ambiguity | Depth/normals | Surface-aware losses |
| Pose errors | Bad calibration | Reprojection error | Refine poses jointly |

## Links
Related: [[Other Vision Tasks]], [[Positional Encodings]].
