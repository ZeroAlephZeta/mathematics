---
aliases:
  - Section 6
---
### Problem 1

Generalize the CRT for two ideals, as follows. Let $I, J$ be ideals in a commutative ring $R$; prove that there is an exact sequence of $R$-modules
$$ 0\longrightarrow I\cap J\longrightarrow R\xrightarrow{\varphi}\frac{R}{I}\times\frac{R}{J}\longrightarrow\frac{R}{I+J}\longrightarrow 0 $$
where $\varphi$ is the natural map. (Also, explain why this implies the first part of Theorem 6.1, for $k=2$.)

##### Solution

---

### Problem 2

Let $R$ be a commutative ring, and let $a\in R$ be an element such that $a^{2}=a$. Prove that $R\cong R/(a)\times R/(1-a)$.
Show that the multiplication in $R$ endows the ideal $(a)$ with a ring structure, with $a$ as the identity. Prove that $(a)\cong R/(1-a)$ as rings. Prove that $R\cong(a)\times(1-a)$ as rings.

##### Solution

---

### Problem 3

Recall (Exercise 3.15) that a ring $R$ is called Boolean if $a^{2}=a$ for all $a\in R$. Let $R$ be a finite Boolean ring; prove that $R\cong\mathbb{Z}/2\mathbb{Z}\times\cdots\times\mathbb{Z}/2\mathbb{Z}$.

##### Solution

---

### Problem 4

Let $R$ be a finite commutative ring, and let $p$ be the smallest prime dividing $|R|$. Let $I_{1}, \dots, I_{k}$ be proper ideals such that $I_{i}+I_{j}=(1)$ for $i\ne j$. Prove that $k\le log_{p}|R|$. (Hint: Prove $|R|^{k-1}\le|I_{1}|\cdots|I_{k}|\le(|R|/p)^{k}$.)

##### Solution

---

### Problem 5

Show that the map $\mathbb{Z}[x]\rightarrow\mathbb{Z}[x]/(2)\times\mathbb{Z}[x]/(x)$ is not surjective.

##### Solution

---

### Problem 6

Let $R$ be a UFD.
• Let $a, b\in R$ such that $gcd(a, b)=1$. Prove that $(a)\cap(b)=(ab)$.
• Under the hypotheses of Corollary 6.4 (but only assuming that $R$ is a UFD) prove that the function is injective.

##### Solution

---

### Problem 7

Find a polynomial $f\in\mathbb{Q}[x]$ such that $f\equiv 1 \pmod{(x^{2}+1)}$ and $f\equiv x \pmod{x^{100}}.$

##### Solution

---

### Problem 8

Let $n\in\mathbb{Z}$ be a positive integer and $n=p_{1}^{a_{1}}\cdots p_{r}^{a_{r}}$ its prime factorization. By the classification theorem for finite abelian groups (or, in fact, simpler considerations; cf. Exercise II.4.9)
$$ \frac{\mathbb{Z}}{(n)}\cong\frac{\mathbb{Z}}{(p_{1}^{a_{1}})}\times\cdots\times\frac{\mathbb{Z}}{(p_{r}^{a_{r}})} $$
as abelian groups.
• Use the CRT to prove that this is in fact a ring isomorphism.
• Prove that
$$ (\frac{\mathbb{Z}}{(n)})^{*}\cong(\frac{\mathbb{Z}}{(p_{1}^{a_{1}})})^{*}\times\cdots\times(\frac{\mathbb{Z}}{(p_{r}^{a_{r}})})^{*} $$
• Recall (Exercise II.6.14) that Euler's $\phi$-function $\phi(n)$ denotes the number of positive integers $< n$ that are relatively prime to $n$. Prove that
$$ \phi(n)=p_{1}^{a_{1}-1}(p_{1}-1)\cdots p_{r}^{a_{r}-1}(p_{r}-1). $$

##### Solution

---

### Problem 9

Let $I$ be an ideal of $\mathbb{Z}[i]$. Prove that $\mathbb{Z}[i]/I$ is finite.

##### Solution

---

### Problem 10

Let $z, w\in\mathbb{Z}[i]$. Show that if $z$ and $w$ are associates, then $N(z)=N(w)$. Show that if $w\in(z)$ and $N(z)=N(w)$, then $z$ and $w$ are associates.

##### Solution

---

### Problem 11

Prove that the irreducible elements in $\mathbb{Z}[i]$ are, up to associates: $1+i$; the integer primes congruent to $3 \pmod 4$; and the elements $a\pm bi$ with $a^{2}+b^{2}$ an integer prime congruent to $1 \pmod 4$.

##### Solution

---

### Problem 12

Prove Lemma 6.5 without any 'visual' aid. (Hint: Let $z=a+bi, w=c+di$ be Gaussian integers, with $w\ne 0$. Then $z/w=\frac{ac+bd}{c^{2}+d^{2}}+i\frac{bc-ad}{c^{2}+d^{2}}$. Find integers $e, f$ such that $|e-\frac{ac+bd}{c^{2}+d^{2}}|\le\frac{1}{2}$ and $|f-\frac{bc-ad}{c^{2}+d^{2}}|\le\frac{1}{2}$, and set $q=e+if$. Prove that $N(\frac{z}{w}-q)\le\frac{1}{2}$. Why does this do the job?)

##### Solution

---

### Problem 13

