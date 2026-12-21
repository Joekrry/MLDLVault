---
tags: [moc]
---

# Application Domains

NLP and LLMs, vision, audio, time series, recommenders, tabular and multimodal learning.

Progress: 42 of 42 notes written. `[x]` = written, `[ ]` = planned.

Back to [[Home]] | [[Master Plan]]

## NLP and LLMs

- [x] [[Text Preprocessing and Tokenization]] - BPE, WordPiece, Unigram, byte-level
- [x] [[Word Embeddings]] - word2vec, GloVe, fastText
- [x] [[Language Modeling]] - n-gram, perplexity, autoregressive objective
- [x] [[Masked Language Modeling and BERT]] - objectives, variants
- [x] [[Pretraining Objectives]] - span corruption, prefix LM, next-token prediction
- [x] [[Scaling Laws]] - Kaplan, Chinchilla, compute-optimal training
- [x] [[Emergent Abilities and Their Critiques]] - metric artifacts
- [x] [[Fine-tuning and Instruction Tuning]] - supervised fine-tuning, data format
- [x] [[Parameter-Efficient Fine-Tuning]] - LoRA, QLoRA, adapters, prompt tuning
- [x] [[Reward Models and Preference Data]] - Bradley-Terry, label noise
- [x] [[RLHF]] - reward modeling, PPO, KL penalty
- [x] [[Direct Preference Optimization and Variants]] - derivation, comparison with RLHF
- [x] [[Prompting and In-Context Learning]] - few-shot, mechanisms
- [x] [[Chain-of-Thought and Reasoning Models]] - verifiers, test-time compute
- [x] [[Retrieval-Augmented Generation]] - retrievers, chunking, failure modes
- [x] [[Decoding Strategies]] - greedy, beam, top-k, top-p, temperature, speculative decoding
- [x] [[KV Cache and Inference Optimization]] - memory cost, batching, paged attention
- [x] [[Hallucination and Factuality]] - causes, mitigation, measurement
- [x] [[LLM Evaluation]] - benchmarks, contamination, LLM-as-judge
- [x] [[Tool Use and Agents]] - function calling, planning loops
- [x] [[Classic NLP Tasks and Metrics]] - NER, translation and BLEU, summarization and ROUGE, QA

## Computer Vision

- [x] [[Image Classification Pipeline]] - preprocessing, training recipes, test-time augmentation
- [x] [[Object Detection]] - R-CNN family, YOLO, DETR, anchors, NMS, mAP
- [x] [[Semantic and Instance Segmentation]] - FCN, Mask R-CNN, panoptic
- [x] [[Self-Supervised Vision]] - SimCLR, MoCo, BYOL, DINO, MAE
- [x] [[CLIP and Vision-Language Models]] - contrastive pretraining, zero-shot transfer
- [x] [[Video Understanding]] - 3D CNNs, temporal attention
- [x] [[3D Vision and Neural Rendering]] - NeRF, Gaussian splatting
- [x] [[Other Vision Tasks]] - pose estimation, OCR, depth estimation

## Audio and Speech

- [x] [[Audio Signal Processing Basics]] - sampling, STFT, mel spectrograms, MFCC
- [x] [[Speech Recognition]] - CTC, RNN-T, attention models
- [x] [[Text-to-Speech and Audio Generation]] - vocoders, codec language models

## Time Series

- [x] [[Time Series Forecasting with ML]] - windowing, backtesting, leakage
- [x] [[Deep Time Series Models]] - DeepAR, N-BEATS, TFT, PatchTST
- [x] [[Anomaly Detection in Time Series]] - reconstruction and forecasting residuals

## Recommender Systems

- [x] [[Collaborative Filtering and Matrix Factorization]] - ALS, implicit feedback
- [x] [[Two-Tower and Retrieval Models]] - candidate generation, negative sampling
- [x] [[Learning to Rank]] - pointwise, pairwise, listwise, LambdaRank
- [x] [[Bias in Recommender Feedback]] - exposure and position bias, counterfactual evaluation
- [x] [[Cold Start and Exploration]] - bandit approaches

## Tabular and Multimodal

- [x] [[Deep Learning for Tabular Data]] - TabNet, FT-Transformer, why GBDTs often win
- [x] [[Multimodal Fusion]] - early, late, cross-attention fusion
