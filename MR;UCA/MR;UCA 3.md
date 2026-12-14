---
aliases:
  - Chapter 3
  - Noetherian Rings
---
### Problem 1

A subring of a Noetherian ring is Noetherian, true or false?

##### Solution



---

### Problem 2

Let $k$ be a field and $A \supset k$ a ring which is finite dimensional as a $k$-vector space; prove that $A$ is Noetherian and Artinian (see 3.2 for the definition).

##### Solution



---

### Problem 3

Let $A$ be a ring and $I_1, \dots, I_k$ ideals such that each $A/I_i$ is a Noetherian ring. Prove that $\bigoplus A/I_i$ is a Noetherian $A$-module, and deduce that if $\bigcap I_i = 0$ then $A$ is also Noetherian.

##### Solution



---

### Problem 4

Prove that if $A$ is a Noetherian ring and $M$ a finite $A$-module, then there exists an exact sequence $A^q \xrightarrow{\alpha} A^p \xrightarrow{\beta} M \to 0$. That is, $M$ has a presentation as an $A$-module in terms of finitely many generators and relations.

##### Solution



---

### Problem 5

Let $0 \to L \xrightarrow{\alpha} M \xrightarrow{\beta} N \to 0$ be an exact sequence, and $M_1, M_2$ two submodules of $M$; decide whether the following implication holds:
$$\beta(M_1) = \beta(M_2) \text{ and } \alpha^{-1}(M_1) = \alpha^{-1}(M_2) \implies M_1 = M_2.$$

##### Solution



---

### Problem 6

If $A$ is a Noetherian ring, prove that any surjective ring homomorphism $\varphi \colon A \to A$ is also injective. \[Hint: consider the chain of ideals $\ker \varphi \subset \ker \varphi^2 \subset \cdots$. If you can't do it from this hint, compare the proof of Lemma 7.11 and Ex. 7.5.\]

##### Solution



---

### Problem 7

Consider the $\mathbb{Z}$-module $M = (\mathbb{Z}[1/p])/\mathbb{Z}$; prove that any submodule $N \subset M$ is either finite (as a set) or the whole of $M$. Deduce that $M$ is an Artinian $\mathbb{Z}$-module; prove that it is not finitely generated (so not Noetherian).

##### Solution



---

### Problem 8

Let $A$ be an Artinian integral domain (see 3.2 for the definition). Prove that $A$ is a field. \[Hint: for $f \in A$, the d.c.c. applied to $(f) \supset (f^2) \supset \cdots \supset (f^k)$ gives a relation $f^k = af^{k+1}$.\] Deduce that every prime ideal of an Artinian ring is maximal.

##### Solution



---

### Problem 9

Let $A, m$ be an Artinian local ring (see 1.13 and 3.2). Prove that the maximal ideal $m$ is nilpotent. More precisely, the d.c.c. gives that $m^k = m^{k+1}$ for some $k > 0$. Prove that $m^k = 0$. \[Hint: suppose by contradiction that $m^k \ne 0$; let $I$ be minimal among the ideals of $A$ with $I \cdot m^k \ne 0$. Prove that $I = (x)$ is principal, then apply Nakayama's lemma 2.8.2 to it. Compare \[M\], Chapter 1, Theorem 3.2.\]

##### Solution



---

### Problem 10

The argument given in 3.1 to prove that the a.c.c. on a partially ordered set $\Sigma$ implies the maximal condition involved making a countable number of choices, so it used implicitly a form of the axiom of choice. Write out a formal argument using Zorn's lemma. \[Hint: Let $\Lambda$ be the set of finite chains $\sigma \colon s_1 < s_2 < \cdots$ of $\Sigma$, ordered by inclusion (that is, $\sigma \le \sigma'$ holds for two chains $\sigma, \sigma'$ if $\sigma$ is an initial segment of $\sigma'$). Use the a.c.c. to prove that a totally ordered subset of $\Lambda$ has a maximal element.\] An alternative proof based on the axiom of choice is given in [M], p. 14.

##### Solution



---

### Problem 11

(Harder) Prove that if $A$ is a Noetherian ring then so is the formal power series ring $A[\![X]\!]$. \[Hint: as in the proof of the Hilbert basis theorem, consider an ideal $I \subset A[[X]]$, and auxiliary ideals
$$J_n = \{a \in A \mid \exists f \in I \text{ such that } f = aX^n + b_{n+1}X^{n+1} + \cdots\};$$
show that the $J_n$ form an increasing chain of ideals of $A$, and using this, find a finite set of power series to generate $I$. Compare \[M\], Chapter 1, Theorem 3.3.\]

##### Solution



---

### Problem 12

(Harder) Prove I. S. Cohen's theorem that if all the prime ideals of a ring $A$ are finitely generated, then $A$ is Noetherian. \[Hint: the idea is simple: consider the set of all ideals which are not finitely generated; then Step 1. By Zorn's lemma, this has a maximal element $P$, and Step 2. $P$ must be prime. See \[M\], Chapter 1, Theorem 3.4.\]

##### Solution



---