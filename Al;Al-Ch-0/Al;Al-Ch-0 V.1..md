---
aliases:
  - Section 1
---
### Problem 1

Let $R$ be a Noetherian ring, and let $I$ be an ideal of $R$. Prove that $R/I$ is a Noetherian ring.

##### Solution

---

### Problem 2

Prove that if $R[x]$ is Noetherian, so is $R$. (This is a 'converse' to Hilbert's basis theorem.)

##### Solution

---

### Problem 3

Let $k$ be a field, and let $f\in k[x]$, $f\notin k$. For every subring $R$ of $k[x]$ containing $k$ and $f$, define a homomorphism $\varphi:k[t]\rightarrow R$ by extending the identity on $k$ and mapping $t$ to $f$. This makes every such $R$ a $k[t]$-algebra.
• Prove that $k[x]$ is finitely generated as a $k[t]$-module.
• Prove that every subring $R$ as above is finitely generated as a $k[t]$-module.
• Prove that every subring of $k[x]$ containing $k$ is a Noetherian ring.

##### Solution

---

### Problem 4

Let $R$ be the ring of real-valued continuous functions on the interval $[0, 1]$. Prove that $R$ is not Noetherian.

##### Solution

---

### Problem 5

Determine for which sets $S$ the power set ring $\mathcal{P}(S)$ is Noetherian.

##### Solution

---

### Problem 6

Let $I$ be an ideal of $R[x]$, and let $A\subseteq R$ be the set defined in the proof of Theorem 1.2. Prove that $A$ is an ideal of $R$.

##### Solution

---

### Problem 7

Prove that if $R$ is a Noetherian ring, then the ring of power series $R[[x]]$ is also Noetherian. (Hint: The order of a power series $\sum_{i=0}^{\infty}a_{i}x^{i}$ is the smallest $i$ for which $a_{i}\ne 0$; the dominant coefficient is then $a_{i}$. Let $A_{i}\subseteq R$ be the set of dominant coefficients of series of order $i$ in $I$, together with 0. Prove that $A_{i}$ is an ideal of $R$ and $A_{0}\subseteq A_{1}\subseteq A_{2}\subseteq\cdots$ This sequence stabilizes since $R$ is Noetherian, and each $A_{i}$ is finitely generated for the same reason. Now adapt the proof of Lemma 1.3.)

##### Solution

---

### Problem 8

Prove that every ideal in a Noetherian ring $R$ contains a finite product of prime ideals. (Hint: Let $\mathcal{F}$ be the family of ideals that do not contain finite products of prime ideals. If $\mathcal{F}$ is nonempty, it has a maximal element $M$ since $R$ is Noetherian. Since $M\in\mathcal{F}$, $M$ is not itself prime, so $\exists a, b\in R$ s.t. $a\notin M, b\notin M,$ yet $ab\in M.$ What's wrong with this?)

##### Solution

---

### Problem 9

Let $R$ be a commutative ring, and let $I\subseteq R$ be a proper ideal. The reader will prove in Exercise 3.12 that the set of prime ideals containing $I$ has minimal elements (the minimal primes of $I$). Prove that if $R$ is Noetherian, then the set of minimal primes of $I$ is finite. (Hint: Let $\mathcal{F}$ be the family of ideals that do not have finitely many minimal primes. If $\mathcal{F}\ne\emptyset$, note that $\mathcal{F}$ must have a maximal element $I$, and $I$ is not prime itself. Find ideals $J_{1}, J_{2}$ strictly larger than $I$, such that $J_{1}J_{2}\subseteq I$, and deduce a contradiction.)

##### Solution

---

### Problem 10

By Proposition 1.1, a ring $R$ is Noetherian if and only if it satisfies the a.c.c. for ideals. A ring is Artinian if it satisfies the d.c.c. (descending chain condition) for ideals. Prove that if $R$ is Artinian and $I\subseteq R$ is an ideal, then $R/I$ is Artinian. Prove that if $R$ is an Artinian integral domain, then it is a field. (Hint: $r\in R, r\ne 0$. The ideals $(r^{n})$ form a descending sequence; hence $(r^{n})=(r^{n+1})$ for some $n$. Therefore....) Prove that Artinian rings have Krull dimension 0 (that is, prime ideals are maximal in Artinian rings).

##### Solution

---

### Problem 11

Prove that the 'associate' relation is an equivalence relation.

##### Solution

---

### Problem 12

Let $R$ be an integral domain. Prove that $a\in R$ is irreducible if and only if $(a)$ is maximal among proper principal ideals of $R$.

##### Solution

---

### Problem 13

Prove that prime $\Rightarrow$ irreducible in $\mathbb{Z}$.

##### Solution

---

### Problem 14

For $a, b$ in a commutative ring $R$, prove that the class of $a$ in $R/(b)$ is prime if and only if the class of $b$ in $R/(a)$ is prime.

##### Solution

---

### Problem 15

Identify $S=\mathbb{Z}[x_{1},\dots,x_{n}]$ in the natural way with a subring of the polynomial ring in countably infinitely many variables $R=\mathbb{Z}[x_{1},x_{2},x_{3},\dots]$. Prove that if $f\in S$ and $(f)\subseteq(g)$ in $R$, then $g\in S$ as well. Conclude that the ascending chain condition for principal ideals holds in $R$, and hence $R$ is a domain with factorizations.

##### Solution

---

### Problem 16

Let
$$ R=\frac{\mathbb{Z}[x_{1},x_{2},x_{3},\dots]}{(x_{1}-x_{2}^{2},x_{2}-x_{3}^{2},\dots)} $$
Does the ascending chain condition for principal ideals hold in $R$?

##### Solution

---

### Problem 17

Consider the subring of $\mathbb{C}$:
$$ \mathbb{Z}[\sqrt{-5}]:=\{a+bi\sqrt{5}|a,b\in\mathbb{Z}\}. $$
• Prove that this ring is isomorphic to $\mathbb{Z}[t]/(t^{2}-5)$.
• Prove that it is a Noetherian integral domain.
• Define a 'norm' $N$ on $\mathbb{Z}[\sqrt{-5}]$ by setting $N(a+bi\sqrt{5})=a^{2}+5b^{2}$. Prove that $N(zw)=N(z)N(w)$.
• Prove that the units in $\mathbb{Z}[\sqrt{-5}]$ are $\pm 1$.
• Prove that 2, 3, $1+i\sqrt{5}$, $1-i\sqrt{5}$ are all irreducible nonassociate elements of $\mathbb{Z}[\sqrt{-5}]$.
• Prove that no element listed in the preceding point is prime. (Prove that the rings obtained by mod-ing out the ideals generated by these elements are not integral domains.)
• Prove that $\mathbb{Z}[\sqrt{-5}]$ is not a UFD.

##### Solution

---