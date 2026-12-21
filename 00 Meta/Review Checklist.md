---
tags: [meta, review]
status: complete
---

# Review Checklist

Highest-risk claims per section for a human reader to check against primary sources. Every note was first written from memory; items below are those most likely to contain a wrong number, constant, attribution or recent-literature claim. Items already confirmed are in the verification log of [[Master Plan]] and are not repeated. Tick a box when checked.

**How to check:** open the linked note, find the claim, compare against the named source (paper, book chapter or documentation), and correct the note or leave a `status: draft` marker if unresolved.

## 00 Meta and 17 Reference
- [ ] [[Paper Reading List]]: titles, years and venues of the entries not individually checked (about 80); run through a reference manager.
- [ ] [[Formula Cheatsheet]]: recompute each constant against its source note (He init, 6ND, 16 bytes per parameter, Hoeffding sample size).
- [ ] [[Hyperparameter Defaults Cheatsheet]]: these are conventions, not results; confirm against the library defaults you use.
- [ ] [[Exercises and Problem Sets]]: arithmetic was checked, but re-derive the conceptual answers (Sets C and D).

## 01 Mathematical Foundations
- [x] [[Random Matrices]]: BBP threshold (1+sqrt(gamma)), Marchenko-Pastur edges, singular-value range of Gaussian matrices. **Checked:** verified by simulation: Marchenko-Pastur edges (1 -/+ sqrt(gamma))^2, Gaussian singular-value range 1 -/+ sqrt(m/n), and BBP behavior (spikes below 1+sqrt(gamma) stay at the bulk edge; spike 3.0 gives top eigenvalue 3.8 against predicted 3.75).
- [x] [[Graph Linear Algebra]]: Cheeger inequality constants for the normalized Laplacian. **Checked:** Cheeger inequality lambda_2/2 <= h <= sqrt(2 lambda_2) held on 60 random graphs by brute-force conductance (normalized Laplacian).
- [ ] [[Fisher Information and Cramer-Rao Bound]], [[Concentration Inequalities]]: exact constants in Bernstein and McDiarmid statements.
- [x] [[Statistical Power and Sample Size]]: the 15.7 coefficient and proportion-difference formula. **Checked:** coefficient 2(1.960+0.842)^2 = 15.70 recomputed; proportion formula is the standard two-sample form, not re-sourced.
- [x] [[Floating Point Arithmetic]]: epsilon and range figures per format. **Checked:** recomputed with NumPy: float16 eps 9.77e-4, max 65504, smallest normal 6.1e-5; bfloat16 eps 2^-7 = 7.8e-3; float32 eps 1.19e-7, max 3.4e38; float64 eps 2.2e-16; exp(89) overflows and exp(-104) underflows in float32.
- [x] [[Time Series Statistics]]: stationarity conditions and test null hypotheses (ADF vs KPSS). **Checked:** ADF null is a unit root, KPSS null is stationarity (opposite nulls, used as a complementary pair) confirmed.

## 02 Learning Theory
- [ ] [[Stability and Generalization]]: Bousquet-Elisseeff bound form and the Hardt et al. SGD constant. _Partial: Bousquet-Elisseeff form standard; Hardt et al. SGD constant not confirmed in search._
- [x] [[PAC-Bayes Bounds]]: exact McAllester-style statement (log term inside the root). **Checked:** bound confirmed as the Pinsker relaxation of the Langford-Seeger/Maurer kl bound; attribution wording corrected.
- [x] [[VC Dimension]]: neural-network VC bounds (W log W and depth terms), attribution to Bartlett et al. **Checked:** confirmed: O(WL log W) upper and Omega(WL log(W/L)) lower (Bartlett, Harvey, Liaw, Mehrabian 2019).
- [x] [[Mean-Field Theory of Neural Networks]], [[Neural Tangent Kernel and Lazy Training]]: attribution of results to Mei, Chizat-Bach, Rotskoff, Du, Allen-Zhu. **Checked:** attributions to Mei-Montanari-Nguyen, Chizat-Bach, Rotskoff-Vanden-Eijnden and Allen-Zhu et al. confirmed; Du et al. detail not retrieved.
- [x] [[Computational Complexity of Learning]]: hardness statements and cryptographic assumptions. **Checked:** Kearns-Valiant cryptographic limitations confirmed; Blum-Rivest is NIPS 1988 with the journal version in 1992; Shalev-Shwartz et al. 2017 not retrieved.
- [x] [[Benign Overfitting]]: conditions on effective ranks as stated by Bartlett et al. 2020. **Checked:** confirmed: criterion in terms of two effective ranks of the covariance tail (Bartlett et al. 2020, PNAS).

