---
tags: [unsupervised, pattern-mining]
status: complete
---

# Association Rule Mining

## Setting
Transactions (market baskets) over item set $I$. A rule $A\Rightarrow B$ ($A,B\subset I$ disjoint) states that transactions containing $A$ tend to contain $B$.

## Measures
- **Support** $\text{supp}(A)=\frac{\#\{T\supseteq A\}}n$.
- **Confidence** $\text{conf}(A\Rightarrow B)=\frac{\text{supp}(A\cup B)}{\text{supp}(A)}=P(B\mid A)$.
- **Lift** $\frac{\text{conf}(A\Rightarrow B)}{\text{supp}(B)}=\frac{P(A,B)}{P(A)P(B)}$; $>1$ positive association, $=1$ independence ([[Probability Axioms and Conditioning]]). Also leverage, conviction.

## Apriori
Two steps: (1) find **frequent itemsets** with support $\ge$ minsup; (2) generate rules with confidence $\ge$ minconf. Uses the **anti-monotone** property: every subset of a frequent itemset is frequent (equivalently, supersets of infrequent sets are infrequent), so candidate $(k+1)$-itemsets are built only from frequent $k$-itemsets and pruned (Agrawal and Srikant 1994). Cost still exponential in the worst case, with many database scans. **FP-Growth** compresses transactions into a prefix tree and mines without candidate generation; Eclat uses vertical layouts.

## Pitfalls
- High-confidence rules may reflect popular items (low or no lift).
- Huge numbers of rules at low support; many redundant rules; spurious rules from multiple testing ([[Multiple Testing Corrections]]).
- Association is not causation ([[Causal Inference Basics]]); rare but important patterns need low support thresholds.

## Failure modes
| Symptom | Likely cause | Fix |
|---|---|---|
| Combinatorial explosion | Low minsup, many items | Raise minsup, closed/maximal itemsets, FP-Growth |
| Trivial rules | Popular items | Filter by lift |
| Unstable rules | Small data | Significance tests |

## Links
Related: [[Recommender Systems]], [[Naive Bayes]].
