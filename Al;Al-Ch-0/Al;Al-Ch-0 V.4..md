---
aliases:
  - Section 4
---
### Problem 1

Prove Lemma 4.1.

##### Solution

---

### Problem 2

Let $R$ be a ring, and let $I$ be an ideal of $R$. Prove or disprove that if $I$ is maximal in $R$, then $IR[x]$ is maximal in $R[x]$.

##### Solution

---

### Problem 3

Let $R$ be a PID, and let $f\in R[x]$. Prove that $f$ is primitive if and only if it is very primitive. Prove that this is not necessarily the case in an arbitrary UFD.

##### Solution

---

### Problem 4

Let $R$ be a commutative ring, and let $f, g\in R[x]$. Prove that $fg$ is very primitive $\iff$ both $f$ and $g$ are very primitive.

##### Solution

---

### Problem 5

Prove Lemma 4.7.

##### Solution

---

### Problem 6

Let $R$ be a PID, and let $K$ be its field of fractions.
• Prove that every element $c\in K$ can be written as a finite sum
$$ c=\sum_{i}\frac{a_{i}}{p_{i}^{r_{i}}} $$
where the $p_{i}$ are nonassociate irreducible elements in $R, r_{i}\ge 0,$ and $a_{i}, p_{i}$ are relatively prime.
• If $\sum_{i}\frac{a_{i}}{p_{i}^{r_{i}}}=\sum_{j}\frac{b_{j}}{q_{j}^{s_{j}}}$ are two such expressions, prove that (up to reshuffling) $p_{i}=q_{i}, r_{i}=s_{i},$ and $a_{i}\equiv b_{i} \pmod {p_{i}^{r_{i}}}$.
• Relate this to the process of integration by 'partial fractions' you learned about when you took calculus.

##### Solution

---

### Problem 7

A subset $S$ of a commutative ring $R$ is a multiplicative subset if (i) $1\in S$ and (ii) $s, t\in S\Rightarrow st\in S$. Define a relation on the set of pairs $(a, s)$ with $a\in R, s\in S$ as follows:
$$ (a,s)\sim(a^{\prime},s^{\prime})\iff(\exists t\in S), t(s^{\prime}a-sa^{\prime})=0. $$
• Prove that the relation $\sim$ is an equivalence relation.
• Denote by $\frac{a}{s}$ the equivalence class of $(a, s)$, and define operations $+,\cdot$ on such 'fractions'. Prove that these operations are well-defined.
• The set $S^{-1}R$ of fractions, endowed with the operations $+,\cdot$ is the localization of $R$ at the multiplicative subset $S$. Prove that $S^{-1}R$ is a commutative ring and that the function $a\mapsto\frac{a}{1}$ defines a ring homomorphism $l:R\rightarrow S^{-1}R$.
• Prove that $l(s)$ is invertible for every $s\in S$.
• Prove that $R\rightarrow S^{-1}R$ is initial among ring homomorphisms $f:R\rightarrow R^{\prime}$ such that $f(s)$ is invertible in $R^{\prime}$ for every $s\in S$.
• Prove that $S^{-1}R$ is an integral domain if $R$ is an integral domain.
• Prove that $S^{-1}R$ is the zero-ring if and only if $0\in S$.

##### Solution

---

### Problem 8

Let $S$ be a multiplicative subset of a commutative ring $R$, as in Exercise 4.7. For every $R$-module $M$, define a relation on the set of pairs $(m, s)$, where $m\in M$ and $s\in S$:
$$ (m,s)\sim(m^{\prime},s^{\prime})\iff(\exists t\in S), t(s^{\prime}m-sm^{\prime})=0. $$
Prove that this is an equivalence relation, and define an $S^{-1}R$-module structure on the set $S^{-1}M$ of equivalence classes, compatible with the $R$-module structure on $M$. The module $S^{-1}M$ is the localization of $M$ at $S$.

##### Solution

---

### Problem 9

