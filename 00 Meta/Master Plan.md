---
tags: [meta, plan]
status: complete
---

# Master Plan

## Goal

One vault that documents machine learning and deep learning at the level needed to derive, implement and debug each method: the maths, the assumptions, the variants, and the checks that tell you why a model performs badly.

## What this plan covers

17 content sections, 486 planned concept notes. Each section index ([[Home]]) lists every note with a one-line scope. The set reflects established ML and DL topics as of mid-2026; new methods are added to the relevant section as they become standard.

## Structure

| Section | Scope | Notes | Written |
|---|---|---|---|
| [[MOC - Mathematical Foundations\|01 Mathematical Foundations]] | Linear algebra, calculus, probability, statistics, information theory and numerical computing: every tool the rest of the vault uses. | 62 | 62 |
| [[MOC - Learning Theory\|02 Learning Theory]] | Why and when learning generalizes: risk, bias-variance, PAC, VC, Rademacher, PAC-Bayes, double descent, NTK, implicit regularization. | 25 | 25 |
| [[MOC - Classical Supervised ML\|03 Classical Supervised ML]] | Linear and generalized linear models, kernel methods, SVMs, GPs, trees, bagging, boosting and other non-deep supervised methods. | 32 | 32 |
| [[MOC - Unsupervised Learning\|04 Unsupervised Learning]] | Clustering, dimensionality reduction, density estimation, anomaly detection, topic models. | 24 | 24 |
| [[MOC - Probabilistic Models and Inference\|05 Probabilistic Models and Inference]] | Graphical models, HMMs, state-space models, EM, variational inference, MCMC, Bayesian deep learning. | 17 | 17 |
| [[MOC - Optimization\|06 Optimization]] | First- and second-order optimizers, schedules, loss landscapes, large-batch training, hyperparameter search. | 27 | 27 |
| [[MOC - Deep Learning Fundamentals\|07 Deep Learning Fundamentals]] | Backpropagation, activations, losses, initialization, normalization, regularization, training-loop mechanics. | 24 | 24 |
| [[MOC - Architectures\|08 Architectures]] | CNNs, RNNs, attention and transformers, GNNs, generative models (VAE, GAN, flows, diffusion) and others. | 57 | 57 |
| [[MOC - Application Domains\|09 Application Domains]] | NLP and LLMs, vision, audio, time series, recommenders, tabular and multimodal learning. | 42 | 42 |
| [[MOC - Reinforcement Learning\|10 Reinforcement Learning]] | MDPs, value and policy methods, deep RL, model-based and offline RL, imitation, multi-agent RL. | 22 | 22 |
| [[MOC - Learning Paradigms\|11 Learning Paradigms]] | Semi-, self- and weakly supervised learning, transfer, meta, continual, federated learning, distillation, causal ML. | 18 | 18 |
| [[MOC - Data and Features\|12 Data and Features]] | Splits, leakage, missing data, encoding, feature engineering and selection, imbalance, label noise, dataset shift. | 16 | 16 |
| [[MOC - Evaluation and Metrics\|13 Evaluation and Metrics]] | Metrics for every task, calibration, cross-validation, significance testing, A/B tests, benchmark pitfalls. | 17 | 17 |
| [[MOC - Diagnosing Model Performance\|14 Diagnosing Model Performance]] | Systematic diagnosis: bias-variance, learning curves, optimization failures, data problems, architecture-specific failure modes. | 54 | 54 |
| [[MOC - Trustworthy ML\|15 Trustworthy ML]] | Interpretability, uncertainty, robustness, fairness, privacy, safety. | 20 | 20 |
| [[MOC - Systems and MLOps\|16 Systems and MLOps]] | GPU performance, distributed training, memory, compression, serving, monitoring, reproducibility. | 19 | 19 |
| [[MOC - Reference and Practice\|17 Reference and Practice]] | Notation, glossary, cheatsheets, derivation index, reading list, code recipes, exercises. | 10 | 10 |

Total: 486 planned, 486 written.

## Cross-cutting depth requirements

