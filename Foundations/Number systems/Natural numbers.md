---
tags:
  - foundations
---
$\mathbb{N} = \{1,2,3,\cdots \}$ 
There are several constructions of the naturals.
1. [[Peano axioms]]
2. [[von Neumann ordinals]]

Naturals have *addition*, *multiplication* and a total order defined on them. Next few propositions help solidify the naturals for common usage.

1. **Proposition.** Addition is commutative. $\forall m,n,\in\mathbb{N}, m+n=n+m$.
 *Proof.* 
2. **Proposition.** Addition is associative. $\forall m,n,p\in\mathbb{N}, {m+(n+p)=(m+n)+p}$.
 *Proof.* 
3. **Proposition.** Multiplication is commutative. $\forall m,n,\in\mathbb{N}, m\cdot n=n\cdot m$.
 *Proof.*
4. **Proposition.** Multiplication is associative. $\forall m,n,p\in\mathbb{N}, {m\cdot(n\cdot p)=(m\cdot n)\cdot p}$.
 *Proof.*
5. **Proposition.** Multiplication distributes over addition. $\forall m,n,p\in\mathbb{N}, \ {p\cdot(m+n)=(p\cdot m)+(p\cdot n)}$.
*Proof.* 

The naturals are Well-ordered by this order, as every subset of the $\mathbb{N}$ has a least elements. And the [[Principle of mathematical induction]] holds in $\mathbb{N}$; it holds according to the [[Peano axioms#^632bf5|axiom of induction]] and the other constructions follow these axioms.

---

The set $\mathbb{N}$ of natural numbers forms the basic building block of arithmetic. This is a system characterised by the following axioms.

>[!axiom]+ Peano axioms
> The *natural numbers* form a nonempty set $\omega \ne \emptyset$ with an element *zero* $0\in\omega$ and a *successor* function $\sigma: \omega \to\omega$, satisfying the following properties.
> 1. The function $\sigma$ is injective.
> 2. The function $\sigma$ is not surjective. In particular, there is no $n\in\omega$ with $\sigma(n)=0$.
> 3. *Principle of Mathematical Induction.* For a subset $S\subseteq\omega$, if $0\in S$ and for all $n\in\omega$, $n\in S$ implies $\sigma(n)\in S$, then $S=\omega$.

The way to show that there indeed exists such a set with the required properties is to explicitly construct it. Multiple constructions of the natural numbers exist, such as follows.
