---
aliases:
  - Section 3
---
### Problem 1

Prove that every well-ordering is total.

##### Solution

---

### Problem 2

Prove that a totally ordered set $(Z, \le)$ is a woset if and only if every descending chain $z_{1}\ge z_{2}\ge z_{3}\ge\cdots$ in $Z$ stabilizes.

##### Solution

---

### Problem 3

Prove that the axiom of choice is equivalent to the statement that a set-function is surjective if and only if it has a right-inverse.

##### Solution

---

### Problem 4

Construct explicitly a well-ordering on $\mathbb{Z}$. Explain why you know that $\mathbb{Q}$ can be well-ordered, even without performing an explicit construction.

##### Solution

---

### Problem 5

Prove that the (ordinary) principle of induction is equivalent to the statement that $\le$ is a well-ordering on $\mathbb{Z}^{>0}$. (To prove by induction that $(\mathbb{Z}^{>0},\le)$ is well-ordered, assume it is known that 1 is the least element of $\mathbb{Z}^{>0}$ and that $\forall n\in\mathbb{Z}^{>0}$ there are no integers between $n$ and $n+1$.)

##### Solution

---

### Problem 6

In this exercise assume the truth of Zorn's lemma and the conventional set-theoretic constructions; you will be proving the well-ordering theorem.
Let $Z$ be a nonempty set, and let $\mathcal{Y}$ be the set of pairs $(S,\le)$ consisting of a subset $S$ of $Z$ and of a well-ordering on $S$. Note that $\mathcal{Y}$ is not empty (singletons can be well-ordered). Define a relation $\preceq$ on $\mathcal{Y}$ by prescribing $(S,\le)\preceq(T,\le^{\prime})$ if and only if $S\subseteq T, \le$ is the restriction of $\le^{\prime}$ to $S$, and every element of $S$ precedes every element of $T\backslash S$ w.r.t. $\le^{\prime}$.
• Prove that $\preceq$ is an order relation in $\mathcal{Y}$.
• Prove that every chain in $\mathcal{Y}$ has an upper bound in $\mathcal{Y}$.
• Use Zorn's lemma to obtain a maximal element $(M,\le)$ in $\mathcal{Y}$. Prove that $M=Z$.

##### Solution

---

### Problem 7

In this exercise assume the truth of the axiom of choice and the conventional set-theoretic constructions; you will be proving the well-ordering theorem.
Let $Z$ be a nonempty set. Use the axiom of choice to choose an element $\gamma(S)\notin S$ for each proper subset $S\subsetneq Z$. Call a pair $(S,\le)$ a $\gamma$-woset if $S\subseteq Z$, $\le$ is a well-ordering on $S$, and for every $a\in S, a=\gamma(\{b\in S, b < a\})$.
• Show how to begin constructing a $\gamma$-woset, and show that all $\gamma$-wosets must begin in the same way.
Define an ordering on $\gamma$-wosets by prescribing that $(U,\le^{\prime\prime})\preceq(T,\le^{\prime})$ if and only if $U\subseteq T$ and $\le^{\prime\prime}$ is the restriction of $\le^{\prime}$.
• Prove that if $(U,\le^{\prime\prime})\prec(T,\le^{\prime})$, then $\gamma(U)\in T$.
• For two $\gamma$-wosets $(S,\le)$ and $(T,\le^{\prime})$, prove that there is a maximal $\gamma$-woset $(U,\le^{\prime\prime})$ preceding both w.r.t. $\preceq$.
• Prove that the maximal $\gamma$-woset found in the previous point in fact equals $(S, \le)$ or $(T,\le^{\prime})$. Thus, $\preceq$ is a total ordering.
• Prove that there is a maximal $\gamma$-woset $(M,\le)$ w.r.t. $\preceq$.
• Prove that $M=Z$.

##### Solution

---

### Problem 8

Prove that every nontrivial finitely generated group has a maximal proper subgroup. Prove that $(\mathbb{Q},+)$ has no maximal proper subgroup.

##### Solution

---

### Problem 9

Consider the rng consisting of the abelian group $(\mathbb{Q},+)$ endowed with the trivial multiplication $qr=0$ for all $q, r\in\mathbb{Q}$. Prove that this rng has no maximal ideals.

##### Solution

---

### Problem 10

As shown in Exercise III.4.17, every maximal ideal in the ring of continuous real-valued functions on a compact topological space $K$ consists of the functions vanishing at a point of $K$.
Prove that there are maximal ideals in the ring of continuous real-valued functions on the real line that do not correspond to points of the real line in the same fashion. (Hint: Produce a proper ideal that is not contained in any maximal ideal corresponding to a point, and apply Proposition 3.5.)

##### Solution

---

### Problem 11

Prove that a UFD $R$ is a PID if and only if every nonzero prime ideal in $R$ is maximal. (Hint: One direction is Proposition III.4.13. For the other, assume that every nonzero prime ideal in a UFD $R$ is maximal, and prove that every maximal ideal in $R$ is principal; then use Proposition 3.5 to relate arbitrary ideals to maximal ideals, and prove that every ideal of $R$ is principal.)

##### Solution

---

### Problem 12

Let $R$ be a commutative ring, and let $I\subseteq R$ be a proper ideal. Prove that the set of prime ideals containing $I$ has minimal elements. (These are the minimal primes of $I$.)

##### Solution

---

### Problem 13

Let $R$ be a commutative ring, and let $N$ be its nilradical (Exercise III.3.12). Let $r\notin N$.
• Consider the family of ideals of $R$ that intersect the ideal $(r)$ only at 0. Prove that $\mathcal{F}$ has maximal elements.
• Let $I$ be a maximal element of $\mathcal{F}$. Prove that $I$ is prime.
• Conclude $r\notin N\Rightarrow r$ is not in the intersection of all prime ideals of $R$.
Together with Exercise III.4.18, this shows that the nilradical of a commutative ring $R$ equals the intersection of all prime ideals of $R$.

##### Solution

---

### Problem 14

The Jacobson radical of a commutative ring $R$ is the intersection of the maximal ideals in $R$. (Thus, the Jacobson radical contains the nilradical.) Prove that $r$ is in the Jacobson radical if and only if $1+rs$ is invertible for every $s\in R.$

##### Solution

---

### Problem 15

Recall that a (commutative) ring $R$ is Noetherian if every ideal of $R$ is finitely generated. Assume the seemingly weaker condition that every prime ideal of $R$ is finitely generated. Let $\mathcal{F}$ be the family of ideals that are not finitely generated in $R$. You will prove $\mathcal{F} = \emptyset$.
• If $\mathcal{F}\ne\emptyset$, prove that it has a maximal element $I$.
• Prove that $R/I$ is Noetherian.
• Prove that there are ideals $J_{1}, J_{2}$ containing $I$, such that $J_{1}J_{2}\subseteq I$.
• Give a structure of $R/I$-module to $I/J_{1}J_{2}$ and $J_{1}/J_{1}J_{2}$.
• Prove that $I/J_{1}J_{2}$ is a finitely generated $R/I$-module.
• Prove that $I$ is finitely generated, thereby reaching a contradiction.
Thus, a ring is Noetherian if and only if its prime ideals are finitely generated.

##### Solution

---