- **Maths**: derivations from first principles for losses, gradients, closed forms and update rules.
- **Diagnosis**: every method note ends with failure modes and how to detect them; [[MOC - Diagnosing Model Performance]] collects the cross-method procedures.
- **Theory to practice**: each theoretical result states what it implies for model building.
- **Evidence**: empirical claims cite sources; contested claims say so.

## Suggested build order

1. Diagnostics-first core: sections 14, 13, 07, 06 (practical failure analysis, metrics, backprop, optimizers).
2. Foundations: sections 01, 02 (maths and theory the rest depends on).
3. Methods: sections 03, 04, 05, then 08, 09, 10, 11.
4. Supporting: sections 12, 15, 16.
5. Reference: section 17 assembled from the notes above (notation, glossary, cheatsheets, derivation index).

## Reading order for a learner

01 Mathematical Foundations, 02 Learning Theory, 03 Classical Supervised ML, 06 Optimization, 07 Deep Learning Fundamentals, 08 Architectures, then 13 and 14 alongside everything else.

## First batch (written)

- [[Maximum Likelihood Estimation]] (01)
- [[Bias-Variance Tradeoff]] (02)
- [[Regularization as MAP Estimation]] (03)
- [[Adam and AdamW]] (06)
- [[Backpropagation]] (07)
- [[Vanishing and Exploding Gradients]] (07)
- [[Learning Curves]] (14)
- [[Model Performance Diagnosis Flowchart]] (14)
- [[Training Debugging Playbook]] (14)

## Second batch (written)

- [[Underfitting Playbook]] (14)
- [[Overfitting Playbook]] (14)
- [[Loss Not Decreasing]] (14)
- [[NaN and Inf Losses]] (14)
- [[Train-Test Mismatch]] (14)
- [[Reproducibility and Seed Variance]] (14)
- [[Loss Spikes and Instability]] (14)
- [[Learning Rate Diagnosis]] (14)

## Third batch (written)

- [[Establishing Baselines and Bayes Error Estimates]] (14)
- [[Bias-Variance Diagnosis in Practice]] (14)
- [[Validation Curves]] (14)
- [[Train-Validation-Test Gap Interpretation]] (14)

## Fourth batch (written)

All 17 notes of [[MOC - Evaluation and Metrics]] (13).

## Fifth batch (written)

All 24 notes of [[MOC - Deep Learning Fundamentals]] (07).

## Sixth batch (written)

All 27 notes of [[MOC - Optimization]] (06).

## Seventh batch (written)

All 62 notes of [[MOC - Mathematical Foundations]] (01).

## Eighth batch (written)

All 25 notes of [[MOC - Learning Theory]] (02).

## Ninth batch (written)

All 32 notes of [[MOC - Classical Supervised ML]] (03).

## Tenth batch (written)

All 24 notes of [[MOC - Unsupervised Learning]] (04).

## Eleventh batch (written)

All 17 notes of [[MOC - Probabilistic Models and Inference]] (05).

## Twelfth batch (written)

All 57 notes of [[MOC - Architectures]] (08).

## Thirteenth batch (written)

All 42 notes of [[MOC - Application Domains]] (09).

## Fourteenth batch (written)

Remaining 39 notes of [[MOC - Diagnosing Model Performance]] (14); section complete.

## Fifteenth batch (written)

All 16 notes of [[MOC - Data and Features]] (12).

## Sixteenth batch (written)

All 18 notes of [[MOC - Learning Paradigms]] (11).

## Seventeenth batch (written)

All 22 notes of [[MOC - Reinforcement Learning]] (10).

## Eighteenth batch (written)

All 20 notes of [[MOC - Trustworthy ML]] (15).

## Nineteenth batch (written)

All 19 notes of [[MOC - Systems and MLOps]] (16).

## Twentieth batch (written)

All 10 notes of [[MOC - Reference and Practice]] (17). The vault's 486 planned notes are now written.

## Verification log

A human review checklist of the highest-risk remaining claims, per section, is in [[Review Checklist]].

