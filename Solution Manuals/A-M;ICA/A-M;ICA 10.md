---
aliases:
  - Chapter 10
  - Completions
---
### Problem 1
Let $\alpha_n : \mathbf{Z}/p\mathbf{Z} \to \mathbf{Z}/p^n\mathbf{Z}$ be the injection of abelian groups given by $\alpha_n(1) = p^{n-1}$, and let $\alpha : A \to B$ be the direct sum of all the $\alpha_n$ (where $A$ is a countable direct sum of copies of $\mathbf{Z}/p\mathbf{Z}$, and $B$ is the direct sum of the $\mathbf{Z}/p^n\mathbf{Z}$). Show that the $p$-adic completion of $A$ is just $A$ but that the completion of $A$ for the topology induced from the $p$-adic topology on $B$ is the direct product of the $\mathbf{Z}/p\mathbf{Z}$. Deduce that $p$-adic completion is not a right-exact functor on the category of all $\mathbf{Z}$-modules.

##### Solution

---

### Problem 2
In Exercise 1, let $A_n = \alpha^{-1}(p^n B)$, and consider the exact sequence
$$0 \to A_n \to A \to A/A_n \to 0.$$
Show that $\varprojlim$ is not right exact, and compute $\varprojlim^1 A_n$.

##### Solution

---

### Problem 3
Let $A$ be a Noetherian ring, $\mathfrak{a}$ an ideal and $M$ a finitely-generated $A$-module. Using Krull's Theorem and Exercise 14 of Chapter 3, prove that
$$\bigcap_{n=1}^{\infty} \mathfrak{a}^n M = \bigcap_{\mathfrak{m} \supseteq \mathfrak{a}} \operatorname{Ker}(M \to M_{\mathfrak{m}}),$$
where $\mathfrak{m}$ runs over all maximal ideals containing $\mathfrak{a}$.

Deduce that
$$\widehat{M} = 0 \iff \operatorname{Supp}(M) \cap V(\mathfrak{a}) = \emptyset \quad (\text{in } \operatorname{Spec}(A)).$$

\[The reader should think of $\widehat{M}$ as the "Taylor expansion" of $M$ transversal to the subscheme $V(\mathfrak{a})$: the above result then shows that $M$ is determined in a neighborhood of $V(\mathfrak{a})$ by its Taylor expansion.\]

##### Solution

---

### Problem 4
Let $A$ be a Noetherian ring, $\mathfrak{a}$ an ideal in $A$, and $\widehat{A}$ the $\mathfrak{a}$-adic completion. For any $x \in A$, let $\widehat{x}$ be the image of $x$ in $\widehat{A}$. Show that
$$x \text{ not a zero-divisor in } A \implies \widehat{x} \text{ not a zero-divisor in } \widehat{A}.$$
Does this imply that
$$A \text{ is an integral domain} \implies \widehat{A} \text{ is an integral domain?}$$
\[Apply the exactness of completion to the sequence $0 \to A \xrightarrow{x} A$.\]

##### Solution

---

### Problem 5
Let $A$ be a Noetherian ring and let $\mathfrak{a}, \mathfrak{b}$ be ideals in $A$. If $M$ is any $A$-module, let $M^{\mathfrak{a}}, M^{\mathfrak{b}}$ denote its $\mathfrak{a}$-adic and $\mathfrak{b}$-adic completions respectively. If $M$ is finitely generated, prove that $(M^{\mathfrak{a}})^{\mathfrak{b}} \cong M^{\mathfrak{a}+\mathfrak{b}}$.

\[Take the $\mathfrak{a}$-adic completion of the exact sequence
$$0 \to \mathfrak{b}^m M \to M \to M/\mathfrak{b}^m M \to 0$$
and apply (10.13). Then use the isomorphism
$$\varprojlim_m \bigl(\varprojlim_n M/(\mathfrak{a}^n M + \mathfrak{b}^m M)\bigr) \cong \varprojlim_n M/(\mathfrak{a}^n M + \mathfrak{b}^n M)$$
and the inclusions $(\mathfrak{a} + \mathfrak{b})^{2n} \subseteq \mathfrak{a}^n + \mathfrak{b}^n \subseteq (\mathfrak{a} + \mathfrak{b})^n$.\]

##### Solution

---

### Problem 6
Let $A$ be a Noetherian ring and $\mathfrak{a}$ an ideal in $A$. Prove that $\mathfrak{a}$ is contained in the Jacobson radical of $A$ if and only if every maximal ideal of $A$ is closed for the $\mathfrak{a}$-topology. (A Noetherian topological ring in which the topology is defined by an ideal contained in the Jacobson radical is called a Zariski ring. Examples are local rings and (by (10.15)(iv)) $\mathfrak{a}$-adic completions.)

