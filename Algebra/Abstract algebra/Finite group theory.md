---
aliases:
  - finite groups
context:
  - "[[Abstract algebra]]"
  - "[[Algebra/Abstract algebra/Group theory]]"
tags:
  - algebra
  - abstract-algebra
  - group-theory
  - discrete-mathematics
---

Finite group theory starts with [[Subgroup#^420886|Lagrange's theorem]] for finite group, as follows.

>[!theorem]+ Lagrange's theorem (finite)
> Let $G$ be a finite group and let $H$ be a subgroup of $G$. If $[G: H]$ is the [[Subgroup#^d6c097|index]] of $H$ in $G$ then $$  \lvert G \rvert = [G: H] \cdot\lvert H \rvert .  $$

>[!proof]+

## Finite group actions

#### The Conjugation Action



## Sylow theory

>[!proposition]+ Cauchy's theorem
> 1. *Cauchy's theorem.* Let $G$ be a finite group and let $p\in \mathbb{N}$ be a prime that divides the order of $G$. Then $G$ has a subgroup of order $p$. In particular, $G$ has an element of order $p$.
> 2. If $N_{p}$ is the number of cyclic subgroups of $G$ of order $p$, then $N_{p}\equiv 1\pmod{p}$, i.e. $p$ divides $N_{p}-1$.

>[!proof]+
> 

>[!definition]+ $p$-Sylow subgroup
> Given a prime $p\in \mathbb{N}$, a *$p$-group* is finite group whose order is a power of $p$. A *$p$-subgroup* of a group $G$ is a subgroup which is a $p$-group.
> 
> A *$p$-Sylow subgroup* of a finite group $G$ is a $p$-subgroup of order $p^{n}$ such that $n=\nu_{p}\lvert G \rvert$ is the highest power of $p$ that divides the order of $G$.

>[!theorem]+ First Sylow theorem
> Every finite group contains a $p$-Sylow subgroup for all primes $p\in \mathbb{N}$. In fact for a prime $p$ and $k\in \mathbb{N}$ if $p^{k}$ divides $\lvert G \rvert$, then $G$ has a subgroup of order $p^{k}$.

>[!proof]+

