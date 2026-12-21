---
tags: [trustworthy-ml, security, poisoning]
status: complete
---

# Data Poisoning and Backdoors

Attacks on the **training** process, as opposed to inference-time attacks ([[Adversarial Examples]]).

## Threat models
Attacker capabilities: inject or modify a fraction of training data (web-scraped data, crowdsourcing, federated clients, fine-tuning datasets), tamper with pretrained checkpoints or the supply chain, or control a federated participant ([[Federated Learning]]). Knowledge: white-box vs black-box; clean-label (labels look correct) vs dirty-label attacks.

## Attack types
- **Availability/indiscriminate poisoning:** degrade overall accuracy (label flipping, gradient-based poisoning against SVM/linear models; Biggio et al.).
- **Targeted poisoning:** cause misclassification of specific test inputs (Poison Frogs: clean-label feature-collision; witches' brew).
- **Backdoor (trojan) attacks:** poison with a **trigger** (pixel patch, watermark, phrase) paired with a target label so the model behaves normally on clean inputs but outputs the target class when the trigger appears (BadNets, Gu et al. 2017); triggers can be invisible, input-aware, or semantic; fine-tuning on poisoned pretrained models can retain backdoors; LLM backdoors via instruction-tuning data and "sleeper agents" persisting through safety training (Hubinger et al. 2024). Web-scale data can be poisoned cheaply by controlling a small fraction of crawled sources (Carlini et al. 2023).
- **Preference/RLHF poisoning,** retrieval-corpus poisoning in RAG ([[Retrieval-Augmented Generation]]), prompt-injection-through-data ([[Tool Use and Agents]]).

## Defenses
Data sanitization and anomaly detection (spectral signatures, activation clustering, influence functions), robust training (trimmed losses, differential privacy bounds poisoning influence: [[Differential Privacy]]), provenance and dataset integrity (hashes, signed data; [[Dataset Documentation and Versioning]]), backdoor detection/mitigation (Neural Cleanse: reverse-engineer minimal triggers; fine-pruning; STRIP), certified defenses via bagging/partition-aggregation, trusted model sources and weight scanning, federated robust aggregation. Fundamentally hard; no defense is universally effective.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Normal accuracy, strange behavior on trigger | Backdoor | Trigger search, activation analysis | Retrain on cleaned data |
| Accuracy drop after adding scraped data | Poisoned/noisy source | Data audit | Source vetting |
| Behavior persists after fine-tuning | Robust backdoor | Retest | Retrain from clean checkpoint |

## Links
Related: [[Label Noise Diagnosis]], [[Production Degradation]].