All notes were first written from memory. A targeted web check (December 2026) covered the claims flagged as weakest. Everything else remains unverified and should be checked against primary sources before formal citation.

**Corrected after checking:** the Dziugaite-Roy PAC-Bayes bound on binarized MNIST (16.1%, range 16 to 22%, not 20 to 40%; [[PAC-Bayes Bounds]]); the Pope et al. intrinsic-dimension figures (ImageNet about 26 to 43; [[Manifold Hypothesis]]); the hallucination citation (Kalai, Nachum, Vempala, Zhang 2025; [[Hallucination and Factuality]]).

**Confirmed against sources:** Whisper 680,000 hours ([[Speech Recognition]]); Gekhman et al. 2024 and Qi et al. 2023 ([[LLM Fine-tuning Failure Modes]]); Kim et al. 2022 point-adjust critique ([[Anomaly Detection in Time Series]]); Xin et al. 2022 ([[Multi-task Learning]]); Wu et al. 2021 ([[Curriculum Learning]]); Yu et al. 2024 KAN comparison ([[Kolmogorov-Arnold Networks]]); Muennighoff et al. repeated data up to about 4 epochs ([[Scaling Laws]]); Korthikanti activation formula ([[Gradient Checkpointing and Memory Accounting]]); Hopfield capacity about 0.138N ([[Hopfield Networks and Associative Memory]]); Saxe et al. 2018 ([[Information Bottleneck]]); Shumailov et al. 2024 ([[Synthetic Data]]); Gaussian-mechanism noise formula for epsilon in (0,1) ([[Differential Privacy]]); Cohen et al. edge of stability ([[Edge of Stability]]); Tschannen et al. 2020 ([[Contrastive Learning]]); Hubinger et al. 2024 ([[Data Poisoning and Backdoors]]); arXiv IDs for Lion, muP, Goodhart variants, McCandlish and Choi et al.