Let $S$ be a multiplicative subset of a commutative ring $R$, and consider the localization operation introduced in Exercises 4.7 and 4.8.
• Prove that if $I$ is an ideal of $R$ such that $I\cap S=\emptyset$, then $I^{e}:=S^{-1}I$ is a proper ideal of $S^{-1}R$.
• If $l:R\rightarrow S^{-1}R$ is the natural homomorphism, prove that if $J$ is a proper ideal of $S^{-1}R$ then $J^{c}:=l^{-1}(J)$ is an ideal of $R$ such that $J\cap S=\emptyset$.
• Prove that $(J^{c})^{e}=J$, while $(I^{e})^{c}=\{a\in R|(\exists s\in S)sa\in I\}$.
• Find an example showing that $(I^{e})^{c}$ need not equal $I$, even if $I\cap S=\emptyset$.

##### Solution

---

### Problem 10

With notation as in Exercise 4.9, prove that the assignment $\mathfrak{p}\mapsto S^{-1}\mathfrak{p}$ gives an inclusion-preserving bijection between the set of prime ideals of $R$ disjoint from $S$ and the set of prime ideals of $S^{-1}R$.

##### Solution

---

### Problem 11

A ring is said to be local if it has a single maximal ideal.
Let $R$ be a commutative ring, and let $\mathfrak{p}$ be a prime ideal of $R$. Prove that the set $S=R\backslash\mathfrak{p}$ is multiplicatively closed. The localizations $S^{-1}R, S^{-1}M$ are then denoted $R_{\mathfrak{p}}, M_{\mathfrak{p}}$.
Prove that there is an inclusion-preserving bijection between the prime ideals of $R_{\mathfrak{p}}$ and the prime ideals of $R$ contained in $\mathfrak{p}$. Deduce that $R_{\mathfrak{p}}$ is a local ring.

##### Solution

---

### Problem 12

Let $R$ be a commutative ring, and let $M$ be an $R$-module. Prove that the following are equivalent:
• $M=0$.
• $M_{\mathfrak{p}}=0$ for every prime ideal $\mathfrak{p}$.
• $M_{\mathfrak{m}}=0$ for every maximal ideal $\mathfrak{m}$.
(Hint: For the interesting implication, suppose that $M\ne 0$; then the ideal $\{r\in R|(\forall m\in M), rm=0\}$ is proper. By Proposition 3.5, it is contained in a maximal ideal $\mathfrak{m}$. What can you say about $M_{\mathfrak{m}}?$)

##### Solution

---

### Problem 13

Let $k$ be a field, and let $v$ be a discrete valuation on $k$. Let $R$ be the corresponding DVR, with local parameter $t$ (see Exercise 2.20).
• Prove that $R$ is local, with maximal ideal $\mathfrak{m}=(t)$. (Hint: Note that every element of $R\backslash\mathfrak{m}$ is invertible.)
• Prove that $k$ is the field of fractions of $R$.
• Now let $A$ be a PID, and let $\mathfrak{p}$ be a prime ideal in $A$. Prove that the localization $A_{\mathfrak{p}}$ is a DVR.

##### Solution

---

### Problem 14

With notation as in Exercise 4.8, define operations $N\mapsto N^{e}$ and $\hat{N}\mapsto\hat{N}^{c}$ for submodules $N\subseteq M, \hat{N}\subseteq S^{-1}M,$ respectively, analogously to the operations defined in Exercise 4.9. Prove that $(\hat{N}^{c})^{e}=\hat{N}$. Prove that every localization of a Noetherian module is Noetherian.
In particular, all localizations $S^{-1}R$ of a Noetherian ring are Noetherian.

##### Solution

---

### Problem 15

Let $R$ be a UFD, and let $S$ be a multiplicatively closed subset of $R$.
• Prove that if $q$ is irreducible in $R$, then $q/1$ is either irreducible or a unit in $S^{-1}R$.
• Prove that if $a/s$ is irreducible in $S^{-1}R$, then $a/s$ is an associate of $q/1$ for some irreducible element $q$ of $R$.
• Prove that $S^{-1}R$ is also a UFD.

##### Solution

---

### Problem 16

Let $R$ be a Noetherian integral domain, and let $s\in R, s\ne 0,$ be a prime element. Consider the multiplicatively closed subset $S=\{1, s, s^{2}, \dots\}$. Prove that $R$ is a UFD if and only if $S^{-1}R$ is a UFD. (Hint: By Exercise 2.10, it suffices to show that every prime of height 1 is principal. Use Exercise 4.10 to relate prime ideals in $R$ to prime ideals in the localization.)

