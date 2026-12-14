---
aliases:
  - relation
  - relations
tags:
  - foundations
  - set-theory
---
>[!definition]+ Relation
> A *relation* $R$ between two sets $A$ and $B$ is a subset of their [[Cartesian product]] $A\times B$.

Usually special attention is given to relations *on* a set. There are some special properties that are studied:

**Reflexivity.** A relation $R$ on a set $A$ is *reflexive* if and only if $\ \forall a \in A, \ (a,a) \in R$.
**Symmetry.** A relation $R$ on a set $A$ is *symmetric* if and only if $\ \forall a,b \in A, \ (a,b) \in R \Rightarrow (b,a) \in R$.
**Transitivity.** A relation $R$ on a set $A$ is *transitive* if and only if $\ \forall a,b,c \in A, \ (a,b),(b,c) \in R \Rightarrow (a,c) \in R$.

A reflexive, symmetric, transitive relation is called an [[Equivalence]].
A class of relations chiefly characterised by transitivity is [[Order]].
A [[Function]] is another special type of relation.

Given a relation $R \subseteq A \times B$, the *complementary* relation of $R$ is $R ^c := (A\times B) \setminus R$.

**Inverse relation.** Given a relation $R\subseteq A\times B$, the inverse relation $R^{-1}\subseteq B\times A$ is given by $$  R^{-1}\coloneqq \left\{ (b,a) \mid (a,b) \in R \right\}.  $$ ^200b05
