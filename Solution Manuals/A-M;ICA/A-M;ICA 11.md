---
aliases:
  - Chapter 11
  - Dimension Theory
---
### Problem 1

Let $f \in k[x_1, \dots, x_n]$ be an irreducible polynomial over an algebraically closed field $k$. A point $P$ on the variety $f(x) = 0$ is non-singular $\iff$ not all the partial derivatives $\partial f/\partial x_i$ vanish at $P$. Let $A = k[x_1, \dots, x_n]/(f)$, and let $\mathfrak{m}$ be the maximal ideal of $A$ corresponding to the point $P$. Prove that $P$ is non-singular $\iff A_{\mathfrak{m}}$ is a regular local ring.

\[By (11.18) we have $\dim A_{\mathfrak{m}} = n - 1$. Now
$$\mathfrak{m}/\mathfrak{m}^2 \cong (x_1, \dots, x_n)/(x_1, \dots, x_n)^2 + (f)$$
and has dimension $n - 1$ if and only if $f \notin (x_1, \dots, x_n)^2$.\]

##### Solution

---

### Problem 2

In (11.21) assume that $A$ is complete. Prove that the homomorphism $k[[t_1, \dots, t_d]] \to A$ given by $t_i \mapsto x_i$ ($1 \le i \le d$) is injective and that $A$ is a finitely-generated module over $k[[t_1, \dots, t_d]]$. \[Use (10.24).\]

##### Solution

---

### Problem 3

Extend (11.25) to non-algebraically-closed fields. \[If $\bar{k}$ is the algebraic closure of $k$, then $\bar{k}[x_1, \dots, x_n]$ is integral over $k[x_1, \dots, x_n]$.\]

##### Solution

---

### Problem 4

An example of a Noetherian domain of infinite dimension (Nagata). Let $k$ be a field and let $A = k[x_1, x_2, \dots, x_n, \dots]$ be a polynomial ring over $k$ in a countably infinite set of indeterminates. Let $m_1, m_2, \dots$ be an increasing sequence of positive integers such that $m_{i+1} - m_i > m_i - m_{i-1}$ for all $i > 1$. Let $\mathfrak{p}_i = (x_{m_i+1}, \dots, x_{m_{i+1}})$ and let $S$ be the complement in $A$ of the union of the ideals $\mathfrak{p}_i$.

Each $\mathfrak{p}_i$ is a prime ideal and therefore the set $S$ is multiplicatively closed. The ring $S^{-1}A$ is Noetherian by Chapter 7, Exercise 9. Each $S^{-1}\mathfrak{p}_i$ has height equal to $m_{i+1} - m_i$, hence $\dim S^{-1}A = \infty$.

##### Solution

---

### Problem 5

Reformulate (11.1) in terms of the Grothendieck group $K(A_0)$ (Chapter 7, Exercise 26).

##### Solution

---

### Problem 6

Let $A$ be a ring (not necessarily Noetherian). Prove that
$$1 + \dim A \le \dim A[x] \le 1 + 2\dim A.$$
\[Let $f: A \to A[x]$ be the embedding and consider the fiber of $f^*: \operatorname{Spec}(A[x]) \to \operatorname{Spec}(A)$ over a prime ideal $\mathfrak{p}$ of $A$. This fiber can be identified with the spectrum of $k \otimes_A A[x] \cong k[x]$, where $k$ is the residue field at $\mathfrak{p}$ (Chapter 3, Exercise 21), and $\dim k[x] = 1$. Now use Exercise 7(ii) of Chapter 4.\]

##### Solution

---

### Problem 7

Let $A$ be a Noetherian ring. Then
$$\dim A[x] = 1 + \dim A,$$
and hence, by induction on $n$,
$$\dim A[x_1, \dots, x_n] = n + \dim A.$$
\[Let $\mathfrak{p}$ be a prime ideal of height $m$ in $A$. Then there exist $a_1, \dots, a_m \in \mathfrak{p}$ such that $\mathfrak{p}$ is a minimal prime ideal belonging to the ideal $\mathfrak{a} = (a_1, \dots, a_m)$. By Exercise 7 of Chapter 4, $\mathfrak{p}[x]$ is a minimal prime ideal of $\mathfrak{a}[x]$ and therefore $\operatorname{height} \mathfrak{p}[x] \le m$. On the other hand, a chain of prime ideals $\mathfrak{p}_0 \subset \mathfrak{p}_1 \subset \dots \subset \mathfrak{p}_m = \mathfrak{p}$ gives rise to a chain $\mathfrak{p}_0[x] \subset \dots \subset \mathfrak{p}_m[x] = \mathfrak{p}[x]$, hence $\operatorname{height} \mathfrak{p}[x] \ge m$. Hence $\operatorname{height} \mathfrak{p}[x] = \operatorname{height} \mathfrak{p}$. Now use the argument of Exercise 6.\]

##### Solution

---