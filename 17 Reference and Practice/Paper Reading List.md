---
tags: [reference, papers, reading]
status: complete
---

# Paper Reading List

Foundational and influential papers by topic. Citations are given from memory as author, year, short title; verify exact titles and venues before citing formally.

## Foundations and learning theory
- Valiant (1984). A theory of the learnable. ([[PAC Learning]])
- Vapnik and Chervonenkis (1971). Uniform convergence of relative frequencies. ([[VC Dimension]])
- Bartlett and Mendelson (2002). Rademacher and Gaussian complexities. ([[Rademacher Complexity]])
- Zhang et al. (2017). Understanding deep learning requires rethinking generalization. ([[Double Descent and Interpolation]])
- Belkin et al. (2019). Reconciling modern machine-learning practice and the classical bias-variance trade-off. (PNAS)
- Jacot et al. (2018). Neural tangent kernel. ([[Neural Tangent Kernel and Lazy Training]])
- Bousquet and Elisseeff (2002). Stability and generalization. ([[Stability and Generalization]])

## Classical ML
- Tibshirani (1996). Regression shrinkage and selection via the lasso. ([[Lasso and Sparsity]])
- Cortes and Vapnik (1995). Support-vector networks. ([[Support Vector Machines]])
- Breiman (2001). Random forests. ([[Random Forests]])
- Freund and Schapire (1997). A decision-theoretic generalization of on-line learning. ([[AdaBoost]])
- Friedman (2001). Greedy function approximation: a gradient boosting machine. ([[Gradient Boosting]])
- Chen and Guestrin (2016). XGBoost. ([[XGBoost LightGBM CatBoost]])
- Rasmussen and Williams (2006). Gaussian Processes for Machine Learning (book). ([[Gaussian Processes]])

## Probabilistic modeling
- Dempster, Laird, Rubin (1977). Maximum likelihood from incomplete data via the EM algorithm. ([[Expectation Maximization]])
- Blei, Ng, Jordan (2003). Latent Dirichlet allocation. ([[Topic Models]])
- Kingma and Welling (2014). Auto-encoding variational Bayes. ([[Variational Autoencoders]])
- Hoffman et al. (2013). Stochastic variational inference.
- Neal (2011). MCMC using Hamiltonian dynamics. ([[Hamiltonian Monte Carlo]])
- Kalman (1960). A new approach to linear filtering and prediction problems.

## Optimization and training
- Robbins and Monro (1951). A stochastic approximation method. ([[Stochastic Gradient Descent]])
- Kingma and Ba (2015). Adam. ([[Adam and AdamW]])
- Loshchilov and Hutter (2019). Decoupled weight decay regularization. ([[Weight Decay in Deep Networks]])
- Ioffe and Szegedy (2015). Batch normalization. ([[Batch Normalization]])
- Glorot and Bengio (2010); He et al. (2015). Initialization. ([[Weight Initialization]])
- Srivastava et al. (2014). Dropout. ([[Dropout and Variants]])
- Goyal et al. (2017). Accurate, large minibatch SGD. ([[Large Batch Training]])
- Cohen et al. (2021). Gradient descent at the edge of stability. ([[Edge of Stability]])
- Foret et al. (2021). Sharpness-aware minimization. ([[Sharpness-Aware Minimization]])

## Architectures
- LeCun et al. (1998). Gradient-based learning applied to document recognition. ([[Classic CNNs]])
- Krizhevsky et al. (2012). ImageNet classification with deep CNNs.
- He et al. (2016). Deep residual learning. ([[ResNet and DenseNet]])
- Hochreiter and Schmidhuber (1997). Long short-term memory. ([[LSTM]])
- Bahdanau et al. (2015). Neural machine translation by jointly learning to align and translate. ([[Attention Mechanism]])
- Vaswani et al. (2017). Attention is all you need. ([[Transformer Encoder-Decoder]])
- Dosovitskiy et al. (2021). An image is worth 16×16 words. ([[Vision Transformers]])
- Dao et al. (2022). FlashAttention. ([[Attention Complexity and Efficient Attention]])
- Gu and Dao (2023). Mamba. ([[State Space Models and Mamba]])
- Kipf and Welling (2017). Semi-supervised classification with GCNs. ([[Graph Convolutional Networks]])
- Goodfellow et al. (2014). Generative adversarial nets. ([[Generative Adversarial Networks]])
- Ho et al. (2020). Denoising diffusion probabilistic models. ([[Diffusion Models]])
- Rombach et al. (2022). High-resolution image synthesis with latent diffusion. ([[Latent Diffusion]])
- Lipman et al. (2023). Flow matching. ([[Flow Matching and Rectified Flow]])

