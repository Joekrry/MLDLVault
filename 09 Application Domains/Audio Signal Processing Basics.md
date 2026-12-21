---
tags: [audio, signal-processing]
status: complete
---

# Audio Signal Processing Basics

## Sampling
A continuous signal is sampled at rate $f_s$ (16 kHz speech, 44.1/48 kHz music). **Nyquist:** frequencies above $f_s/2$ alias unless low-pass filtered first. Quantization to 16/24 bits adds noise; amplitude normalization and DC removal are standard.

## Short-time Fourier transform
Frame the signal (window ~25 ms, hop ~10 ms for speech), multiply by a window (Hann/Hamming) to limit spectral leakage, take the DFT: $X(m,k)=\sum_nx[n]w[n-mH]e^{-2\pi ikn/N}$. The **spectrogram** $\lvert X\rvert^2$ shows frequency content over time; long windows give frequency resolution, short windows time resolution (uncertainty principle). Phase carries timing information; magnitude-only models need phase reconstruction (Griffin-Lim) or neural vocoders ([[Text-to-Speech and Audio Generation]]).

## Mel scale and features
Pitch perception is roughly logarithmic: mel$(f)=2595\log_{10}(1+f/700)$. **Mel spectrogram:** triangular mel filterbank (40–128 bands) on the power spectrum, then log compression: the standard input to CNN/transformer audio models. **MFCCs:** DCT of the log-mel energies, keeping 13–20 coefficients (decorrelated, compact); common in classic speech systems ([[Principal Component Analysis]] plays a similar decorrelating role).

## Other
Chroma features, constant-Q transform (music), raw-waveform front-ends (wav2vec 2.0), augmentation: time/pitch shift, noise mixing, room impulse responses, SpecAugment ([[Data Augmentation]]), voice-activity detection, per-utterance normalization.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Train-test mismatch | Different sampling rate or normalization | Sample-rate check | Resample consistently ([[Train-Test Mismatch]]) |
| Aliasing artifacts | No anti-alias filter on downsampling | Spectrum above Nyquist | Low-pass before resampling |
| Clipping | Recording level | Peak amplitude | Normalize |

## Links
Related: [[Speech Recognition]], [[1D and 3D Convolutions and TCNs]].