Consider the set $\mathbb{Z}[\sqrt{2}]=\{a+b\sqrt{2}|a, b\in\mathbb{Z}\}\subseteq\mathbb{C}$.
• Prove that $\mathbb{Z}[\sqrt{2}]$ is a ring, isomorphic to $\mathbb{Z}[t]/(t^{2}-2)$.
• Prove that the function $N:\mathbb{Z}[\sqrt{2}]\rightarrow\mathbb{Z}$ defined by $N(a+b\sqrt{2})=a^{2}-2b^{2}$ is multiplicative: $N(zw)=N(z)N(w)$.
• Prove that $\mathbb{Z}[\sqrt{2}]$ has infinitely many units.
• Prove that $\mathbb{Z}[\sqrt{2}]$ is a Euclidean domain, by using the absolute value of $N$ as valuation. (Hint: Follow the same steps as in Exercise 6.12.)

##### Solution

---

### Problem 14

Working as in Exercise 6.13, prove that $\mathbb{Z}[\sqrt{-2}]$ is a Euclidean domain. (Use the norm $N(a+b\sqrt{-2})=a^{2}+2b^{2}$.)
If you are particularly adventurous, prove that $\mathbb{Z}[(1+\sqrt{d})/2]$ is also a Euclidean domain for $d=-3, -7, -11$. (You can still use the norm defined by $N(a+b\sqrt{d})=a^{2}-db^{2}$; note that this is still an integer on $\mathbb{Z}[(1+\sqrt{d})/2]$, if $d\equiv 1 \pmod 4$.)

##### Solution

---

### Problem 15

Give an elementary proof (using modular arithmetic) of the fact that if an integer $n$ is congruent to $3 \pmod 4$, then it is not the sum of two squares.

##### Solution

---

### Problem 16

Prove that if $m$ and $n$ are two integers both of which can be written as sums of two squares, then $mn$ can also be written as the sum of two squares.

##### Solution

---

### Problem 17

Let $n$ be a positive integer.
• Prove that $n$ is a sum of two squares if and only if it is the norm of a Gaussian integer $a+bi$.
• By factoring $a^{2}+b^{2}$ in $\mathbb{Z}$ and $a+bi$ in $\mathbb{Z}[i]$, prove that $n$ is a sum of two squares if and only if each integer prime factor $p$ of $n$ such that $p\equiv 3 \pmod 4$ appears with an even power in $n$.

##### Solution

---

### Problem 18

One ingredient in the proof of Lagrange's theorem on four squares is the following result, which can be proven by completely elementary means. Let $p>0$ be an odd prime integer. Then there exists an integer $n, 0<n<p$, such that $np$ may be written as $1+a^{2}+b^{2}$ for two integers $a, b$. Prove this result, as follows:
• Prove that the numbers $a^{2}, 0\le a\le(p-1)/2,$ represent $(p+1)/2$ distinct congruence classes $\pmod p$.
• Prove the same for numbers of the form $-1-b^{2}, 0\le b\le(p-1)/2$.
• Now conclude, using the pigeon-hole principle.

##### Solution

---

### Problem 19

Let $\mathbb{I}\subseteq\mathbb{H}$ be the set of quaternions of the form $\frac{a}{2}(1+i+j+k)+bi+cj+dk$ with $a, b, c, d\in\mathbb{Z}$.
• Prove that $\mathbb{I}$ is a (noncommutative) subring of the ring of quaternions.
• Prove that the norm $N(w)$ of an integral quaternion $w\in\mathbb{I}$ is an integer and $N(w_{1}w_{2})=N(w_{1})N(w_{2})$.
• Prove $\mathbb{I}$ has exactly 24 units in $\mathbb{I}: \pm 1, \pm i, \pm j, \pm k,$ and $\frac{1}{2}(\pm 1\pm i\pm j\pm k)$.
• Prove that every $w\in\mathbb{I}$ is an associate of an element $a+bi+cj+dk\in\mathbb{I}$ with $a, b, c, d\in\mathbb{Z}$.

##### Solution

---

### Problem 20

Let $\mathbb{I}$ be as in Exercise 6.19. Prove that $\mathbb{I}$ shares most good properties of a Euclidean domain, notwithstanding the fact that it is noncommutative.
• Let $z, w\in\mathbb{I}$, with $w\ne 0$. Prove that $\exists q, r\in\mathbb{I}$ such that $z=qw+r$, with $N(r)<N(w)$.
• Prove that every left-ideal in $\mathbb{I}$ is of the form $\mathbb{I}w$ for some $w\in\mathbb{I}$.
• Prove that every $z, w\in\mathbb{I}$, not both zero, have a 'greatest common right-divisor' $d$ in $\mathbb{I}$, of the form $\alpha z+\beta w$ for $\alpha, \beta\in\mathbb{I}.$

##### Solution

---

### Problem 21

Prove Lagrange's theorem on four squares. Use notation as in Exercises 6.19 and 6.20.
• Let $z\in\mathbb{I}$ and $n\in\mathbb{Z}$. Prove that the greatest common right-divisor of $z$ and $n$ in $\mathbb{I}$ is 1 if and only if $(N(z), n)=1$ in $\mathbb{Z}$. (If $\alpha z+\beta n=1$, then $N(\alpha)N(z)=N(1-\beta n)=(1-\beta n)(1-\overline{\beta}n)$, where $\overline{\beta}$ is obtained by changing the signs of the coefficients of $i, j, k$. Expand, and deduce that $(N(z), n)|1.)$
• For an odd prime integer $p$, use Exercise 6.18 to obtain an integral quaternion $z=1+ai+bj$ such that $p|N(z)$. Prove that $z$ and $p$ have a common right-divisor that is not a unit and not an associate of $p$.
• Say that $w\in\mathbb{I}$ is irreducible if $w=\alpha\beta$ implies that either $\alpha$ or $\beta$ is a unit. Prove that integer primes are not irreducible in $\mathbb{I}$. Deduce that every positive prime integer is the norm of some integral quaternion.
• Prove that every positive integer is the norm of some integral quaternion.
• Finally, use the last point of Exercise 6.19 to deduce that every positive integer may be written as the sum of four perfect squares.

##### Solution

---