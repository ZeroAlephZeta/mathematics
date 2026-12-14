---
aliases:
  - Chapter 8
  - DVRs and Normal Intergal Domains
---
### Problem 1

Using Nakayama's lemma, show that if $(A, m)$ is a Noetherian local ring then the maximal ideal $m$ is principal if and only if $m/m^2$ is 1-dimensional over $k = A/m$. Deduce from Proposition 8.3 that $A$ is a DVR if and only if $A$ is Noetherian, local with $\operatorname{Spec} A = \{0, m\}$, and $m/m^2$ is 1-dimensional over $k = A/m$.

##### Solution



---

### Problem 2

**DVRs and nonsingular curves** Let $k$ be an algebraically closed field and $f \in k[X, Y]$ an irreducible nonconstant polynomial of the form
$$f = l(X, Y) + g(X, Y)$$
with $l(X, Y) = aX + bY$ and $g \in (X, Y)^2$; set $R = k[X, Y]/(f)$ and $P = (X, Y)/(f)$, and $(A, m) = (R_P, m_P)$. Prove that $A$ is a DVR if and only if $l \ne 0$. \[Hint: use Ex. 8.1.\]

The result says that $A$ is a DVR if and only if the plane curve $C \colon (f = 0) \subset k^2$ is nonsingular at $(0, 0)$.

##### Solution



---

### Problem 3

**Completion of DVR** Let $A$ be a DVR with parameter $t$. A sequence $s_0, s_1, \dots$ of elements of $A$ is a *$t$-adic Cauchy sequence* if
$$(\forall i) \quad (\exists n_0) \quad \text{such that} \quad (\forall n, m \ge n_0) \quad s_n - s_m \in (t^i).$$
Introduce an equivalence relation on Cauchy sequences (the "obvious" one), and define addition and multiplication operations to make classes of Cauchy sequences into a ring $\widehat{A}$, the *completion* of $A$. Prove that $\widehat{A}$ is a DVR with the same parameter $t$, and that $A/t^n A = \widehat{A}/t^n \widehat{A}$ for all $n \ge 0$.

Show that the rings $k[\![x]\!]$ and $\mathbb{Z}_p$ of Ex. 0.12 are the respective completions of the DVRs $k[x]_{(x)}$ and $\mathbb{Z}_{(p)}$ of 1.14.

An equivalence class of Cauchy sequences $s_i$ can be written (nonuniquely, of course) as a power series in the parameter $t$:
$$z = a_0 + a_1 t^{n_1} + a_2 t^{n_2} + \cdots,$$
with $a_i \in A$ and $0 < n_1 < n_2 < \cdots$.

##### Solution



---

### Problem 4

Let $A$ be an intermediate ring $k[x] \subset A \subset k[\![x]\!]$ (ring of formal power series, see Ex. 0.12), and suppose that $A$ is local with maximal ideal $(x)$. Prove that $A$ is a DVR, and in particular $A$ is Noetherian. \[Hint: use Proposition 8.3.\]

Local rings of this type include the localisation of very complicated rings, but they are all covered by the theory of DVRs. They can be viewed from an analytic point of view as rings of power series with curious convergence conditions.

##### Solution



---

### Problem 5

Let $A$ be a DVR and $z_0 = z = a_0 + a_1 t^{n_1} + a_2 t^{n_2} + \cdots \in \widehat{A}$ as in Ex. 8.3. Define elements $z_r \in \widehat{A}$ by
$$z_r = \frac{z_0 - \text{first } r \text{ terms}}{t^{n_r}} = a_r + a_{r+1} t^{m_{r+1}} + \cdots, \tag{1}$$
where $m_{r+1} = n_{r+1} - n_r$; observe the identities
$$z_r - a_r = t^{m_{r+1}} z_{r+1}, \tag{2}$$
and set $B = A[z_0, z_1, \dots] \subset \widehat{A}$. Prove that there is a ring homomorphism $B \to k = A/(t)$ sending $t \mapsto 0$ and $z_r \mapsto a_r$, with kernel the principal ideal $(t)$.

Therefore $(t)$ is a maximal ideal. Prove that the localisation $B_{(t)}$ is a DVR. \[Hint: Argue exactly as in Ex. 8.4.\]

The interesting case of this construction is when $z_0$ is transcendental over $A$. (For DVRs of interest, $\widehat{A}$ usually has infinite transcendence degree over $A$.) Then $A \subset B_{(t)}$ is an extension of DVRs with the same parameter $t$, but with $B_{(t)}$ of transcendence degree 1 over $A$. For example if $A = \mathbb{C}[t]$ and $z_0$ has positive radius of convergence, consider the analytic arc $C \colon (z = z_0(t)) \subset \mathbb{C}^2$. Then $B_{(t)}$ is the ring of regular functions near $0$ on $C$ that are rational functions in $z, t$.

##### Solution



---

### Problem 6

Let $A$ be a general valuation ring, $m$ its maximal ideal and $P \subset m$ another prime ideal. Prove that there is a valuation ring $B \supset A$ such that $P$ is the maximal ideal of $B$; and $A/P$ is a valuation ring of the field $B/P$.

##### Solution



---

### Problem 7

Let $C = k[Y]_{(Y)}$; this is a valuation ring of $k(Y)$. Set $K = k(Y)$ and let $B = K[X]_{(X)}$; this is a valuation ring of $K[X]$; finally, let $A \subset B$ be the inverse image of $C$ under the surjection $B \twoheadrightarrow K = B/(X)$. Prove that $A$ is a valuation ring whose value group is $K^*/A^* \cong \mathbb{Z} \oplus \mathbb{Z}$ with lex order.

##### Solution



---

### Problem 8

Exercises to Appendix 8.13: (i) Prove Newton's rule. (ii) Prove that $\operatorname{Tr}_{L/K} = \operatorname{Tr}_{K_1/K} \circ \operatorname{Tr}_{L/K_1}$ for an intermediate field $K \subset K_1 \subset L$. (iii) Prove that a finite extension $K \subset L$ is inseparable if and only if $\operatorname{Tr}_{L/K} = 0$.

##### Solution



---