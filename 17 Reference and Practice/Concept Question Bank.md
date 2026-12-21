---
tags: [reference, questions, self-test]
status: complete
---

# Concept Question Bank

Self-test questions by section; answer from memory, then check the linked note.

## Foundations
- Why is OLS equivalent to maximum likelihood under Gaussian noise? ([[Maximum Likelihood Estimation]])
- What is the rank-nullity theorem and why does it matter for $Ax=b$? ([[Matrices and Linear Maps]])
- Why does squaring the condition number make normal equations risky? ([[Condition Number and Numerical Linear Algebra]])
- State the law of total variance and give an ML use. ([[Expectation Variance and Covariance]])
- What does a p-value *not* tell you? ([[Hypothesis Testing and p-values]])
- Why are forward and reverse KL different in what they fit? ([[KL Divergence]])
- Why does log-sum-exp avoid overflow? ([[Numerical Stability Tricks]])

## Learning theory
- Decompose excess risk into estimation and approximation. ([[Supervised Learning Formalism]])
- What does VC dimension measure, and why are its bounds vacuous for deep nets? ([[VC Dimension]])
- What is the "free lunch" implication for model choice? ([[No Free Lunch Theorem]])
- Why can interpolating models still generalize? ([[Benign Overfitting]], [[Double Descent and Interpolation]])

## Classical ML and unsupervised
- Compare ridge and lasso geometrically and statistically. ([[Lasso and Sparsity]])
- Why can naive Bayes classify well with miscalibrated probabilities? ([[Naive Bayes]])
- How does bagging differ from boosting in bias/variance terms? ([[Bagging and Variance Reduction]], [[Gradient Boosting]])
- Why can the kernel trick avoid computing features? ([[Kernel Trick and Mercer Theorem]])
- What does EM guarantee, and what does it not? ([[Expectation Maximization]])
- Why shouldn't t-SNE cluster sizes be interpreted? ([[t-SNE]])

## Optimization and deep learning
- Why does momentum change the effective step size? ([[Momentum and Nesterov]])
- What is decoupled weight decay and why does Adam need it? ([[Adam and AdamW]])
- Why do residual connections ease optimization? ([[Residual Connections]])
- What does BatchNorm do at train vs eval time? ([[Batch Normalization]])
- Explain vanishing gradients in RNNs and two remedies. ([[Vanishing and Exploding Gradients]])
- Why scale attention logits? Why Pre-LN? ([[Attention Mechanism]], [[Pre-LN versus Post-LN]])
- What is posterior collapse in VAEs? ([[VAE Failure Modes]])
- Why does the GAN generator use the non-saturating loss? ([[Generative Adversarial Networks]])
- How does classifier-free guidance trade diversity for fidelity? ([[Diffusion Models]])

## Applications
- Why does RAG reduce but not eliminate hallucination? ([[Retrieval-Augmented Generation]])
- What does DPO optimize and what assumption does it use? ([[Direct Preference Optimization and Variants]])
- What biases affect click-based ranking labels? ([[Bias in Recommender Feedback]])
- Why do GBDTs often beat deep nets on tabular data? ([[Deep Learning for Tabular Data]])

## RL
- State the Bellman optimality equation and why value iteration converges. ([[Bellman Equations]])
- What is the deadly triad? ([[Function Approximation and the Deadly Triad]])
- Why subtract a baseline in policy gradients? ([[Policy Gradient Theorem]])
- Why does offline RL fail with standard off-policy algorithms? ([[Offline RL]])

## Practice and diagnosis
- List five sources of data leakage. ([[Data Leakage]])
- How do you decide between underfitting and overfitting from curves? ([[Learning Curves]])
- Why is accuracy misleading under imbalance and what replaces it? ([[Class Imbalance Failure Modes]])
- What does calibration mean and how is it fixed? ([[Calibration]])
- Compare covariate, prior and concept shift. ([[Dataset Shift Taxonomy]])
- When do metrics disagree and how do you resolve it? ([[When Metrics Disagree]])

## Trust and systems
- Why can't demographic parity, equalized odds and calibration all hold? ([[Fairness Definitions and Metrics]])
- What does $(\varepsilon,\delta)$-DP guarantee? ([[Differential Privacy]])
- Explain conformal prediction's guarantee and its limit. ([[Conformal Prediction]])
- Where does training memory go? ([[Gradient Checkpointing and Memory Accounting]])
- What is training-serving skew and how is it prevented? ([[Training-Serving Skew]])

## Links
Related: [[Exercises and Problem Sets]], [[Glossary]].
