---
tags: [probabilistic-models, graphical-models]
aliases: [Probabilistic Graphical Models]
status: complete
---

# Bayesian Networks

## Definition
A Bayesian network is a directed acyclic graph (DAG) over random variables with conditional probability distributions $p(x_i\mid\text{pa}(x_i))$. The joint factorizes as $p(x_1,\dots,x_n)=\prod_ip(x_i\mid\text{pa}(x_i))$, which follows from the chain rule plus conditional independence assumptions ([[Probability Axioms and Conditioning]]). Parameters drop from $O(2^n)$ to $O(n2^{\max\text{indegree}})$ for binary variables.

## Conditional independence: d-separation
Three canonical structures for $A$, $B$, $C$:
- **Chain** $A\to C\to B$ and **fork** $A\leftarrow C\to B$: $A\perp B\mid C$ (observing $C$ blocks the path).
- **Collider** $A\to C\leftarrow B$: $A\perp B$ marginally, but conditioning on $C$ (or a descendant) makes them dependent ("explaining away").
$X$ and $Y$ are d-separated by $Z$ if every path is blocked by $Z$; d-separation implies conditional independence in every distribution that factorizes over the graph. Markov blanket of a node: parents, children, children's other parents.

## Plate notation
Boxes ("plates") with a count denote repeated variables (e.g. $N$ i.i.d. data points), compactly representing models such as mixtures and LDA ([[Gaussian Mixture Models and EM]], [[Topic Models]]).

## Inference and learning
Inference: compute $p(\text{query}\mid\text{evidence})$. Exact: variable elimination, junction tree / belief propagation ([[Factor Graphs and Belief Propagation]]); NP-hard in general, cost exponential in treewidth. Approximate: sampling, variational ([[Variational Inference]], [[MCMC]]). Parameter learning from complete data: maximum likelihood decomposes by node (count tables); latent variables need EM ([[Expectation Maximization]]). Structure learning: score-based (BIC) or constraint-based (PC algorithm); causal interpretation needs interventions, not just the graph ([[Causal Inference Basics]]).

## Failure modes and pitfalls
| Symptom | Likely cause | Fix |
|---|---|---|
| Inference intractable | High treewidth | Approximate inference |
| Learned structure not causal | Markov equivalence, confounders | Interventional data, causal methods |
| Overfit CPTs | Many parents, few data | Parameter sharing, smoothing priors |
| Wrong independence claims | Misspecified graph | Test independencies |

## Links
Related: [[Markov Random Fields]], [[Hidden Markov Models]].
