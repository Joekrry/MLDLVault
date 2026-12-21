---
tags: [reinforcement-learning, robotics, sim2real]
status: complete
---

# Sim-to-Real Transfer

## Problem
Training RL in the real world is slow, costly and unsafe; simulators are fast and parallel but imperfect: the **reality gap** (physics parameters, contact dynamics, actuator delays, sensor noise, rendering differences) causes simulation-trained policies to fail on hardware ([[Distribution Shift Detection]]).

## Approaches
- **Domain randomization** (Tobin et al. 2017; OpenAI dexterous hand): randomize simulator parameters (masses, friction, damping, latency, lighting, textures, camera pose, noise) across a broad range so the real world looks like one more variation; the policy becomes robust, possibly conservative. **Automatic/adaptive randomization** (ADR) expands ranges as the policy improves; randomization ranges need tuning (too wide: unlearnable; too narrow: gap).
- **System identification and calibration:** estimate real parameters to improve simulator fidelity; learn residual dynamics from real data (**residual physics**), actuator networks.
- **Domain adaptation:** image translation (CycleGAN-style), feature alignment ([[Domain Adaptation]], [[Generative Adversarial Networks]]).
- **Adaptive policies:** condition on inferred environment parameters (RMA: rapid motor adaptation, an encoder estimating extrinsics from recent history), meta-learning ([[Meta-Learning]]).
- **Fine-tuning on real data** with safety constraints; offline RL from logged real data ([[Offline RL]]).
- **Robust/safe RL**: worst-case or constraint-based training ([[Reward Shaping and Specification]]).
- Large-scale GPU simulation (Isaac Gym) enabling massive parallel training; learned world models as simulators ([[Model-Based RL]]).

## Practical advice
Start with sensible modeling; test transfer early on real hardware; log sim and real trajectories for gap analysis; randomize what matters (identify sensitive parameters); add action smoothing and safety limits; evaluate across seeds and hardware instances.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Works in sim, fails on robot | Unmodeled dynamics/latency | Compare trajectories | Randomize latency, system ID |
| Overly conservative behavior | Excessive randomization | Performance vs range | Curriculum/ADR |
| Visual policy fails | Rendering gap | Real vs sim images | Randomize textures, augment, adaptation |

## Links
Related: [[Imitation Learning and Inverse RL]], [[RL Failure Modes and Debugging]].