##### Solution

---

### Problem 17

Let $F$ be a field, and recall the notion of characteristic of a ring; the characteristic of a field is either 0 or a prime integer.
• Show that $F$ has characteristic 0 if and only if it contains a copy of $\mathbb{Q}$ and that $F$ has characteristic $p$ if and only if it contains a copy of the field $\mathbb{Z}/p\mathbb{Z}.$
• Show that (in both cases) this determines the smallest subfield of $F$; it is called the prime subfield of $F$.

##### Solution

---

### Problem 18

Let $R$ be an integral domain. Prove that the invertible elements in $R[x]$ are the units of $R$, viewed as constant polynomials.

##### Solution

---

### Problem 19

An element $a\in R$ in a ring is said to be nilpotent if $a^{n}=0$ for some $n\ge 0$. Prove that if $a$ is nilpotent, then $1+a$ is a unit in $R$.

##### Solution

---

### Problem 20

Generalize the result of Exercise 4.18 as follows: let $R$ be a commutative ring, and let $f=a_{0}+a_{1}x+\cdots+a_{d}x^{d}\in R[x]$; prove that $f$ is a unit in $R[x]$ if and only if $a_{0}$ is a unit in $R$ and $a_{1}, \dots, a_{d}$ are nilpotent. (Hint: If $b_{0}+b_{1}x+\cdots+b_{e}x^{e}$ is the inverse of $f$, show by induction that $a_{d}^{i+1}b_{e-i}=0$ for all $i\ge 0$, and deduce that $a_{d}$ is nilpotent.)

##### Solution

---

### Problem 21

Establish the characterization of irreducible polynomials over a UFD given in Corollary 4.17.

##### Solution

---

### Problem 22

Let $k$ be a field, and let $f, g$ be two polynomials in $k[x, y]=k[x][y]$. Prove that if $f$ and $g$ have a nontrivial common factor in $k(x)[y]$, then they have a nontrivial common factor in $k[x, y]$.

##### Solution

---

### Problem 23

Let $R$ be a UFD, $K$ its field of fractions, $f(x)\in R[x]$, and assume $f(x)=\alpha(x)\beta(x)$ with $\alpha(x), \beta(x)$ in $K[x]$. Prove that there exists $c\in K$ such that $c\alpha(x)\in R[x], c^{-1}\beta(x)\in R[x]$, so that
$$ f(x)=(c\alpha(x))(c^{-1}\beta(x)) $$
splits $f(x)$ as a product of factors in $R[x]$.
Deduce that if $\alpha(x)\beta(x)=f(x)\in R[x]$ is monic and $\alpha(x)\in K[x]$ is monic, then $\alpha(x), \beta(x)$ are both in $R[x]$ and $\beta(x)$ is also monic.

##### Solution

---

### Problem 24

In the same situation as in Exercise 4.23, prove that the product of any coefficient of $\alpha$ with any coefficient of $\beta$ lies in $R$.

##### Solution

---

### Problem 25

Prove Fermat's last theorem for polynomials: the equation
$$ f^{n} + g^{n} = h^{n} $$
has no solutions in $\mathbb{C}[t]$ for $n > 2$ and $f, g, h$ not all constant. (Hint: First, prove that $f, g, h$ may be assumed to be relatively prime. Next, the polynomial $1-t^{n}$ factorizes in $\mathbb{C}[t]$ as $\prod_{i=1}^{n}(1-\zeta^{i}t)$ for $\zeta=e^{2\pi i/n}$; deduce that $f^{n}=\prod_{i=1}^{n}(h-\zeta^{i}g).$ Use unique factorization in $\mathbb{C}[t]$ to conclude that each of the factors $h-\zeta^{i}g$ is an $n$-th power. Now let $h-g=a^{n}, h-\zeta g=b^{n}, h-\zeta^{2}g=c^{n}$ (this is where the $n > 2$ hypothesis enters). Use this to obtain a relation $(\lambda a)^{n}+(\mu b)^{n}=(\nu c)^{n},$ where $\lambda, \mu, \nu$ are suitable complex numbers. What's wrong with this?)

##### Solution

---