## 03 Classical Supervised ML
- [ ] [[Lasso and Sparsity]]: irrepresentable condition, regularization scale. _Partial: irrepresentable condition (Zhao and Yu 2006) confirmed; lambda scaling not retrieved._
- [x] [[XGBoost LightGBM CatBoost]]: split-gain formula; CatBoost ordered-boosting description. **Checked:** split gain and leaf weights confirmed; CatBoost ordered boosting and ordered target statistics to avoid prediction shift confirmed.
- [ ] [[Survival Analysis]]: partial-likelihood expression and C-index definition.
- [x] [[k-Nearest Neighbors]]: Cover-Hart and Stone consistency statements. **Checked:** Cover-Hart inverse bound eps* >= (1 - sqrt(1 - 2 eps_1NN))/2 verified algebraically and numerically; Stone consistency (k -> infinity, k/n -> 0) is the standard statement.
- [x] [[Gaussian Processes]], [[Support Vector Machines]]: dual forms and KKT conditions. **Checked:** GP posterior mean equals kernel ridge regression with lambda = sigma^2 (verified numerically); SVM dual and KKT conditions are the textbook forms.

## 04 Unsupervised Learning
- [x] [[UMAP]]: edge-weight and symmetrization formulas. **Checked:** directed weight exp(-max(0, d - rho)/sigma), fuzzy union a + b - ab, low-dim 1/(1 + a d^2b) and cross-entropy objective confirmed.
- [x] [[Topic Models]]: collapsed Gibbs update. **Checked:** collapsed Gibbs conditional matches Griffiths and Steyvers (document-length denominator is constant in k).
- [x] [[Isolation Forest]]: normalizing constant c(psi). **Checked:** score 2^(-E(h)/c(n)) with c(n) = 2H(n-1) - 2(n-1)/n confirmed.
- [x] [[Random Projections and Johnson-Lindenstrauss]]: constants in the dimension bound. **Checked:** Dasgupta-Gupta form k >= 4 ln n / (eps^2/2 - eps^3/3) (about 8 ln n / eps^2 for small eps) consistent with the note's range.
- [ ] [[Independent Component Analysis]]: identifiability conditions. _Partial: Comon 1994 identifiability (at most one Gaussian source, up to permutation and scaling) is the standard statement; the paper itself was not retrieved._

## 05 Probabilistic Models
- [ ] [[MCMC]]: optimal acceptance rates (about 23% and 44%) and their conditions. _Partial: 0.234 (Roberts, Gelman, Gilks 1997, product-form targets) confirmed; 1D 0.44 attribution unconfirmed and hedged in the note._
- [x] [[Hamiltonian Monte Carlo]]: scaling exponent d^(5/4) and its assumptions. **Checked:** step size scaling d^(-1/4) and optimal acceptance about 0.651 confirmed; d^(5/4) total cost is a derived consequence.
- [x] [[Bayesian Neural Networks]]: cold-posterior and mode-marginalization claims. **Checked:** cold-posterior effect (Wenzel et al.) confirmed; marginalization argument (Wilson and Izmailov) confirmed, multimodal detail not retrieved.
- [x] [[Nonparametric Bayes]]: DP cluster-count growth and the over-estimation claim. **Checked:** expected CRP table count verified by simulation (alpha ln(1 + n/alpha) is the right order); Miller-Harrison inconsistency of the posterior on the number of components confirmed and the note reworded.

