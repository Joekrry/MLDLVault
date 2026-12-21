---
tags: [diagnostics, interpretability, probing]
status: complete
---

# Representation Probing

## Linear probes
Train a simple classifier (usually linear) on frozen intermediate representations to predict a property (part of speech, syntax depth, object class, the label itself) (Alain and Bengio 2017). High probe accuracy indicates the property is (linearly) decodable at that layer; layer-wise curves show where information emerges and fades.

## Limits and controls
- **Probe capacity:** a powerful probe (deep MLP) can learn the task itself from raw features, so high accuracy does not show the model encoded the property. Use **selectivity**: compare accuracy on the real task to a **control task** with random labels per word type (Hewitt and Liang 2019); prefer simple probes or report accuracy versus probe complexity (information-theoretic probing, minimum description length probes; Voita and Titov 2020; [[Minimum Description Length and Compression]]).
- **Decodable is not used:** a property being decodable does not mean the model's downstream computation relies on it; test causal relevance by **interventions** (amnesic probing: remove the direction via projection and see whether behavior changes; activation patching; causal tracing).
- **Baselines:** compare with probes on random-initialized networks, on input embeddings, and on simple features.
- **Dataset confounds:** probing datasets may contain shortcuts.

## Other probing and analysis tools
Nearest-neighbor retrieval in representation space, CKA/SVCCA for comparing representations across layers/models, clustering of activations, sparse autoencoders for dictionary-learning features, mutual information estimates ([[Mutual Information]], [[Embeddings and Representations]]).

## Uses in diagnosis
Check whether a pretrained backbone contains task-relevant information (probe) versus failing downstream due to optimization; locate layers to fine-tune; detect information about sensitive attributes in representations (fairness audits); evaluate self-supervised representations via linear probe ([[Self-Supervised Vision]]).

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| High probe accuracy, model doesn't use property | Probe too expressive/decodability≠use | Selectivity, causal tests |
| Probe accuracy low yet info present nonlinearly | Linear limitation | Report probe-complexity curve |
| Different conclusions per layer normalization | Scale effects | Normalize features |

## Links
Related: [[Capacity Probing]], [[Ablation Studies]].
