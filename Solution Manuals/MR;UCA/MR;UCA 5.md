---
aliases:
  - Chapter 5
  - The Nullstellensatz
---
### Problem 1

Complete the proof of Proposition 5.7: $I(X)$ is prime implies that $X \subset k^n$ is irreducible.

##### Solution



---

### Problem 2

Describe the irreducible components of $V(J) \subset k^3$, for each of the following 3 ideals $J \subset k[X, Y, Z]$:

(1) $(Y^2 - X^4, X^2 - 2X^3 - X^2 Y + 2XY + Y^2 - Y)$,
(2) $(XY + YZ + XZ, XYZ)$
(3) $((X - Z)(X - Y)(X - 2Z), X^2 - Y^2 Z)$.

##### Solution



---

### Problem 3

For each of the varieties $V(J)$ of Ex. 5.2, find if possible an element $f \in I(V(J))$ with $f \notin J$.

##### Solution



---

### Problem 4

Let $k$ be algebraically closed. For $f \in k[X_1, \dots, X_n]$, write $V(f) \subset k^n$ for the hypersurface defined by $f = 0$. Prove that if $f$ is irreducible and $f \nmid g$ then $V(f) \not\subset V(g)$. \[Hint: there are two different methods of proof: either use the NSS, or eliminate one of the variables as in 1.5.\] Deduce that the irreducible components of a hypersurface $V(g) \subset k^n$ are of the form $V(f_i)$ where $g = \text{const} \cdot \prod f_i^{n_i}$.

##### Solution



---

### Problem 5

Let $k$ be algebraically closed and $F \in k[X_1, \dots, X_n]$ a reduced polynomial (that is, $F = \prod f_i$ with $f_i \nmid f_j$ distinct irreducible factors). Set $V = V(F) \subset k^n$. Prove that $F$ generates $I(V)$.

##### Solution



---

### Problem 6

Let $k$ be a field, not necessarily algebraically closed. For an ideal $J \subset k[X_1, \dots, X_n]$, and an extension field $k \subset K$, define a $K$-valued point of $V(J)$ to be a point $(a_1, \dots, a_n) \in K^n$ such that $f(a_1, \dots, a_n) = 0$ for all $f \in J$. State and prove a version of the Nullstellensatz in terms of $K$-valued points of $V(J)$ for all algebraic extension fields $K$ of $k$. (Compare 5.4.)

##### Solution



---

### Problem 7

This exercise is for the student who knows Galois theory. Let $k$ be a field and $k \subset K$ a Galois field extension with Galois group $G = \operatorname{Gal}(K/k)$. Prove that two $K$-valued points $(a_1, \dots, a_n)$ and $(b_1, \dots, b_n)$ of $V(J)$ correspond to the same maximal ideal of $k[X_1, \dots, X_n]$ if and only if there is an element $\sigma \in G$ such that $(a_1, \dots, a_n) = (\sigma(b_1), \dots, \sigma(b_n))$. \[Hint: how do you do this if $n = 1$?\]

##### Solution



---

### Problem 8

If $A$ is a Noetherian ring, prove that a closed set $X \subset \operatorname{Spec} A$ is irreducible if and only if $\mathcal{I}(X) = \bigcap_{P \in X} P$ is prime. \[Hint: set $I = \mathcal{I}(X)$. As in the proof of Proposition 5.7, suppose $I$ is not prime, so there exists $f, g \notin I$ with $fg \in I$. Consider
$$X = \mathcal{V}(I, f) \cup \mathcal{V}(I, g).$$
Conversely, if $X = X_1 \cup X_2$ with strictly smaller closed sets $X_1, X_2$, you have to show that $I = \mathcal{I}(X_1) \cap \mathcal{I}(X_2)$ is not prime.\]

##### Solution



---

### Problem 9

Prove that $\mathcal{V}(P) \subset \operatorname{Spec} A$ is the closure in the Zariski topology of the point $P$.

##### Solution



---

### Problem 10

Prove Remark 5.13.

##### Solution



---

### Problem 11

If $\varphi \colon B \to A$ is a ring homomorphism, show that ${}^a\varphi \colon \operatorname{Spec} A \to \operatorname{Spec} B$ defined by ${}^a\varphi(P) = \varphi^{-1}(P)$ is well defined and continuous for the Zariski topology.

##### Solution



---

### Problem 12

Let $A$ and $B$ be geometric rings over an algebraically closed field $k$, and $\varphi, {}^a\varphi$ as in Ex. 5.11. Describe ${}^a\varphi$ as a polynomial map between the varieties $V$ and $W$ corresponding to $A$ and $B$.

##### Solution



---