## 06 Optimization
- [x] [[Preconditioned Optimizers]]: Muon description and reported gains (recent, still moving). **Checked:** Muon mechanism (momentum + Newton-Schulz orthogonalization on 2D hidden weights; embeddings and 1D params with AdamW) confirmed; reported gains still evolving.
- [x] [[Adam Variants]]: Lion, LAMB, RAdam details; optimizer-comparison claims. **Checked:** Lion, LAMB and RAdam (variance rectification motivated by warmup; reduces to SGD with momentum when the effective averaging window is at most 4) all confirmed; optimizer-comparison claims (Choi et al.) confirmed earlier.
- [x] [[Edge of Stability]]: thresholds for momentum and adaptive optimizers (deliberately omitted; look up). **Checked:** preconditioned-sharpness threshold for Adam, 38/eta at beta1=0.9, confirmed and added to the note.
- [ ] [[Convergence Rates]]: rate table entries for stochastic and accelerated methods. _Partial: Ghadimi-Lan O(1/eps^2) iteration complexity for stationarity confirmed; the accelerated strongly convex 1 - 1/sqrt(kappa) rate is textbook (Nesterov) and was not re-sourced._

## 07 Deep Learning Fundamentals
- [x] [[Batch Normalization]]: Santurkar et al. interpretation. **Checked:** Santurkar et al. interpretation confirmed (loss and gradient smoothness, not covariate shift).
- [x] [[Overparameterization and Lottery Ticket]]: rewinding and structured-pruning caveats. **Checked:** rewinding to an early iteration (Frankle et al. 2020) and Liu et al. 2019 finding that winning-ticket initialization gives no gain for structured pruning with proper learning rate confirmed.
- [x] [[Early Stopping]]: spectral-filter equivalence with ridge (Friedman and Popescu). **Checked:** gradient descent filter 1-(1-eta sigma^2)^t versus ridge sigma^2/(sigma^2+lambda) with lambda about 1/(eta t) agree for small sigma^2 and both saturate at large sigma^2 (approximate equivalence, as the note states); Friedman and Popescu citation not re-sourced.
- [x] [[Capacity and Parameter Counting]]: transformer 12d^2 and 6ND assumptions. **Checked:** 12 d^2 per layer (4 d^2 attention + 8 d^2 MLP) by counting; 6ND from Kaplan et al. confirmed earlier.

## 08 Architectures
- [x] [[State Space Models and Mamba]], [[Long Context Methods]], [[Positional Encodings]]: recent-method details (RoPE scaling variants, selective scan). _Partial: Mamba selective-SSM description (input-dependent Delta, B, C; hardware-aware scan) confirmed; RoPE-scaling items still open._ **Checked:** Mamba selective-SSM description confirmed; position interpolation, NTK-aware scaling and YaRN confirmed as described (YaRN adds NTK-by-parts interpolation and an attention temperature).
- [x] [[Pre-LN versus Post-LN]]: DeepNorm description. **Checked:** DeepNorm confirmed: Post-LN with residual up-scaling alpha and init gain beta, e.g. (2N)^(1/4) and (8N)^(-1/4) for encoder-only.
- [x] [[Mixture of Experts]]: auxiliary-loss form and auxiliary-loss-free balancing description. **Checked:** DeepSeek-V3 bias-based balancing confirmed; Switch loss alpha*N*sum f_i P_i from standard knowledge, not retrieved.
- [ ] [[Kolmogorov-Arnold Networks]]: critique details beyond Yu et al.
- [x] [[Flow Matching and Rectified Flow]]: reflow and recent large-model usage claims. **Checked:** rectified flow and reflow (Liu et al.) and its use in Stable Diffusion 3 (Esser et al. 2024) confirmed.
- [x] [[Spiking Neural Networks]]: surrogate-gradient forms and energy claims. **Checked:** surrogate-gradient learning (Neftci et al. 2019) and SuperSpike fast-sigmoid derivative 1/(beta|x|+1)^2 confirmed; energy claims unchecked.

