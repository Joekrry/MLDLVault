---
tags: [audio, speech, sequence]
status: complete
---

# Speech Recognition

Map an audio sequence of $T$ frames to a (shorter) text sequence of $U$ tokens; the alignment is unknown.

## CTC
Connectionist temporal classification (Graves et al. 2006): per-frame distributions over tokens plus a **blank**; an alignment path $\pi$ collapses to the label sequence by merging repeats and removing blanks. $p(y\mid x)=\sum_{\pi\in\mathcal B^{-1}(y)}\prod_tp(\pi_t\mid x)$, computed by dynamic programming (forward-backward over an extended label sequence, $O(TU)$; [[Hidden Markov Models]]). Assumes conditional independence across frames and monotonic alignments; usually paired with an external language model; streaming-friendly.

## RNN-T
Transducer (Graves 2012): adds a **prediction network** (autoregressive over previous tokens) combined with the encoder in a joint network, removing CTC's independence assumption while keeping monotonic streaming alignment; standard for on-device low-latency ASR ([[Recurrent Neural Networks]]).

## Attention encoder-decoder
Listen-Attend-Spell and transformer seq2seq models attend over the acoustic encoder ([[Sequence-to-Sequence Models]], [[Transformer Encoder-Decoder]]); non-monotonic attention can loop or skip on long inputs; hybrid CTC/attention training stabilizes. **Conformer** encoders combine convolution (local) with self-attention (global).

## Self-supervised and large scale
wav2vec 2.0 (contrastive pretraining on masked latent speech, then CTC fine-tuning with little labeled data), HuBERT, **Whisper** (weakly supervised on ~680k hours of web audio, multilingual multitask; robust, but can hallucinate text on silence or noise).

## Evaluation
**Word error rate** $\text{WER}=\frac{S+D+I}{N}$ via edit distance (can exceed 100%); text normalization conventions (case, punctuation, numerals) change scores; CER; real-time factor and latency; disparities by accent or dialect ([[Subgroup Performance Gaps]]).

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| High WER in noise/accents | Domain mismatch | WER by condition | Augmentation, domain data |
| Hallucinated text on silence | Seq2seq decoder prior | Silence tests | VAD, constrained decoding |
| Rare names wrong | Vocabulary/LM | Entity error | Contextual biasing, LM fusion |

## Links
Related: [[Audio Signal Processing Basics]], [[Text-to-Speech and Audio Generation]].
