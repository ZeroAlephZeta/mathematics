---
aliases:
  - Section 5
---
### Problem 1

Let $p>0$ be a prime integer. Prove that the additive group of a finite field with $p^{d}$ elements is isomorphic to $(\mathbb{Z}/p\mathbb{Z})^{d}.$

##### Solution

---

### Problem 2

Prove that every element of a finite field F is a sum of two squares in F. (Hint: Keep in mind that the multiplicative group of F is cyclic.)

##### Solution

---

### Problem 3

Find an explicit isomorphism
$$\frac{\mathbb{F}_{2}[x]}{(x^{3}+x^{2}+1)}\xrightarrow{\sim}\frac{\mathbb{F}_{2}[x]}{(x^{3}+x+1)}.$$

##### Solution

---

### Problem 4

Find all irreducible polynomials of degree 4 over $\mathbb{F}_{2}$, and count those of degree 5.

##### Solution

---

### Problem 5

Find the number of irreducible polynomials of degree 12 over $\mathbb{F}_{9}.$

##### Solution

---

### Problem 6

Write out explicitly the action of the cyclic group $C_{4}$ on $\mathbb{F}_{16}$, in terms of any realization of this field as a quotient of $\mathbb{F}_{2}[x].$

##### Solution

---

### Problem 7

Let p be a prime integer. View the Frobenius automorphism $\varphi:\mathbb{F}_{p^{d}}\rightarrow\mathbb{F}_{p^{d}}$ as a linear transformation of the $\mathbb{F}_{p}$-vector space $\mathbb{F}_{p^{d}}$. Find the rational canonical form of $\varphi$. (Adapt the proof of Proposition 5.8 to show that the minimal polynomial of $\varphi$ is $x^{d}-1.)$

##### Solution

---

### Problem 8

For a prime p, find the factorization of $\Phi_{p}(x)$ over $\mathbb{F}_{p}$.

##### Solution

---

### Problem 9

Find all cyclotomic polynomials $\Phi_{n}(x)$ for $1\le n\le 15.$ Compute $\Phi_{105}(x).$

##### Solution

---

### Problem 10

Find the cyclotomic polynomials $\Phi_{2^{m}}(x)$ for all $m\ge 0.$

##### Solution

---

### Problem 11

Prove that if n is odd, then $\Phi_{2n}(x)=\Phi_{n}(-x).$ (Hint: Draw the primitive 14-th roots of 1 side-by-side to the primitive 7-th roots of 1; then go back to Exercise II.2.15 to justify the fact you observe.)

##### Solution

---

### Problem 12

Let a, n be positive integers, with $a>1.$ Prove that if $\Phi_{n}(a)$ divides $a-1$, then $n=1.$ (Remember that $\Phi_{n}(a)$ is a product of complex numbers $a-\zeta;$ where $\zeta$ is a primitive n-th root of 1. What does this tell you about the size of $\Phi_{n}(a)?$)

##### Solution

---

### Problem 13

Let a, d, n be positive integers, with $d<n$ and $a>1.$ Assume that $a^{d}-1$ divides $a^{n}-1.$ Prove that $\Phi_{n}(a)$ divides the quotient $(a^{n}-1)/(a^{d}-1).$ (Hint: Exercise V.2.13.)

##### Solution

---

### Problem 14

Let R be a finite division ring.
• Prove that the center of R is isomorphic to $\mathbb{F}_{q},$ for q a prime power. Prove that $|R|=q^{n}$ for some n.
• For every $r\in R$, prove that the centralizer of r in the multiplicative group $(R^{*},\cdot)$ has order $q^{d}-1$ for some $d\le n$.
• Prove that there are integers $d_{1},...,d_{r}<n$ such that
$$q^{n}-1=q-1+\sum_{i=1}^{r}\frac{q^{n}-1}{q^{d_{i}}-1}.$$
• Deduce that $\Phi_{n}(q)$ divides $q-1$ and hence $n=1.$
• Conclude that R equals its center, showing that R is commutative.
Thus, every finite division ring is a field: this is Wedderburn's little theorem.

