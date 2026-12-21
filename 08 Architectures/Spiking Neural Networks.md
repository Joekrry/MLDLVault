---
tags: [architectures, neuromorphic, spiking]
status: complete
---

# Spiking Neural Networks

## Neuron models
Information is carried by discrete **spikes** over time. **Leaky integrate-and-fire (LIF):** membrane potential $\tau\frac{dV}{dt}=-(V-V_{rest})+RI(t)$; when $V\ge V_{th}$ the neuron emits a spike and resets. Discretized: $V_t=\beta V_{t-1}+WI_t$, spike $S_t=\mathbb 1[V_t\ge V_{th}]$, reset by subtraction or to zero; $\beta=e^{-\Delta t/\tau}$. Richer: Izhikevich, Hodgkin-Huxley, adaptive-threshold neurons. Coding: rate, temporal (time-to-first-spike), population.

## Training
The spike function is a step with zero derivative almost everywhere, so backprop fails. **Surrogate gradients:** use the true step in the forward pass but a smooth surrogate derivative (e.g. fast sigmoid $\frac{1}{(1+k\lvert V-V_{th}\rvert)^2}$ or arctan) in the backward pass; train with backpropagation through time ([[Backpropagation Through Time]], [[Computational Graphs and Autodiff in Practice]]). Alternatives: ANN-to-SNN conversion (train ANN with ReLU, map to firing rates; needs many timesteps, accuracy–latency trade-off), local learning rules (STDP: spike-timing-dependent plasticity; Hebbian), e-prop.

## Motivation and status
Event-driven, sparse computation can be extremely energy-efficient on neuromorphic hardware (Loihi, SpiNNaker, TrueNorth) especially with event cameras and always-on sensing. Accuracy on large benchmarks lags standard ANNs; spiking transformers and deep residual SNNs narrow the gap; energy claims depend on accounting for memory access and hardware.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Dead network (no spikes) or saturated firing | Threshold/init scale | Firing rates per layer | Tune thresholds, normalization |
| Vanishing surrogate gradients | Narrow surrogate | Gradient norms | Wider surrogate, residual connections |
| Latency high in converted SNN | Rate coding needs many steps | Accuracy vs timesteps | Direct training |

## Links
Related: [[Recurrent Neural Networks]], [[Gradient Clipping]].