## 09 Application Domains
- [ ] [[Chain-of-Thought and Reasoning Models]], [[RLHF]] (GRPO), [[Direct Preference Optimization and Variants]]: fast-moving; verify against current papers. _Partial: GRPO mechanism (group-standardized advantages, no value model) confirmed; others open._ _Also confirmed: DPO loss and cancellation of the partition function._ _Also confirmed: process reward models (Lightman et al. 2023, ICLR 2024)._ _Also confirmed: self-consistency (Wang et al., ICLR 2023; e.g. PaLM-540B GSM8K 56.5% to 74.4%)._
- [x] [[LLM Evaluation]]: pass@k estimator and benchmark descriptions. **Checked:** pass@k unbiased estimator 1 - C(n-c,k)/C(n,k) confirmed; benchmark descriptions unchecked.
- [ ] [[Object Detection]], [[3D Vision and Neural Rendering]]: metric definitions and Gaussian-splatting details. _Partial: Gaussian splatting basics (anisotropic Gaussians, tile-based sorted alpha blending) confirmed; spherical harmonics and density-control thresholds open._
- [x] [[Speech Recognition]]: CTC/RNN-T formulations. **Checked:** CTC blank-and-collapse rule and RNN-T as a CTC generalization with a prediction network over non-blank labels confirmed.
- [x] [[Parameter-Efficient Fine-Tuning]]: LoRA hyperparameter conventions. **Checked:** LoRA: delta W = (alpha/r) B A, B initialized to zero, A Gaussian, confirmed.

## 10 Reinforcement Learning
- [x] [[Proximal Policy Optimization]]: the implementation-detail list against the 37-details post. **Checked:** checked against the 37-details post: advantage normalization per minibatch, orthogonal init (policy std 0.01), Adam eps 1e-5, LR annealing, grad clip 0.5, value clipping of doubtful benefit all confirmed; KL early stop moved to optional.
- [ ] [[Trust Region Methods]]: monotonic-improvement bound constants (paper uses a total-variation term, converted via Pinsker).
- [ ] [[Offline RL]]: CQL regularizer form, IQL description. _Partial: CQL and IQL descriptions are consistent with sources found, exact equations not retrieved._ _Also: CQL shape (push down Q on policy actions, favor dataset actions, scaled by alpha) matches the paper abstract; exact expression not retrieved._
- [x] [[Imitation Learning and Inverse RL]]: compounding-error bound. **Checked:** Ross and Bagnell 2010 quadratic compounding bound (T^2 epsilon) confirmed; DAgger linear-in-T claim confirmed qualitatively.
- [x] [[Reward Shaping and Specification]]: potential-based telescoping argument. **Checked:** verified numerically: with F = gamma Phi(s') - Phi(s) the shaped optimal Q equals Q - Phi(s) exactly and the greedy policy is unchanged.

## 11 Learning Paradigms
- [x] [[Positive-Unlabeled Learning]]: unbiased risk estimator and nnPU correction. **Checked:** nnPU max(0,.) with gradient correction confirmed; exact update equations not retrieved.
- [x] [[Meta-Learning]]: MAML objective as written. **Checked:** MAML meta-gradient (I - alpha H) times the post-adaptation gradient verified against finite differences on quadratic tasks.
- [x] [[Domain Generalization]]: IRM statements and critique attribution. **Checked:** IRMv1 penalty (squared gradient w.r.t. a fixed scalar classifier w = 1.0) and Rosenfeld et al. critique confirmed.
- [x] [[Knowledge Distillation]]: temperature scaling factor T^2. **Checked:** gradient of the temperature-softened KL scales as 1/T^2 (T^2 times the gradient norm is about constant for T >= 2), confirming the T^2 factor.

## 12 Data and Features
- [x] [[Sample Size and Dimensionality Heuristics]]: events-per-variable guidance and its later critiques. **Checked:** 10 EPV confirmed as Peduzzi 1996 heuristic, disputed since; Riley et al. criteria confirmed.
- [x] [[Dataset Shift Taxonomy]]: label-shift identity with the confusion matrix. **Checked:** label-shift identity mu_yhat = C q (so q = C^{-1} mu_yhat) verified numerically.
- [x] [[Handling Class Imbalance]]: SMOTE critique and prior-correction formula. **Checked:** SMOTE critique confirmed (Elor and Averbuch-Elor 2022: balancing helps weak classifiers, threshold tuning preferred, random oversampling about as good as SMOTE for strong ones) and cited; prior-correction formula is the standard odds rescaling.
- [x] [[Label Noise and Annotation Quality]]: kappa interpretation bands. **Checked:** Landis-Koch kappa bands confirmed (opinion-based, not universal).

## 13 Evaluation and Metrics
- [x] [[Probabilistic Scoring Rules]]: Brier decomposition conditions. **Checked:** Brier = reliability - resolution + uncertainty verified numerically; exact when forecasts are constant within bins.
- [x] [[Statistical Comparison of Models]]: Nadeau-Bengio correction factor and McNemar continuity correction.test/n_train) confirmed; McNemar correction open._ **Checked:** Nadeau-Bengio factor confirmed earlier; McNemar continuity-corrected chi-square (|b-c|-1)^2/(b+c) tracks the exact binomial test (p 0.018 vs 0.017 in a test case).
- [ ] [[Ranking Metrics]]: DCG gain/discount conventions.
- [ ] [[Calibration]]: ECE definition and recalibration-method descriptions.