##### Solution

---

### Problem 15

Let a, p, n be integers, with p, n positive and p prime, $p \nmid n$.
• Show that $x^{n}-1$ has no multiple roots modulo p.
• Show that if p divides $\Phi_{n}(a)$, then $a^{n}\equiv 1$ modulo p. (In particular, $p \nmid a$, so $[a]_{p}\in(\mathbb{Z}/p\mathbb{Z})^{*}.$)
• Show that if p divides $\Phi_{n}(a)$, then $a^{d}\not\equiv 1$ modulo p for every $d<n$.
• Deduce that $p|\Phi_{n}(a)$ if and only if the order of $[a]_{p}$ in $(\mathbb{Z}/p\mathbb{Z})^{*}$ is n.
• Compute $\Phi_{15}(9)$, and show it is divisible by 31.

##### Solution

---

### Problem 16

If q is a prime that divides $a^{n}-1$ and does not divide $a^{d}-1$ for any $d<n$, then q is said to be a primitive prime divisor of $a^{n}-1.$ By Exercise 5.15, if $q \nmid n$ and $q|\Phi_{n}(a)$, then q is a primitive prime divisor of $a^{n}-1.$ The Birkhoff-Vandiver theorem asserts that $a^{n}-1$ has primitive prime divisors for all but a very short list of exceptions.
Assuming this statement, give another proof of Wedderburn's theorem. Let R be a finite division ring.
• Prove that there is a prime p such that $|R|=p^{n}$ for some integer n.
• If $n=1$, then $R\cong\mathbb{F}_{p}.$ If $n=2$ or if $p=2$ and $n=6$, then R is commutative.
• Therefore, by Birkhoff-Vandiver we may assume that $p^{n}-1$ has a primitive prime divisor $p^{\prime}.$
• Prove that there is an element a of order $p^{\prime}$ in the multiplicative group $(R^{*},\cdot)$ of R.
• Prove that R is the only sub-division ring of R containing a.
• Prove that the centralizer of a in R is R itself; deduce that a is in the center of R.
• Prove that the center of R is R: this shows that R is commutative.

##### Solution

---

### Problem 17

Let a, p, n be integers, with p, n positive and p prime, $p \nmid n$. Assume that p divides $\Phi_{n}(a).$ Prove that $p\equiv 1 \pmod n.$

##### Solution

---

### Problem 18

Let $n>0$ be any integer. Prove that there are infinitely many prime integers $\equiv 1 \pmod n.$ (Use Exercise 5.17 together with Exercise V.2.25.)

##### Solution

---

### Problem 19

Prove that the regular n-gon can be constructed by straightedge and compass only if $n=2^{m}p_{1}...p_{r}$, where $m\ge 0$ and the factors $p_{i}$ are distinct Fermat primes.

##### Solution

---

### Problem 20

Recall from Exercise 1.10 that every field extension of degree $\le r$ over a field k is a sub-k-algebra of the ring of matrices $\mathcal{M}_{n}(k).$ Prove that if k is finite or has characteristic 0, then every extension of k contained in $\mathcal{M}_{n}(k)$ has degree $\le n.$

##### Solution

---

### Problem 21

Prove that if $k\subseteq F$ is the splitting field of a separable polynomial, then it is the splitting field of an irreducible separable polynomial.

##### Solution

---

### Problem 22

Let k be an infinite field. If $F=k(\alpha_{1},...,\alpha_{r})$, with each $\alpha_{i}$ separable over k, prove that there exist $c_{1},...,c_{r}\in k$ such that $F=k(c_{1}\alpha_{1}+\cdot\cdot\cdot+c_{r}\alpha_{r}).$

##### Solution

---

### Problem 23

Let k be a field, and let $n>0$ be an integer. Assume that there are no irreducible polynomials of degree n in $k[x].$ Prove that there are no separable extensions of k of degree n.

##### Solution

---