---
aliases:
  - Section 4
---
### Problem 1

Prove that if $R$ is an integral domain and $M$ is an $R$-module, then $Tor(M)$ is a submodule of $M$. Give an example showing that the hypothesis that $R$ is an integral domain is necessary.

##### Solution

---

### Problem 2

Let $M$ be a module over an integral domain $R$, and let $N$ be a torsion-free module. Prove that $Hom_{R}(M,N)$ is torsion-free. In particular, $Hom_{R}(M,R)$ is torsion-free.

##### Solution

---

### Problem 3

Prove that an integral domain $R$ is a PID if and only if every submodule of $R$ itself is free.

##### Solution

---

### Problem 4

Let $R$ be a commutative ring and $M$ an $R$-module.
• Prove that $Ann(M)$ is an ideal of $R$.
• If $R$ is an integral domain and $M$ is finitely generated, prove that $M$ is torsion if and only if $Ann(M)\ne 0$.
• Give an example of a torsion module $M$ over an integral domain, such that $Ann(M)=0$.

##### Solution

---

### Problem 5

Let $M$ be a module over a commutative ring $R$. Prove that an ideal $I$ of $R$ is the annihilator of an element of $M$ if and only if $M$ contains an isomorphic copy of $R/I$ (viewed as an $R$-module). The associated primes of $M$ are the prime ideals among the ideals $Ann(m)$, for $m\in M$.

##### Solution

---

### Problem 6

Let $M$ be a module over a commutative ring $R$, and consider the family of ideals $Ann(m)$, as $m$ ranges over the nonzero elements of $M$. Prove that the maximal elements in this family are prime ideals of $R$. Conclude that if $R$ is Noetherian, then $Ass_{R}(M)\ne\emptyset$.

##### Solution

---

### Problem 7

Let $R$ be a commutative Noetherian ring, and let $M$ be a finitely generated module over $R$. Prove that $M$ admits a finite series
$$ M=M_{0}\supseteq M_{1}\supseteq\cdots\supseteq M_{m}=\langle 0\rangle $$
in which all quotients $M_{i}/M_{i+1}$ are of the form $R/\mathfrak{p}$ for some prime ideal $\mathfrak{p}$ of $R$. (Hint: Use Exercises 4.5 and 4.6 to show that $M$ contains an isomorphic copy $M^{\prime}$ of $R/\mathfrak{p}_{1}$ for some prime $\mathfrak{p}_{1}$. Then do the same with $M/M^{\prime}$ producing an $M^{\prime\prime}\supseteq M^{\prime}$ such that $M^{\prime\prime}/M^{\prime}\cong R/\mathfrak{p}_{2}$ for some prime $\mathfrak{p}_{2}$.)

##### Solution

---

### Problem 8

Let $R$ be a commutative Noetherian ring, and let $M$ be a finitely generated module over $R$. Prove that every prime in $Ass_{R}(M)$ appears in the list of primes produced by the procedure presented in Exercise 4.7. In particular, if $M$ is a finitely generated module over a Noetherian ring, then $Ass(M)$ is finite.

##### Solution

---

### Problem 9

Let $M$ be a module over a commutative Noetherian ring $R$. Prove that the union of all annihilators of nonzero elements of $M$ equals the union of all associated primes of $M$. Deduce that the union of the associated primes of a Noetherian ring $R$ (viewed as a module over itself) equals the set of zero-divisors of $R$.

##### Solution

---

### Problem 10

Let $R$ be a commutative Noetherian ring. One can prove that the minimal primes of $Ann(M)$ are in $Ass(M)$. Assuming this, prove that the intersection of the associated primes of a Noetherian ring $R$ (viewed as a module over itself) equals the nilradical of $R$.

##### Solution

---

### Problem 11

Review the notion of presentation of a group, and relate it to the notion of presentation of a module.

##### Solution

---

### Problem 12

Let $\mathfrak{p}$ be a prime ideal of a polynomial ring $k[x_{1},\dots,x_{n}]$ over a field $k$, and let $R=k[x_{1},\dots,x_{n}]/\mathfrak{p}$. Prove that every finitely generated module over $R$ has a finite presentation.

##### Solution

---

### Problem 13

Let $R$ be a commutative ring. A tuple $(a_{1},a_{2},\dots,a_{n})$ of elements of $R$ is a regular sequence if $a_{1}$ is a non-zero-divisor in $R, a_{2}$ is a non-zero-divisor modulo $(a_{1}), a_{3}$ is a non-zero-divisor modulo $(a_{1},a_{2})$, and so on. For $a, b$ in $R$, consider the following complex of $R$-modules:
$$ 0\longrightarrow R\xrightarrow{d_{2}} R\oplus R\xrightarrow{d_{1}} R\xrightarrow{\pi} \frac{R}{(a,b)}\longrightarrow 0 $$
where $\pi$ is the canonical projection, $d_{1}(r,s)=ra+sb$, and $d_{2}(t)=(bt,-at)$.
• Prove that this is indeed a complex, for every $a$ and $b$.
• Prove that if $(a, b)$ is a regular sequence, this complex is exact.

##### Solution

---

### Problem 14

Let $a, b, c\in R$. Consider the following complex:
$$ 0\longrightarrow R\xrightarrow{d_{3}} R\oplus R\oplus R \xrightarrow{d_{2}} R\oplus R\oplus R \xrightarrow{d_{1}} R\xrightarrow{\pi} \frac{R}{(a,b,c)}\longrightarrow 0 $$
where $\pi$ is the canonical projection and the matrices for $d_{1}, d_{2}, d_{3}$ are, respectively,
$(a \quad b \quad c)$, $\begin{pmatrix}0&-c&b\\ c&0&-a\\ -b&a&0\end{pmatrix}$, $\begin{pmatrix}a\\ b\\ c\end{pmatrix}$
• Prove that this is indeed a complex, for every $a, b, c$.
• Prove that if $(a, b, c)$ is a regular sequence, this complex is exact.

##### Solution

---

### Problem 15

View $\mathbb{Z}$ as a module over the ring $R=\mathbb{Z}[x,y]$, where $x$ and $y$ act by 0. Find a free resolution of $\mathbb{Z}$ over $R$.

##### Solution

---

### Problem 16

Let $\varphi:R^{n}\rightarrow R^{m}$ and $\psi:R^{p}\rightarrow R^{q}$ be two $R$-module homomorphisms, and let $\varphi\oplus\psi:R^{n}\oplus R^{p}\rightarrow R^{m}\oplus R^{q}$ be the morphism induced on direct sums. Prove that $coker(\varphi\oplus\psi)=coker~\varphi\oplus coker~\psi.$

##### Solution

---

### Problem 17

Determine (as a better known entity) the module represented by the matrix
$$ \begin{pmatrix}1+3x&2x&3x\\ 1+2x&1+2x-x^{2}&2x\\ x&x^{2}&x\end{pmatrix} $$
over the polynomial ring $k[x]$ over a field.

##### Solution

---m