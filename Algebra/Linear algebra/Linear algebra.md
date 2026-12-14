---
wiki:
  - "[Wikipedia](https://en.wikipedia.org/wiki/Linear_algebra)"
  - "[nLab](https://ncatlab.org/nlab/show/linear+algebra)"
tags:
  - algebra
  - linear-algebra
---

Linear algebra is the study of [[Vector space|vector spaces]] and [[Linear maps|linear maps]]. The study also mostly splits in two parts, almost hierarchic in complexity: the theory of finite dimensional vector spaces and the broader infinite dimensional spaces.

### The category of vector spaces

Over any given field $K$, vector spaces and linear maps form a category $\mathsf{Vect}_{K}$ which has forgetful functors to abelian groups $\mathsf{Ab}$, groups $\mathsf{Grp}$, and sets $\mathsf{Set}$. There is a zero object: the trivial space $\left\{ 0 \right\}$.
Most notably, [[Product spaces|products]], [[Direct sum|coproducts]], [[Quotient spaces|quotients]] exist here. Finite products and coproducts are the same.

Linear maps in the category of vector spaces, like all morphisms in their respective categories, have all sorts of associated concepts, results, and structure. Notably since they are homomorphisms, they have [[Nullspace and Range|kernels and images]].

Moreover there is a concept of subobjects in the form of [[Subspaces|subspaces]] and inclusion maps.

### Set theoretic connections

Like all other groups, we consider the generators of a vector space in the name of [[Basis (linear algebra)|bases]], and turn sets of vectors into minimal spaces containing them using [[Span and independence|spans]], and linear combinations.

The notion of [[Dimension (linear algebra)|dimension]] of a vector space, which is of course just the number of generators, i.e. basis vectors, is a remarkable achievement of the theory, that the cardinality of every basis is the same for each individual space.

### Duality

This is the study of [[Dual spaces|dual spaces]], which just stems as a special case of spaces of the form $\mathcal{L}(V,W)$.

### Additional structures
#### Inner products

[[Inner product spaces|Inner products]] are sesquilinear maps. Conventionally, they are over complex spaces, (or symmetric bilinear forms over real spaces), and induce a norm on the space.

Infinite dimensional analogues and completeness leads to the theory of Hilbert spaces.
#### Normed spaces

A [[Normed spaces|norm]] on a vector space is a positive definite homogeneous map following the triangle inequality. Norms may or may not be induced by an inner product on the space. Norms induce a metric on the vector space.

