---
aliases:
  - Chapter 4
  - Finite Extensions and Noether Normalisation
---
### Problem 1

(a) $k[X^2] \subset k[X]$ is a finite extension, hence integral. Find the integral dependence relation for any $f \in k[X]$.

(b) Find the integral dependence relation over $\mathbb{Z}$ satisfied by an element $a + b\tau \in \mathbb{Z}[\tau]$, where $\tau$ is the "golden ratio" (see 4.1).

##### Solution



---

### Problem 2

$A \subset B$ is a ring extension. If $y, z \in B$ satisfy quadratic integral dependence relations $y^2 + ay + b = 0$ and $z^2 + cz + d = 0$ over $A$, find explicit integral dependence relations for $y + z$ and $yz$. [Hint: start by assuming $1/2 \in A$ and completing the square.]

##### Solution



---

### Problem 3

If $y, z \in B$ are integral over a subring $A$, use elementary symmetric functions to prove that so are $y + z$ and $yz$. [Hint: there exists an extension ring in which the monic relations $f, g$ for $y, z$ split into linear factors. The coefficients of $f, g$ are the elementary symmetric functions in the roots $y_i, z_j$. You have to prove that the elementary symmetric functions in $y_i + z_j$ can be expressed in terms of them.] Trying to calculate explicitly the monic relation for $y + z$ in any case with $\deg f, \deg g \ge 3$ will convince you of the advantage of the more abstract "finite versus integral" method.

##### Solution



---

### Problem 4

Let $n$ be a square-free integer, and consider the quadratic number field $k = \mathbb{Q}(\sqrt{n})$; prove that $\alpha = a + b\sqrt{n} \in k$ is integral over $\mathbb{Z}$ if and only if either $a, b \in \mathbb{Z}$ or $n \equiv 1 \bmod 4$ and $a \equiv b \equiv 1/2 \bmod \mathbb{Z}$.

##### Solution



---

### Problem 5

Let $A = k[X, Y]/(Y^2 - X^2 - X^3)$. As in 4.4, Example (iii), prove that the normalisation of $A$ is $k[t]$ where $t = Y/X$.

##### Solution



---

### Problem 6

Let $A = k[X]$, and $f \in A$; then set $B = k[X, Y]/(Y^2 - f)$. Find the necessary and sufficient condition that $f$ must satisfy in order for $B$ to be an integral domain. Assume this holds, and write $K$ for the field of fraction of $B$, that is $K = k(X)(\sqrt{f})$. For any $\alpha \in K$, write down a polynomial $h(T) \in A[T]$ such that $h(\alpha) = 0$. [Hint: Write $\alpha = a + b\sqrt{f}$ with $a, b \in K(X)$.]

Show that $B$ is normal if and only if $f$ has no square factors. If $B$ is not normal, show how to obtain its normalisation in terms of $f$.

##### Solution



---

### Problem 7

Find the normalisation of the rings (i) $k[X, Y]/(Y^3 - X^5)$, and (ii) $k[X, Y]/(Y^5 - X^{19})$.

##### Solution



---

### Problem 8

Let $n \in \mathbb{Z}$ be a number not divisible by any $p^3$. Find the normalisation of $\mathbb{Z}[\sqrt[3]{n}]$. [Hint: suppose $n = l^2 m$; then the field $\mathbb{Q}(\sqrt[3]{n})$ also contains $\sqrt[3]{lm^2}$. Write any element of $\mathbb{Q}(\sqrt[3]{n})$ in the form $\alpha = a + b\sqrt[3]{n} + c\sqrt[3]{lm^2}$ with $a, b, c \in \mathbb{Q}$, and calculate its minimal polynomial over $\mathbb{Q}$.]

##### Solution



---

### Problem 9

Let $k$ be an arbitrary field, and
$$A = k[X, Y, Z]/(X^2 - Y^3 - 1, XZ - 1);$$
find $\alpha, \beta \in k$ such that $A$ is integral over $B = k[X + \alpha Y + \beta Z]$, and for your choice write down a set of generators of $A$ as a $B$-module.

##### Solution



---

### Problem 10

Suppose $k = \mathbb{F}_q$ is a finite field with $q$ elements; give an example of $f \in k[X, Y]$ such that for every $\alpha \in k$, the ring $A = k[X, Y]/(f)$ is not finitely generated as a module over $B_\alpha = k[X - \alpha Y]$. (In other words, the alternative proof of 4.8 does not work in this case.) \[Hint: use the fact that $\alpha^q = \alpha$ for all $\alpha \in k$.]

##### Solution



---

### Problem 11

Assuming that the field $k$ is infinite, complete the alternative proof of the Main Claim 4.6 discussed in 4.8: let $\alpha_1, \dots, \alpha_{n-1} \in k$, and set $y_i^* = y_i - \alpha_i y_n$ for $i = 1, \dots, n - 1$. Then in $A$,
$$G(y_1^*, \dots, y_{n-1}^*, y_n) = F(y_i^* + \alpha_i y_n, y_n) = 0.$$
If $F$ has degree $d$, then the coefficient of $y_n^d$ in $G$ is
$$G = F_*(\alpha_1, \dots, \alpha_{n-1}, 1) \cdot y_n^d + \text{lower order terms in } y_n,$$
where $F_*$ is the homogeneous piece of $F$ of degree $d$. Prove that for an infinite field $k$, and any homogeneous $F_* \ne 0$, there exist elements $\alpha_1, \dots, \alpha_{n-1} \in k$ such that $F_*(\alpha_1, \dots, \alpha_{n-1}, 1) \ne 0$. Then for this choice, the relation $G(y_1^*, \dots, y_{n-1}^*, y_n) = 0$ is an integral dependence relation for $y_n$ over $A' = k[y_1^*, \dots, y_{n-1}^*]$.

##### Solution



---

### Problem 12

(i) Let $A \subset B$ be a finite ring extension and $P \subset A$ a prime ideal; prove that there exists at least one prime ideal $Q$ of $B$ with $Q \cap A = P$. \[Hint: use Nakayama's lemma to deduce that $PB \ne B$.\]

(ii) If $k$ is a field and $k \subset B$ a finite ring extension, prove that $B$ has only finitely many prime ideals $Q$. \[Hint: prove that, if $P$ is a prime ideal, then $k(P) = B/P$ is a field extension of $k$. Let $B = k[x_1, \dots, x_n]$, and let $f_i(x_i) = 0$ be relations for $x_i$ over $k$. Then there exists a field extension $k \subset K$ in which $f_i$ has a full set of roots $\alpha_{ij}$. Every field extension $k \subset k(P)$ (up to isomorphism) is obtained by sending each $x_i$ to some $\alpha_{ij}$, which gives only finitely many choices.\]

(iii) Look forward to Ex. 6.7 to see that in the general situation of (i), there are only finitely many prime ideals $Q$ of $B$ with $Q \cap A = P$.

##### Solution



---