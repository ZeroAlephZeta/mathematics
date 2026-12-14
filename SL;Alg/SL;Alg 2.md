---
aliases:
  - Chapter 2
  - Rings
---
*We let $A$ denote a commutative ring.*

### Problem 1

Suppose that $1\ne 0$ in $A$. Let $S$ be a multiplicative subset of $A$ not containing $0$. Let $\mathfrak{p}$ be a maximal element in the set of ideals of $A$ whose intersection with $S$ is empty. Show that $\mathfrak{p}$ is prime.

##### Solution

Since $\pi: A\to A /\mathfrak{p}$ is a ring homomorphism, it is a monoid homomorphism too. So the image $S /\mathfrak{p}\coloneqq \pi[S]$ is a submonoid of $A /\mathfrak{p}$ and moreover $0\not\in S/\mathfrak{p}$ since $\mathfrak{p}\cap S=\emptyset$. Due to the maximality condition, we see that there is no nonzero ideal of $A /\mathfrak{p}$ disjoint from $S /\mathfrak{p}$. Let $a,b\in A /\mathfrak{p}$ be nonzero. Then we have $ax\in(a)\cap S /\mathfrak{p}\ne \emptyset$ and $by\in(b)\cap S /\mathfrak{p}\ne \emptyset$. Therefore $abxy\in S /\mathfrak{p}$ since it is a submonoid of $A /\mathfrak{p}$, and in particular $abxy\ne 0$, so $ab\ne 0$. Therefore $A /\mathfrak{p}$ is a domain of integrity and $\mathfrak{p}$ is prime in $A$.

---

### Problem 2

Let $f:A\to A'$ be a surjective homomorphism of rings, and assume that $A$ is local, $A'\ne 0$. Show that $A'$ is local.

##### Solution

**Lemma.** *For a surjective homomorphism $\varphi: R\twoheadrightarrow S$, we have an injective function $$\varphi^{-1}: \mathop{\mathrm{MaxSpec}}(S)\hookrightarrow \mathop{\mathrm{MaxSpec}}(R)$$*
*given by the preimage map.*

*Proof.* Firstly we show that if $\mathfrak{m}\subseteq S$ is maximal then $\varphi ^{-1}(\mathfrak{m})\subseteq R$ is maximal. Indeed composing $\varphi$ with $\pi: S\twoheadrightarrow S/\mathfrak{m}$, we get $\pi\varphi: R\twoheadrightarrow S/\mathfrak{m}$, and the kernel is $$  \mathrm{ker}(\pi\varphi)=\varphi ^{-1}(\pi ^{-1}\left\{ 0 \right\}) = \varphi ^{-1}(\mathfrak{m}) ,  $$
so we see that $R /\varphi ^{-1}(\mathfrak{m})\cong S /\mathfrak{m}$ is a field. So indeed the primage map gives a function between the spectra. Moreover, since $\varphi$ is surjective, the preimage map $\varphi ^{-1}$ is injective. <p align="Right">$\blacksquare$</p> 
Since $A'\ne 0$, it has maximal ideals. Since $\mathop{\mathrm{MaxSpec}}(A')$ into $\mathop{\mathrm{MaxSpec}}(R)$, which is singleton, we conclude that $\mathop{\mathrm{MaxSpec}}(A')$ is also a singleton, making $A'$ local.

---

### Problem 3

