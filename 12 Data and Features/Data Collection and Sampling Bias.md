---
tags: [data, sampling, bias]
status: complete
---

# Data Collection and Sampling Bias

## Idea
A model learns the distribution of its training sample. If the sample differs systematically from the population the model will serve, performance and fairness suffer in ways held-out data from the same sample cannot reveal ([[Distribution Shift Detection]]).

## Biases
| Bias | Mechanism | Example |
|---|---|---|
| **Selection bias** | Inclusion depends on the outcome or features | Credit models trained only on approved applicants; hospital data from sicker patients |
| **Survivorship bias** | Only survivors observed | Analyzing surviving companies/planes; failed units absent |
| **Self-selection / non-response** | Participants choose themselves | Online surveys, user reviews (extremes over-represented) |
| **Convenience/availability sampling** | Easy-to-reach data | Web-scraped text, English-only images |
| **Measurement/label bias** | Instruments or annotators differ across groups | Pulse oximeters and skin tone; policing-record labels |
| **Historical bias** | Data reflect past decisions | Hiring data encoding earlier discrimination |
| **Feedback-loop / exposure bias** | System decisions determine what is observed | Recommenders ([[Bias in Recommender Feedback]]) |
| **Temporal bias** | Collection period unrepresentative | Pre-pandemic behavior |
| **Class-conditional sampling** | Case-control designs, active-learning samples | Altered priors ([[Dataset Shift Taxonomy]]) |

## Mitigation
Define the target population and deployment conditions first; probability sampling (random, stratified, cluster) with known inclusion probabilities enables weighting: **inverse probability weights** $w_i=1/\pi_i$ correct estimates ([[Sampling Methods]]). Importance weighting for covariate shift; post-stratification to known marginals; collect targeted data for under-covered conditions; log propensities; random holdouts and exploration ([[Offline versus Online Evaluation]]); audits comparing sample to population statistics; evaluate on data collected under deployment conditions.

## Pitfalls
Cannot detect selection on unobservables from the sample alone; bigger data does not fix bias; random splits of a biased dataset keep the bias ([[Train Validation Test Splits]]); balancing classes or groups changes priors.

## Failure modes
| Symptom | Likely cause | Check | Fix |
|---|---|---|---|
| Good offline, poor deployment | Sampling mismatch | Compare feature distributions | Reweight, collect representative data |
| Group disparities | Under-representation | Group counts and quality ([[Subgroup Performance Gaps]]) | Targeted collection |
| Model learns only "survivors" | Survivorship | Outcome missing for non-selected | Include counterfactual/excluded cases |

## Links
Related: [[Causal Inference Basics]], [[Dataset Documentation and Versioning]].
