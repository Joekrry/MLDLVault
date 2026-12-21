---
tags: [audio, speech, generative]
status: complete
---

# Text-to-Speech and Audio Generation

## Classic two-stage TTS
(1) **Acoustic model:** text/phonemes to mel spectrogram (Tacotron 2: attention seq2seq; FastSpeech: non-autoregressive with a duration predictor for speed and robustness; [[Sequence-to-Sequence Models]]). (2) **Vocoder:** mel spectrogram to waveform: WaveNet (autoregressive, slow; [[Autoregressive Generative Models]]), WaveGlow (flow), **HiFi-GAN** (GAN generator with multi-period and multi-scale discriminators; fast), diffusion vocoders (DiffWave, WaveGrad) ([[Generative Adversarial Networks]], [[Diffusion Models]]). Mel spectrograms discard phase; vocoders reconstruct plausible phase ([[Audio Signal Processing Basics]]).

## End-to-end and neural codecs
VITS (VAE + flow + GAN end to end, [[Variational Autoencoders]]). **Neural audio codecs** (SoundStream, EnCodec) compress audio into discrete tokens via residual vector quantization; **codec language models** (AudioLM, VALL-E) model token sequences autoregressively with a transformer, enabling zero-shot voice cloning from seconds of prompt, music (MusicGen) and general audio generation; diffusion/flow-matching over latents (Voicebox, Stable Audio) ([[Decoder-only Transformers]], [[Flow Matching and Rectified Flow]]).

## Control
Speaker embeddings, prosody/style tokens, duration/pitch/energy predictors, multilingual phoneme front-ends; text normalization (numbers, abbreviations) is a frequent error source.

## Evaluation
Mean opinion score (human ratings with confidence intervals), MUSHRA, WER of an ASR on synthesized speech (intelligibility), speaker similarity, Fréchet audio distance ([[Evaluating Generative Models]]), real-time factor.

## Risks
Voice-cloning misuse, deepfakes and fraud, consent; watermarking and detection; voice and language bias.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Skipped/repeated words | Attention alignment failure | Alignment plot | Duration predictors, monotonic attention |
| Buzzy/metallic artifacts | Vocoder errors | Spectrogram comparison | Better vocoder, discriminators |
| Mispronunciations | Front-end/normalization | Error list | Lexicons, G2P |

## Links
Related: [[Speech Recognition]], [[Latent Diffusion]].