## Language and vision applications
- Mikolov et al. (2013). word2vec. ([[Word Embeddings]]); Devlin et al. (2019). BERT. ([[Masked Language Modeling and BERT]]); Brown et al. (2020). GPT-3. ([[Prompting and In-Context Learning]])
- Kaplan et al. (2020); Hoffmann et al. (2022). Scaling laws and compute-optimal training. ([[Scaling Laws]])
- Hu et al. (2022). LoRA. ([[Parameter-Efficient Fine-Tuning]]); Ouyang et al. (2022). InstructGPT ([[RLHF]]); Rafailov et al. (2023). DPO ([[Direct Preference Optimization and Variants]]); Wei et al. (2022). Chain-of-thought prompting ([[Chain-of-Thought and Reasoning Models]]); Lewis et al. (2020). RAG ([[Retrieval-Augmented Generation]])
- Radford et al. (2021). CLIP. ([[CLIP and Vision-Language Models]]); Chen et al. (2020). SimCLR ([[Self-Supervised Vision]]); He et al. (2022). Masked autoencoders.
- Ren et al. (2015). Faster R-CNN; Carion et al. (2020). DETR ([[Object Detection]]); Mildenhall et al. (2020). NeRF ([[3D Vision and Neural Rendering]]).

## Reinforcement learning
- Sutton and Barto (2018). Reinforcement Learning: An Introduction (book). ([[Markov Decision Processes]])
- Mnih et al. (2015). Human-level control through deep RL. ([[DQN and Extensions]])
- Schulman et al. (2015, 2017). TRPO; PPO. ([[Proximal Policy Optimization]])
- Haarnoja et al. (2018). Soft actor-critic. ([[DDPG TD3 and SAC]])
- Silver et al. (2016, 2017). AlphaGo; AlphaZero; Schrittwieser et al. (2020). MuZero. ([[Model-Based RL]])
- Kumar et al. (2020). Conservative Q-learning. ([[Offline RL]])

## Trustworthy ML
- Szegedy et al. (2014); Goodfellow et al. (2015); Madry et al. (2018). Adversarial examples and training. ([[Adversarial Training and Certified Robustness]])
- Ribeiro et al. (2016). LIME; Lundberg and Lee (2017). SHAP. ([[SHAP and Shapley Values]])
- Guo et al. (2017). On calibration of modern neural networks. ([[Calibration]])
- Dwork et al. (2006). Calibrating noise to sensitivity (differential privacy); Abadi et al. (2016). Deep learning with differential privacy. ([[Differential Privacy]])
- Kleinberg et al. (2017); Chouldechova (2017). Fairness impossibility. ([[Fairness Definitions and Metrics]])
- Geirhos et al. (2020). Shortcut learning in deep neural networks. ([[Spurious Correlations and Shortcut Learning]])
- Northcutt et al. (2021). Confident learning; pervasive label errors. ([[Label Noise Diagnosis]])

## Systems
- Rajbhandari et al. (2020). ZeRO. ([[ZeRO and FSDP]]); Shoeybi et al. (2019). Megatron-LM ([[Model Pipeline and Tensor Parallelism]]); Micikevicius et al. (2018). Mixed precision training ([[Mixed Precision Training]]); Sculley et al. (2015). Hidden technical debt in ML systems ([[Technical Debt in ML Systems]]).

## Links
Related: [[Key Derivations Index]], [[Concept Question Bank]].
