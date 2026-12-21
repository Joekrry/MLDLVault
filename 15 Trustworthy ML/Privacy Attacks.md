---
tags: [trustworthy-ml, privacy, attacks]
status: complete
---

# Privacy Attacks

Models can leak information about their training data. Defense framework: [[Differential Privacy]].

## Membership inference
Decide whether a given record was in the training set (Shokri et al. 2017). Signal: models behave differently on members (lower loss, higher confidence), especially when **overfit**. Attacks: threshold on loss/confidence; **shadow models** mimicking the target to train an attack classifier; **likelihood-ratio attacks (LiRA**, Carlini et al. 2022) calibrating per-example difficulty with shadow models: much stronger at low false-positive rates, the right metric (report TPR at low FPR, not just accuracy/AUC; [[ROC and AUC]]). Risk is concentrated on outliers and rare examples. Uses: privacy auditing, dataset-use detection (copyright).

## Model inversion and attribute inference
Reconstruct representative inputs or infer sensitive attributes using the model's outputs (Fredrikson et al. 2015 recovering faces from face-recognition confidence scores); gradient-based inversion in federated learning reconstructs training images from shared gradients ([[Federated Learning]]); attribute inference from embeddings ([[Representation Probing]]).

## Training data extraction
Large generative models **memorize** and can regurgitate training sequences verbatim: language models (Carlini et al. 2021 extracted names, emails, code from GPT-2; later work for ChatGPT via divergence attacks) and diffusion models (near-copy images; Carlini et al. 2023). Memorization increases with model size, data duplication ([[Duplicate and Near-Duplicate Detection]]) and number of training epochs.

## Model stealing and other
Extract model functionality or hyperparameters via queries (model extraction); property inference about the training distribution; side channels.

## Mitigations
Reduce overfitting (regularization, early stopping; weak protection), deduplicate data, limit output granularity (labels rather than confidence vectors), differential privacy training (DP-SGD) with auditing, output filtering, access control and rate limits, privacy audits (canary insertion), unlearning (approximate), secure aggregation for federated settings.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| High attack AUC on outliers | Overfit/memorized examples | Per-example vulnerability | DP, dedup |
| Verbatim outputs of training text | Memorization | Extraction tests | Dedup, DP, filters |
| Gradient leakage in FL | Sharing raw updates | Reconstruction attack | Secure aggregation, DP |

## Links
Related: [[Overparameterization and Lottery Ticket]], [[Synthetic Data]].