**Second pass, confirmed:** ZeRO per-stage memory formulas ([[ZeRO and FSDP]]); FP8 E4M3 max 448 and E5M2 max 57,344 ([[Mixed Precision Training]]); Chinchilla 70B on 1.4T tokens versus Gopher 280B on 300B, and the roughly 20 tokens-per-parameter rule of thumb ([[Scaling Laws]]); Kaplan exponents 0.076 and 0.095; QLoRA 65B on a single 48 GB GPU ([[Parameter-Efficient Fine-Tuning]]); ResNet-50 at 80.4% top-1 with an improved recipe ([[Image Classification Pipeline]]); FlashAttention 2 to 4 times speedup ([[Attention Complexity and Efficient Attention]]). **Caveated:** PSI thresholds 0.1 and 0.25 are a credit-scoring convention without formal statistical basis ([[Distribution Shift Detection]]). **Third pass, confirmed:** Kleinberg et al. and Chouldechova impossibility results ([[Fairness Definitions and Metrics]]); Hardt et al. post-processing for equalized odds ([[Bias Mitigation]]); Cohen et al. smoothing radius (full form sigma/2 times the difference of inverse-normal-CDF terms, reducing to sigma times the inverse CDF of the top-class probability when p_B = 1 - p_A; [[Adversarial Training and Certified Robustness]]); Abadi et al. moments accountant ([[Differential Privacy]]); Carlini et al. 2021 GPT-2 extraction ([[Privacy Attacks]]). **Corrected/refined:** Recht et al. 2019 accuracy drops are 3 to 15 points on CIFAR-10 and 11 to 14 on ImageNet ([[Benchmark Design and Test Set Reuse]]); Northcutt et al. label-error average is about 3.3% (3.4% in the first preprint; [[Label Noise Diagnosis]]); Hooker et al. 2019 concerns long-tail examples, and pruning hurts more than quantization ([[Model Compression]]). **Caveated:** the TRPO monotonic-improvement constant (the paper uses 4*epsilon*gamma/(1-gamma)^2 times a total-variation term, converted to KL by Pinsker's inequality; [[Trust Region Methods]]). **Not retrieved:** Lee et al. 2022 deduplication paper (believed ACL 2022).

**Reading list spot-check:** bibliographic details confirmed for Freund and Schapire 1997 (JCSS 55), Dwork et al. 2006 (TCC), Hoffman et al. 2013 (JMLR 14), Neal 2011 (Handbook of MCMC, chapter 5), Silver et al. 2016 (Nature) and 2017 (AlphaZero preprint, Science 2018), Vapnik and Chervonenkis 1971, Bartlett and Mendelson 2002 (JMLR 3), Friedman 2001 (Annals of Statistics 29), Belkin et al. 2019 (PNAS; title corrected to include "classical"), Rombach et al. 2022 (CVPR), Northcutt et al. 2021 (JAIR 70), Geirhos et al. 2020 (Nature Machine Intelligence). Not retrievable in search but believed correct: Cortes and Vapnik 1995, Lipman et al. 2023 (ICLR). The remaining roughly 80 entries are well-known works cited from memory and were not individually checked.

**Checklist pass:** 13 items of [[Review Checklist]] were checked and ticked (Muon, DeepNorm, MoE balancing, pass@k, PPO implementation details, nnPU, EPV guidance, kappa bands, PAC-Bayes statement, NN VC bounds, benign overfitting, Megatron and pipeline bubble, BatchNorm interpretation) and 6 more partly checked; the PPO early-stopping claim was demoted to optional and the PAC-Bayes attribution reworded. 71 items remain open.

**Second checklist pass:** a further 11 items were ticked (Edge of Stability threshold for Adam, 38/eta at beta1 = 0.9, now in the note; position interpolation, NTK-aware scaling and YaRN; UMAP formulas; LDA collapsed Gibbs; Isolation Forest score; Johnson-Lindenstrauss bound; HMC step-size scaling and 0.651 optimal acceptance; cold posterior; LoRA parametrization; robust overfitting; SAE basics) and 6 partly checked (Lion, Lasso irrepresentable condition, XGBoost gain, MCMC 0.234, DPO, Gaussian splatting). Also confirmed: speculative decoding 2 to 3 times speedup on T5-XXL with identical outputs ([[Decoding Strategies]]); Kaplan compute-efficient exponent 0.050 ([[Scaling Laws]]). The Scaling Laws note now records that later work (Porian et al. 2024) attributes much of the Kaplan-Chinchilla disagreement to warmup and embedding-compute accounting. 60 checklist items remain open.

**Third checklist pass:** 17 more items ticked. Verified by computation or simulation: Marchenko-Pastur edges, Gaussian singular-value range, BBP spike behavior, Cheeger inequality (60 random graphs), the 15.7 power coefficient, Brier decomposition, potential-based shaping invariance, the label-shift identity, ring all-reduce arithmetic, roofline ridge point, and the early-stopping/ridge filter correspondence. Confirmed by sources: massive activations and attention sinks, GPTQ/AWQ/SmoothQuant, CatBoost ordered boosting, rectified flow in Stable Diffusion 3, mean-field and NTK attributions, IRM and its critique, the quadratic compounding error of behavior cloning. 43 checklist items remain open.

**Fourth checklist pass:** 15 more items ticked and 4 partly checked. Verified by computation: float format constants, the temperature-squared factor in distillation, the MAML meta-gradient, McNemar's corrected statistic, Chinese-restaurant-process growth, the GP/kernel-ridge equivalence, the Cover-Hart inverse bound. Confirmed by sources: RAdam and LAMB, rewinding for lottery tickets, Miller-Harrison inconsistency, SMOTE critique (Elor and Averbuch-Elor 2022), CTC/RNN-T, surrogate gradients, Kearns-Valiant, PRMs and self-consistency, ADF/KPSS nulls. Corrections made: MFU in published large runs is about 30 to 50 percent, not 30 to 60 (PaLM 540B reported 46.2 percent; [[GPU Architecture and Performance Basics]], [[Complexity and FLOP Counting]], [[Training Cost and Compute Estimation]]); the Dirichlet-process cluster-count claim was reworded to the actual inconsistency result ([[Nonparametric Bayes]]); the update-to-weight ratio is now marked as folklore ([[Update-to-Weight Ratio]]). 27 checklist items remain open (4 are the systematic checks).

**Still unconfirmed:** exact DP-SGD subsampling-amplification expressions ([[Differential Privacy]]), the conformal upper coverage bound ([[Conformal Prediction]]), the one-dimensional 0.44 acceptance rate ([[MCMC]]).

## Section outlines

### 01 Mathematical Foundations

**Linear Algebra**: Vectors and Vector Spaces; Matrices and Linear Maps; Norms and Inner Products; Orthogonality and Projections; Determinants and Inverses; Eigendecomposition; Singular Value Decomposition; Positive Definite Matrices; Matrix Calculus; Tensors and Einsum; Matrix Factorizations; Condition Number and Numerical Linear Algebra; Random Matrices; Graph Linear Algebra

**Calculus and Analysis**: Limits Continuity and Differentiability; Multivariable Calculus; Chain Rule and Computational Graphs; Taylor Expansion; Integration and Change of Variables; Convex Sets and Functions; Constrained Optimization and Duality; Calculus of Variations; Differential Equations Basics

**Probability**: Probability Axioms and Conditioning; Random Variables and Distributions; Expectation Variance and Covariance; Common Discrete Distributions; Common Continuous Distributions; Multivariate Gaussian; Exponential Family; Bayes Theorem and Conjugate Priors; Law of Large Numbers and CLT; Concentration Inequalities; Stochastic Processes; Sampling Methods; Monte Carlo Estimation; Copulas and Dependence

**Statistics**: Estimators Bias and Consistency; Maximum Likelihood Estimation; Maximum A Posteriori and Bayesian Inference; Fisher Information and Cramer-Rao Bound; Hypothesis Testing and p-values; Confidence and Credible Intervals; Bootstrap and Resampling; Multiple Testing Corrections; Statistical Power and Sample Size; Regression Diagnostics; Causal Inference Basics; Time Series Statistics

**Information Theory**: Entropy and Cross-Entropy; KL Divergence; Mutual Information; f-Divergences and Jensen-Shannon; Wasserstein and Optimal Transport; Minimum Description Length and Compression; Information Bottleneck; Maximum Entropy Principle

**Numerical Computing**: Floating Point Arithmetic; Numerical Stability Tricks; Automatic Differentiation; Complexity and FLOP Counting; Pseudo-Random Numbers and Reproducibility

### 02 Learning Theory

Supervised Learning Formalism; Bayes Optimal Predictor and Irreducible Error; Generalization Gap; Bias-Variance Tradeoff; No Free Lunch Theorem; Inductive Bias and Occam Razor; PAC Learning; VC Dimension; Rademacher Complexity; Uniform Convergence and Generalization Bounds; Structural Risk Minimization; Stability and Generalization; PAC-Bayes Bounds; Margin Theory; Surrogate Losses and Calibration; Double Descent and Interpolation; Benign Overfitting; Implicit Regularization; Neural Tangent Kernel and Lazy Training; Mean-Field Theory of Neural Networks; Universal Approximation Theory; Online Learning and Regret; Computational Complexity of Learning; Curse of Dimensionality; Manifold Hypothesis

### 03 Classical Supervised ML

**Linear Models**: Linear Regression; Ridge Regression; Lasso and Sparsity; Elastic Net; Regularization as MAP Estimation; Logistic Regression; Softmax Regression; Generalized Linear Models; Perceptron; Polynomial Regression and Basis Expansion; Splines and GAMs; Quantile and Robust Regression; Linear and Quadratic Discriminant Analysis; Naive Bayes

**Instance and Kernel Methods**: k-Nearest Neighbors; Kernel Trick and Mercer Theorem; Support Vector Machines; Kernel Ridge Regression; Support Vector Regression; Gaussian Processes; Radial Basis Function Networks

**Trees and Ensembles**: Decision Trees; Bagging and Variance Reduction; Random Forests; AdaBoost; Gradient Boosting; XGBoost LightGBM CatBoost; Stacking and Blending; Ensemble Diversity Theory

**Other Supervised Topics**: Multiclass and Multilabel Strategies; Structured Prediction; Survival Analysis

### 04 Unsupervised Learning

**Clustering**: k-Means and k-Means++; Gaussian Mixture Models and EM; Hierarchical Clustering; DBSCAN and HDBSCAN; Spectral Clustering; Mean Shift; Clustering Evaluation; Choosing the Number of Clusters

**Dimensionality Reduction**: Principal Component Analysis; Probabilistic PCA and Factor Analysis; Kernel PCA; Independent Component Analysis; t-SNE; UMAP; Isomap LLE and MDS; Random Projections and Johnson-Lindenstrauss; Nonnegative Matrix Factorization; Sparse Coding and Dictionary Learning

**Density and Anomaly**: Kernel Density Estimation; Isolation Forest; One-Class SVM; Local Outlier Factor; Topic Models; Association Rule Mining

### 05 Probabilistic Models and Inference

Bayesian Networks; Markov Random Fields; Factor Graphs and Belief Propagation; Hidden Markov Models; Kalman Filter and State-Space Models; Particle Filters; Expectation Maximization; Variational Inference; Stochastic Variational Inference; MCMC; Hamiltonian Monte Carlo; Langevin Dynamics; Bayesian Neural Networks; Bayesian Optimization; Hierarchical Bayesian Models; Nonparametric Bayes; Probabilistic Programming

### 06 Optimization

**Foundations**: Gradient Descent; Convergence Rates; Stochastic Gradient Descent; Mini-batch and Batch Size Effects; Momentum and Nesterov; Learning Rate Selection; Learning Rate Schedules; AdaGrad and RMSProp; Adam and AdamW; Adam Variants; Second-Order Methods; Quasi-Newton and L-BFGS; Preconditioned Optimizers; Conjugate Gradient; Coordinate Descent; Proximal Methods and ISTA; ADMM; Projected and Constrained Gradient Methods; Gradient Clipping

**Landscape and Generalization**: Loss Landscape Geometry; Flat versus Sharp Minima; Sharpness-Aware Minimization; Large Batch Training; Edge of Stability; Weight Averaging

**Search and Tuning**: Hyperparameter Optimization; Zeroth-Order and Evolutionary Optimization

### 07 Deep Learning Fundamentals

Multilayer Perceptrons; Backpropagation; Computational Graphs and Autodiff in Practice; Activation Functions; Regression Loss Functions; Classification Loss Functions; Ranking and Metric Learning Losses; Weight Initialization; Vanishing and Exploding Gradients; Batch Normalization; Layer Norm RMSNorm Group Norm Instance Norm; Weight and Spectral Normalization; Residual Connections; Dropout and Variants; Weight Decay in Deep Networks; Data Augmentation; Early Stopping; Label Smoothing; Stochastic Depth; Overparameterization and Lottery Ticket; Embeddings and Representations; Capacity and Parameter Counting; Training Loop Anatomy; Tensor Shapes and Broadcasting Pitfalls

### 08 Architectures

**Convolutional**: Convolution Operation; Pooling and Downsampling; CNN Backpropagation; Classic CNNs; Inception and Bottlenecks; ResNet and DenseNet; Depthwise Separable Convolutions and MobileNet; EfficientNet and Scaling; ConvNeXt; Transposed Convolution and Upsampling; U-Net; 1D and 3D Convolutions and TCNs

**Recurrent**: Recurrent Neural Networks; Backpropagation Through Time; LSTM; GRU; Bidirectional and Deep RNNs; Sequence-to-Sequence Models

**Attention and Transformers**: Attention Mechanism; Self-Attention and Multi-Head Attention; Positional Encodings; Transformer Encoder-Decoder; Decoder-only Transformers; Pre-LN versus Post-LN; Attention Complexity and Efficient Attention; Multi-Query and Grouped-Query Attention; Mixture of Experts; Vision Transformers; State Space Models and Mamba; Long Context Methods

**Graph**: Graph Neural Network Foundations; Graph Convolutional Networks; GraphSAGE and GAT; Graph Transformers; Over-smoothing and Over-squashing; Expressive Power and WL Test

**Generative**: Autoencoders; Variational Autoencoders; Generative Adversarial Networks; GAN Variants; Normalizing Flows; Autoregressive Generative Models; Energy-Based Models; Score Matching and Score-Based Models; Diffusion Models; Flow Matching and Rectified Flow; Latent Diffusion; Evaluating Generative Models

**Other**: Neural ODEs; Hopfield Networks and Associative Memory; Boltzmann Machines and RBMs; Memory-Augmented Networks; Siamese and Prototypical Networks; Hypernetworks; Neural Architecture Search; Kolmogorov-Arnold Networks; Spiking Neural Networks

### 09 Application Domains

**NLP and LLMs**: Text Preprocessing and Tokenization; Word Embeddings; Language Modeling; Masked Language Modeling and BERT; Pretraining Objectives; Scaling Laws; Emergent Abilities and Their Critiques; Fine-tuning and Instruction Tuning; Parameter-Efficient Fine-Tuning; Reward Models and Preference Data; RLHF; Direct Preference Optimization and Variants; Prompting and In-Context Learning; Chain-of-Thought and Reasoning Models; Retrieval-Augmented Generation; Decoding Strategies; KV Cache and Inference Optimization; Hallucination and Factuality; LLM Evaluation; Tool Use and Agents; Classic NLP Tasks and Metrics

**Computer Vision**: Image Classification Pipeline; Object Detection; Semantic and Instance Segmentation; Self-Supervised Vision; CLIP and Vision-Language Models; Video Understanding; 3D Vision and Neural Rendering; Other Vision Tasks

**Audio and Speech**: Audio Signal Processing Basics; Speech Recognition; Text-to-Speech and Audio Generation

**Time Series**: Time Series Forecasting with ML; Deep Time Series Models; Anomaly Detection in Time Series

**Recommender Systems**: Collaborative Filtering and Matrix Factorization; Two-Tower and Retrieval Models; Learning to Rank; Bias in Recommender Feedback; Cold Start and Exploration

**Tabular and Multimodal**: Deep Learning for Tabular Data; Multimodal Fusion

### 10 Reinforcement Learning

Markov Decision Processes; Bellman Equations; Dynamic Programming; Monte Carlo Methods in RL; Temporal Difference Learning; Q-Learning; Function Approximation and the Deadly Triad; DQN and Extensions; Exploration versus Exploitation; Multi-armed and Contextual Bandits; Policy Gradient Theorem; Actor-Critic Methods; Trust Region Methods; Proximal Policy Optimization; DDPG TD3 and SAC; Model-Based RL; Offline RL; Imitation Learning and Inverse RL; Multi-Agent RL; Hierarchical RL and Options; Reward Shaping and Specification; Sim-to-Real Transfer

### 11 Learning Paradigms

Semi-Supervised Learning; Self-Supervised Learning; Contrastive Learning; Non-Contrastive Self-Supervised Methods; Transfer Learning and Fine-tuning; Domain Adaptation; Domain Generalization; Multi-task Learning; Meta-Learning; Few-shot and Zero-shot Learning; Continual Learning and Catastrophic Forgetting; Active Learning; Weak Supervision and Noisy Labels; Curriculum Learning; Federated Learning; Knowledge Distillation; Positive-Unlabeled Learning; Causal Machine Learning

### 12 Data and Features

Data Collection and Sampling Bias; Train Validation Test Splits; Data Leakage; Missing Data; Feature Scaling and Normalization; Categorical Encoding; Feature Engineering; Feature Selection; Handling Class Imbalance; Outliers and Robust Preprocessing; Label Noise and Annotation Quality; Dataset Shift Taxonomy; Synthetic Data; Dataset Documentation and Versioning; Multicollinearity; Sample Size and Dimensionality Heuristics

### 13 Evaluation and Metrics

Classification Metrics; Confusion Matrix and Thresholding; ROC and AUC; Precision-Recall Curves and Average Precision; Multi-class Averaging; Regression Metrics; Ranking Metrics; Probabilistic Scoring Rules; Calibration; Cross-Validation; Confidence Intervals for Metrics; Statistical Comparison of Models; Offline versus Online Evaluation; Baselines and Human-Level Performance; Metric Selection and Business Alignment; Goodhart Law and Metric Gaming; Benchmark Design and Test Set Reuse

### 14 Diagnosing Model Performance

**Core Framework**: Model Performance Diagnosis Flowchart; Establishing Baselines and Bayes Error Estimates; Bias-Variance Diagnosis in Practice; Learning Curves; Validation Curves; Train-Validation-Test Gap Interpretation; Underfitting Playbook; Overfitting Playbook; Training Debugging Playbook

**Optimization Failures**: Loss Not Decreasing; NaN and Inf Losses; Loss Spikes and Instability; Gradient Pathology Diagnosis; Dead ReLUs and Saturated Units; Learning Rate Diagnosis; Batch Size and BatchNorm Pitfalls; Initialization Diagnosis; Gradient Checking; Activation and Gradient Monitoring; Update-to-Weight Ratio; Plateaus and Slow Convergence; Mixed Precision Failures

**Data-Related Problems**: Train-Test Mismatch; Leakage Detection; Label Noise Diagnosis; Distribution Shift Detection; Error Analysis and Slice Discovery; Subgroup Performance Gaps; Duplicate and Near-Duplicate Detection; Class Imbalance Failure Modes; Spurious Correlations and Shortcut Learning

**Model Behavior**: Calibration Failures; Overconfidence and OOD Behavior; Ablation Studies; Sanity Checks for Models; Capacity Probing; Representation Probing; Reproducibility and Seed Variance; Hyperparameter Sensitivity Analysis; When Metrics Disagree

**Architecture-Specific Failure Modes**: CNN Failure Modes; RNN Failure Modes; Transformer Failure Modes; GAN Training Failures; VAE Failure Modes; Diffusion Model Failure Modes; RL Failure Modes and Debugging; GNN Failure Modes; Tree Ensemble Failure Modes; SVM and Kernel Failure Modes; Clustering Failure Modes; Time Series Forecasting Failure Modes; LLM Fine-tuning Failure Modes; Production Degradation

### 15 Trustworthy ML

Interpretability Overview; Feature Importance and Permutation Importance; Partial Dependence and ICE; LIME; SHAP and Shapley Values; Gradient-Based Attribution; Attention as Explanation Debate; Mechanistic Interpretability; Concept-Based Explanations; Uncertainty Quantification; Conformal Prediction; Out-of-Distribution Detection; Adversarial Examples; Adversarial Training and Certified Robustness; Data Poisoning and Backdoors; Fairness Definitions and Metrics; Bias Mitigation; Privacy Attacks; Differential Privacy; AI Safety and Alignment Basics

### 16 Systems and MLOps

GPU Architecture and Performance Basics; Roofline Model; Mixed Precision Training; Gradient Checkpointing and Memory Accounting; Training Cost and Compute Estimation; Data Parallelism; Model Pipeline and Tensor Parallelism; ZeRO and FSDP; Distributed Training Communication; Efficient Data Loading; Profiling and Bottleneck Diagnosis; Model Compression; Inference Serving; Experiment Tracking and Reproducibility; ML Pipelines and Feature Stores; Model Deployment Patterns; Monitoring and Drift Detection; Training-Serving Skew; Technical Debt in ML Systems

### 17 Reference and Practice

Notation and Symbols; Glossary; Formula Cheatsheet; Key Derivations Index; Paper Reading List; Code Recipes; Exercises and Problem Sets; Debugging Cheatsheet; Hyperparameter Defaults Cheatsheet; Concept Question Bank