##### Solution

---

### Problem 7
Let $A$ be a Noetherian ring, $\mathfrak{a}$ an ideal of $A$, and $\widehat{A}$ the $\mathfrak{a}$-adic completion. Prove that $\widehat{A}$ is faithfully flat over $A$ (Chapter 3, Exercise 16) if and only if $A$ is a Zariski ring (for the $\mathfrak{a}$-topology).

\[Since $\widehat{A}$ is flat over $A$, it is enough to show that
$$M \to \widehat{M} \text{ injective for all finitely generated } M \iff A \text{ is Zariski;}$$
now use (10.19) and Exercise 6.\]

##### Solution

---

### Problem 8
Let $A$ be the local ring of the origin in $\mathbf{C}^n$ (i.e., the ring of all rational functions $f/g \in \mathbf{C}(z_1, \dots, z_n)$ with $g(0) \neq 0$), let $B$ be the ring of power series in $z_1, \dots, z_n$ which converge in some neighborhood of the origin, and let $C$ be the ring of formal power series in $z_1, \dots, z_n$, so that $A \subset B \subset C$. Show that $B$ is a local ring and that its completion for the maximal ideal topology is $C$. Assuming that $B$ is Noetherian, prove that $B$ is $A$-flat. \[Use Chapter 3, Exercise 17, and Exercise 7 above.\]

##### Solution

---

### Problem 9
Let $A$ be a local ring, $\mathfrak{m}$ its maximal ideal. Assume that $A$ is $\mathfrak{m}$-adically complete. For any polynomial $f(x) \in A[x]$, let $\bar{f}(x) \in (A/\mathfrak{m})[x]$ denote its reduction mod. $\mathfrak{m}$. Prove Hensel's lemma: if $f(x)$ is monic of degree $n$ and if there exist coprime monic polynomials $\bar{g}(x), \bar{h}(x) \in (A/\mathfrak{m})[x]$ of degrees $r, n - r$ with $\bar{f}(x) = \bar{g}(x)\bar{h}(x)$, then we can lift $\bar{g}(x), \bar{h}(x)$ back to monic polynomials $g(x), h(x) \in A[x]$ such that $f(x) = g(x)h(x)$.

\[Assume inductively that we have constructed $g_k(x), h_k(x) \in A[x]$ such that $g_k(x)h_k(x) - f(x) \in \mathfrak{m}^k A[x]$. Then use the fact that since $\bar{g}(x)$ and $\bar{h}(x)$ are coprime we can find $a_p(x), b_p(x)$, of degrees $\le n - r, r$ respectively, such that $x^p = a_p(x)g_k(x) + b_p(x)h_k(x)$, where $p$ is any integer such that $1 \le p \le n$. Finally, use the completeness of $A$ to show that the sequences $g_k(x), h_k(x)$ converge to the required $g(x), h(x)$.\]

##### Solution

---

### Problem 10
i) With the notation of Exercise 9, deduce from Hensel's lemma that if $\bar{f}(x)$ has a simple root $\alpha \in A/\mathfrak{m}$, then $f(x)$ has a simple root $a \in A$ such that $\alpha = a \text{ mod } \mathfrak{m}$.

ii) Show that $2$ is a square in the ring of $7$-adic integers.

iii) Let $f(x, y) \in k[x, y]$, where $k$ is a field, and assume that $f(0, y)$ has $y = a_0$ as a simple root. Prove that there exists a formal power series $y(x) = \sum_{n=0}^{\infty} a_n x^n$ such that $f(x, y(x)) = 0$.

(This gives the "analytic branch" of the curve $f = 0$ through the point $(0, a_0)$.)

##### Solution

---

### Problem 11
Show that the converse of (10.26) is false, even if we assume that $A$ is local and that $\widehat{A}$ is a finitely-generated $A$-module.

\[Take $A$ to be the ring of germs of $C^\infty$ functions of $x$ at $x = 0$, and use Borel's Theorem that every power series occurs as the Taylor expansion of some $C^\infty$ function.\]

##### Solution

---

### Problem 12
If $A$ is Noetherian, then $A[[x_1, \dots, x_n]]$ is a faithfully flat $A$-algebra. \[Express $A \to A[[x_1, \dots, x_n]]$ as a composition of flat extensions, and use Exercise 5(v) of Chapter 1.]

##### Solution

---