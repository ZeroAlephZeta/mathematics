---
aliases:
  - Chapter 6
  - Ring of Fractions and Localisation
---
### Problem 1

Find a ring $A$ and a multiplicative set $S$ such that the relation $(a, s) \sim (b, t) \iff at = bs$ is not an equivalence relation. \[Hint: $S$ must contain zerodivisors.\]

##### Solution



---

### Problem 2

Prove that addition $a/s + b/t = (at + bs)/st$ on $S^{-1}A$ is well defined, and that $S^{-1}A$ satisfies the distributive law.

##### Solution



---

### Problem 3

(a) Let $A = A' \times A''$; prove that $A'$ and $A''$ are rings of fractions of $A$.

(b) Now suppose that $A'$ and $A''$ are integral domains, and $A \subset A' \times A''$ a subring that maps surjectively to each factor; let $S$ be a multiplicative set of $A$. State and prove the necessary and sufficient condition that $S$ must satisfy in order for $S^{-1}A$ to be a ring of fractions of $A'$. \[Hint: start by considering $k[X, Y]/(XY) \subset k[X] \times k[Y]$ as in Ex. 1.3.\]

##### Solution



---

### Problem 4

(a) Give an example of a ring $A$ and distinct multiplicative sets $S, T$ such that $S^{-1}A = T^{-1}A$.

(b) Prove that for fixed $S$, there is a maximal multiplicative set $T$ with this property, defined by
$$T = \{t \in A \mid at \in S \text{ for some } a \in A\}.$$

##### Solution



---

### Problem 5

Find all intermediate rings $\mathbb{Z} \subset A \subset \mathbb{Q}$. \[Hint: as a starter, consider the subring $\mathbb{Z}[2/3] \subset \mathbb{Q}$. Is $1/3 \in \mathbb{Z}[2/3]$?\]

##### Solution



---

### Problem 6

Let $M_i \subset M$ be submodules indexed by some set $J$, for which $M = \sum_{i \in J} M_i$. Suppose that $S$ is a multiplicative set, and $S^{-1}M_i = 0$ for all $i \in J$. Make an original discovery concerning $S^{-1}M$.

##### Solution



---

### Problem 7

Complete the proof from Ex. 4.12 that if $A \subset B$ is finite and $P$ a prime ideal of $A$ then there is at least one and at most finitely many prime ideals $Q$ of $B$ with $Q \cap A = P$. \[Hint: you can reduce to the case $P = 0$ by passing to the quotient modulo $P$; now localise to reduce to the case that $A$ is a field, and use Ex. 4.12, (ii).\]

##### Solution



---

### Problem 8

If $S = \{1, f, f^2, \dots\}$ is a multiplicative set of $A$, prove that $\operatorname{Spec}(A_f) \subset \operatorname{Spec} A$ is the complement of the closed set $\mathcal{V}(f)$ (see Corollary 6.3).

##### Solution



---

### Problem 9

$A = k[V]$ is the coordinate ring of a variety $V \subset k^n$, and $f \in A$. Prove that $A[1/f]$ is the coordinate ring of a variety $V_f \subset k^{n+1}$, which is in natural one-to-one correspondence with the open set $V \setminus V(f)$. Compare \[UAG\], 4.13.

##### Solution



---

### Problem 10

Prove that an element $f/g \in k[X_1, \dots, X_n]_P$ is a well-defined function on a Zariski open set of $k^n$ that intersects $V = V(P) \subset k^n$ in a dense open set of $V$ (see 6.4).

The remaining exercises of this section are concerned with the idea of universal mapping property (UMP) and its many elementary applications in algebra.

##### Solution



---

### Problem 11

Prove that the ring $S^{-1}A$ and the homomorphism $A \to S^{-1}A$ is uniquely determined (up to isomorphism) by its UMP discussed in Remark 6.2, (c). \[Hint: suppose that both $A \to A'$ and $A \to A''$ have the stated UMP for $S$. Prove that there exist mutually inverse maps $A' \to A''$ and $A'' \to A'$.\]

##### Solution



---

### Problem 12

Give an alternative proof of Lemma 6.2 based on the UMP of $S^{-1}A$.

##### Solution



---

### Problem 13

Let $S \subset T$ be multiplicative sets of a ring $A$. Write $A' = S^{-1}A$ and $\varphi \colon A \to A'$ for the ring of fractions w.r.t. $S$ and $T' = \varphi(T)$. Prove that $T^{-1}A = T'^{-1}A'$. In other words, a composite of two localisations is a localisation. \[Hint: the easiest way to do this is to use the UMP of 6.2, (c) and Ex. 6.11.\]

As a particular case, prove that if $P \subset Q$ are prime ideals, then $A_P$ is a localisation of $A_Q$ at the prime ideal $PA_Q$. Compare 6.8.

##### Solution



---

### Problem 14

The polynomial ring $A[X]$ has a homomorphism $A \to A[X]$ and a distinguished element $X \in A[X]$. Prove that $A \to A[X]$ has the UMP for a ring homomorphism $A \to B$ and an element $b \in B$, and is uniquely determined by it (up to isomorphism). \[Hint: compare Ex. 0.4.\] In other words, you can take this UMP as the definition of the polynomial ring $A[X]$, and regard all that mumbo-jumbo about sequences $a_0, a_1, \dots, a_n \in A$ and formal ring operations etc. as a construction proving that the UMP has a solution.

##### Solution



---

### Problem 15

Find a UMP description of the quotient ring $A/I$ by an ideal $I$; show that you can take this as the definition of $A/I$, and regard all that mumbo-jumbo about equivalence relations and cosets etc. as a construction proving that the UMP has a solution. Give a proof of Proposition 6.7 based on putting together the UMPs of $S^{-1}A$ and $A/I$.

##### Solution



---