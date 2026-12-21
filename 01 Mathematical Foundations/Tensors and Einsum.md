---
tags: [linear-algebra, tensors, practice]
status: complete
---

# Tensors and Einsum

## Tensors
In ML a tensor is a multi-dimensional array (order = number of axes), not necessarily a geometric tensor. Shape conventions (batch first, channels, sequence) are by agreement ([[Tensor Shapes and Broadcasting Pitfalls]]).

## Einstein summation
`einsum` names each axis with a letter; repeated letters absent from the output are summed over, letters in the output are kept.
| Operation | einsum |
|---|---|
| Matrix product | `ij,jk->ik` |
| Batched matmul | `bij,bjk->bik` |
| Inner product | `i,i->` |
| Outer product | `i,j->ij` |
| Trace | `ii->` |
| Attention scores | `bhqd,bhkd->bhqk` |
| Bilinear form | `i,ij,j->` |
Backward is also an einsum: the gradient with respect to an input swaps the roles of that operand and the output.

## Cost
Contraction order changes cost dramatically for chains (matrix-chain ordering). `opt_einsum`-style planners choose paths; frameworks may pick suboptimal orders for large expressions.

## Tensor decompositions
CP writes a tensor as a sum of rank-one tensors; Tucker as a core times factor matrices ([[Matrix Factorizations]]).

## Pitfalls
Typos in letters silently compute a different contraction; use unusual sizes in tests. Broadcasting rules still apply to batch axes. Memory of intermediate contractions can exceed that of the inputs.

## Links
Related: [[Matrices and Linear Maps]], [[Multilayer Perceptrons]].