## 14 Diagnosing Model Performance
- [x] [[Update-to-Weight Ratio]]: the 1e-3 heuristic is folklore; no primary source. **Checked:** no primary source found; note now states it is folklore from CS231n and not a published study.
- [ ] [[Gradient Checking]]: relative-error thresholds.
- [ ] [[Distribution Shift Detection]]: PSI thresholds (convention, now caveated).
- [x] [[Mixed Precision Failures]], [[Transformer Failure Modes]]: recent claims on massive activations and attention sinks. **Checked:** massive activations (Sun et al., COLM 2024) and attention sinks (Xiao et al., ICLR 2024) confirmed.

## 15 Trustworthy ML
- [ ] [[Differential Privacy]]: DP-SGD accounting statements, subsampling amplification. _Partial: Gaussian mechanism and moments accountant confirmed; the Poisson-subsampling amplification formula log(1+q(e^eps-1)) is standard (Balle et al. 2018) but was not retrievable._
- [ ] [[Conformal Prediction]]: coverage upper bound and conditions. _Partial: split-conformal quantile level and lower bound confirmed; upper bound form 1-alpha+1/(n+1) not retrieved._
- [x] [[Mechanistic Interpretability]]: sparse-autoencoder claims (fast-moving). **Checked:** SAE basics (Bricken et al. 2023; Templeton et al. 2024, up to 34M features) confirmed; interpretability-of-features debates remain open.
- [x] [[Adversarial Training and Certified Robustness]]: robust-overfitting and TRADES details. **Checked:** robust overfitting and early stopping (Rice et al.) confirmed; TRADES trade-off confirmed, KL form from background knowledge.
- [ ] [[AI Safety and Alignment Basics]]: framing claims; opinion-adjacent.

## 16 Systems and MLOps
- [x] [[Training Cost and Compute Estimation]]: MFU ranges and the worked example's assumptions. **Checked:** MFU range corrected: published large runs are about 30-50% (PaLM 540B 46.2%); worked-example arithmetic recomputed.
- [x] [[Model Pipeline and Tensor Parallelism]]: pipeline-bubble formula and Megatron partitioning description. **Checked:** Megatron column/row MLP split with one all-reduce per block and the (p-1)/(m+p-1) bubble approximation confirmed.
- [x] [[Distributed Training Communication]]: ring all-reduce volume and example timing. **Checked:** ring all-reduce volume 2(K-1)/K of the message and the 40 ms example (2 GB at 100 GB/s) recomputed.
- [x] [[Roofline Model]]: example hardware numbers are illustrative only. **Checked:** ridge point 300 TFLOP/s / 2 TB/s = 150 FLOP/byte recomputed; hardware figures are illustrative.
- [x] [[Model Compression]]: GPTQ/AWQ/SmoothQuant descriptions. **Checked:** GPTQ (second-order, column-wise error compensation), AWQ (activation-aware protection of salient channels) and SmoothQuant (migrating activation outliers to weights) descriptions confirmed.

## Systematic checks (all sections)
- [ ] Every "(Author Year)" attribution: confirm the year and that the claim belongs to that paper.
- [ ] Every numeric rule of thumb: confirm a source exists or mark it as folklore.
- [ ] Every claim about a "recent" method (2023 onward): confirm it still holds.
- [ ] Replace shorthand citations with full references where the vault will be shared.

## Links
Related: [[Master Plan]], [[Conventions]].
