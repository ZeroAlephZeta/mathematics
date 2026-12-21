---
aliases:
  - Chapter 3
  - Rings and Modules of Fractions
---
### Problem 1

Let $S$ be a multiplicatively closed subset of a ring $A$, and let $M$ be a finitely generated $A$-module. Prove that $S^{-1}M = 0$ if and only if there exists $s \in S$ such that $sM = 0$.

##### Solution

---

### Problem 2

Let $\mathfrak{a}$ be an ideal of a ring $A$, and let $S = 1 + \mathfrak{a}$. Show that $S^{-1}\mathfrak{a}$ is contained in the Jacobson radical of $S^{-1}A$.

Use this result and Nakayama's lemma to give a proof of (2.5) which does not depend on determinants. \[If $M = \mathfrak{a}M$, then $S^{-1}M = (S^{-1}\mathfrak{a})(S^{-1}M)$, hence by Nakayama we have $S^{-1}M = 0$. Now use Exercise 1.\]

##### Solution

---

### Problem 3

Let $A$ be a ring, let $S$ and $T$ be two multiplicatively closed subsets of $A$, and let $U$ be the image of $T$ in $S^{-1}A$. Show that the rings $(ST)^{-1}A$ and $U^{-1}(S^{-1}A)$ are isomorphic.

##### Solution

---

### Problem 4

Let $f: A \to B$ be a homomorphism of rings and let $S$ be a multiplicatively closed subset of $A$. Let $T = f(S)$. Show that $S^{-1}B$ and $T^{-1}B$ are isomorphic as $S^{-1}A$-modules.

##### Solution

---

### Problem 5

Let $A$ be a ring. Suppose that, for each prime ideal $\mathfrak{p}$, the local ring $A_{\mathfrak{p}}$ has no nilpotent element $\neq 0$. Show that $A$ has no nilpotent element $\neq 0$. If each $A_{\mathfrak{p}}$ is an integral domain, is $A$ necessarily an integral domain?

##### Solution

---

### Problem 6

Let $A$ be a ring $\neq 0$ and let $\Sigma$ be the set of all multiplicatively closed subsets $S$ of $A$ such that $0 \notin S$. Show that $\Sigma$ has maximal elements, and that $S \in \Sigma$ is maximal if and only if $A - S$ is a minimal prime ideal of $A$.

##### Solution

---

### Problem 7

A multiplicatively closed subset $S$ of a ring $A$ is said to be *saturated* if
$$xy \in S \iff x \in S \text{ and } y \in S.$$
Prove that

i) $S$ is saturated $\iff A - S$ is a union of prime ideals.

ii) If $S$ is any multiplicatively closed subset of $A$, there is a unique smallest saturated multiplicatively closed subset $\bar{S}$ containing $S$, and that $\bar{S}$ is the complement in $A$ of the union of the prime ideals which do not meet $S$. ($\bar{S}$ is called the *saturation* of $S$.)

If $S = 1 + \mathfrak{a}$, where $\mathfrak{a}$ is an ideal of $A$, find $\bar{S}$.

##### Solution

---

### Problem 8

Let $S, T$ be multiplicatively closed subsets of $A$, such that $S \subseteq T$. Let $\phi: S^{-1}A \to T^{-1}A$ be the homomorphism which maps each $a/s \in S^{-1}A$ to $a/s$ considered as an element of $T^{-1}A$. Show that the following statements are equivalent:

i) $\phi$ is bijective.

ii) For each $t \in T$, $t/1$ is a unit in $S^{-1}A$.

iii) For each $t \in T$ there exists $x \in A$ such that $xt \in S$.

iv) $T$ is contained in the saturation of $S$ (Exercise 7).

v) Every prime ideal which meets $T$ also meets $S$.

##### Solution

---

### Problem 9

The set $S_0$ of all non-zero-divisors in $A$ is a saturated multiplicatively closed subset of $A$. Hence the set $D$ of zero-divisors in $A$ is a union of prime ideals (see Chapter 1, Exercise 14). Show that every minimal prime ideal of $A$ is contained in $D$. \[Use Exercise 6.\]

The ring $S_0^{-1}A$ is called the *total ring of fractions* of $A$. Prove that

i) $S_0$ is the largest multiplicatively closed subset of $A$ for which the homomorphism $A \to S_0^{-1}A$ is injective.

ii) Every element in $S_0^{-1}A$ is either a zero-divisor or a unit.

iii) Every ring in which every non-unit is a zero-divisor is equal to its total ring of fractions (i.e., $A \to S_0^{-1}A$ is bijective).

##### Solution

---

### Problem 10

Let $A$ be a ring.

i) If $A$ is absolutely flat (Chapter 2, Exercise 27) and $S$ is any multiplicatively closed subset of $A$, then $S^{-1}A$ is absolutely flat.

ii) $A$ is absolutely flat $\iff A_{\mathfrak{m}}$ is a field for each maximal ideal $\mathfrak{m}$.

##### Solution

---

### Problem 11

Let $A$ be a ring. Prove that the following are equivalent:

i) $A/\mathfrak{N}$ is absolutely flat ($\mathfrak{N}$ being the nilradical of $A$).

ii) Every prime ideal of $A$ is maximal.

iii) $\operatorname{Spec}(A)$ is a $T_1$-space (i.e., every subset consisting of a single point is closed).

iv) $\operatorname{Spec}(A)$ is Hausdorff.

If these conditions are satisfied, show that $\operatorname{Spec}(A)$ is compact and totally disconnected (i.e. the only connected subsets of $\operatorname{Spec}(A)$ are those consisting of a single point).

##### Solution

---

### Problem 12

Let $A$ be an integral domain and $M$ an $A$-module. An element $x \in M$ is a *torsion element* of $M$ if $\operatorname{Ann}(x) \neq 0$, that is if $x$ is killed by some non-zero element of $A$. Show that the torsion elements of $M$ form a submodule of $M$. This submodule is called the *torsion submodule* of $M$ and is denoted by $T(M)$. If $T(M) = 0$, the module $M$ is said to be *torsion-free*. Show that

i) If $M$ is any $A$-module, then $M/T(M)$ is torsion-free.

ii) If $f: M \to N$ is a module homomorphism, then $f(T(M)) \subseteq T(N)$.

iii) If $0 \to M' \to M \to M''$ is an exact sequence, then the sequence $0 \to T(M') \to T(M) \to T(M'')$ is exact.

iv) If $M$ is any $A$-module, then $T(M)$ is the kernel of the mapping $x \mapsto 1 \otimes x$ of $M$ into $K \otimes_A M$, where $K$ is the field of fractions of $A$.

\[For iv), show that $K$ may be regarded as the direct limit of its submodules $Ag$ ($g \in K$); using Chapter 1, Exercise 15 and Exercise 20, show that if $1 \otimes x = 0$ in $K \otimes M$ then $1 \otimes x = 0$ in $Ag \otimes M$ for some $g \neq 0$. Deduce that $g^{-1}x = 0$.\]

##### Solution

---

### Problem 13

Let $S$ be a multiplicatively closed subset of an integral domain $A$. In the notation of Exercise 12, show that $T(S^{-1}M) = S^{-1}(TM)$. Deduce that the following are equivalent:

i) $M$ is torsion-free.

ii) $M_{\mathfrak{p}}$ is torsion-free for all prime ideals $\mathfrak{p}$.

iii) $M_{\mathfrak{m}}$ is torsion-free for all maximal ideals $\mathfrak{m}$.

##### Solution

---

### Problem 14

Let $M$ be an $A$-module and $\mathfrak{a}$ an ideal of $A$. Suppose that $M_{\mathfrak{m}} = 0$ for all maximal ideals $\mathfrak{m} \supseteq \mathfrak{a}$. Prove that $M = \mathfrak{a}M$. \[Pass to the $A/\mathfrak{a}$-module $M/\mathfrak{a}M$ and use (3.8).\]

##### Solution

---

### Problem 15

Let $A$ be a ring, and let $F$ be the $A$-module $A^n$. Show that every set of $n$ generators of $F$ is a basis of $F$. \[Let $x_1, \dots, x_n$ be a set of generators and $e_1, \dots, e_n$ the canonical basis of $F$. Define $\phi: F \to F$ by $\phi(e_i) = x_i$. Then $\phi$ is surjective and we have to prove that it is an isomorphism. By (3.9) we may assume that $A$ is a local ring. Let $N$ be the kernel of $\phi$ and let $k = A/\mathfrak{m}$ be the residue field of $A$. Since $F$ is a flat $A$-module, the exact sequence $0 \to N \to F \to F \to 0$ gives an exact sequence
$$0 \to k \otimes N \to k \otimes F \xrightarrow{1 \otimes \phi} k \otimes F \to 0.$$
Now $k \otimes F \cong k^n$ is an $n$-dimensional vector space over $k$; $1 \otimes \phi$ is surjective, hence bijective, hence $k \otimes N = 0$.

Also $N$ is finitely generated, by Chapter 2, Exercise 12, hence $N = 0$ by Nakayama's lemma. Hence $\phi$ is an isomorphism.\]

Deduce that every set of generators of $F$ has at least $n$ elements.

##### Solution

---

### Problem 16

Let $B$ be a flat $A$-algebra. Then the following conditions are equivalent:

i) $\mathfrak{a}^{ec} = \mathfrak{a}$ for all ideals $\mathfrak{a}$ of $A$.

ii) $\operatorname{Spec}(B) \to \operatorname{Spec}(A)$ is surjective.

iii) For every maximal ideal $\mathfrak{m}$ of $A$ we have $\mathfrak{m}^e \neq (1)$.

iv) If $M$ is any non-zero $A$-module, then $M_B \neq 0$.

v) For every $A$-module $M$, the mapping $x \mapsto 1 \otimes x$ of $M$ into $M_B$ is injective.

\[For i) $\implies$ ii), use (3.16). ii) $\implies$ iii) is clear.

iii) $\implies$ iv): Let $x$ be a non-zero element of $M$ and let $M' = Ax$. Since $B$ is flat over $A$ it is enough to show that $M'_B \neq 0$. We have $M' \cong A/\mathfrak{a}$ for some ideal $\mathfrak{a} \neq (1)$, hence $M'_B \cong B/\mathfrak{a}^e$. Now $\mathfrak{a} \subseteq \mathfrak{m}$ for some maximal ideal $\mathfrak{m}$, hence $\mathfrak{a}^e \subseteq \mathfrak{m}^e \neq (1)$. Hence $M'_B \neq 0$.

iv) $\implies$ v): Let $M'$ be the kernel of $M \to M_B$. Since $B$ is flat over $A$, the sequence $0 \to M'_B \to M_B \to (M_B)_B$ is exact. But (Chapter 2, Exercise 13, with $N = M_B$) the mapping $M_B \to (M_B)_B$ is injective, hence $M'_B = 0$ and therefore $M' = 0$.

v) $\implies$ i): Take $M = A/\mathfrak{a}$.\]

$B$ is said to be *faithfully flat* over $A$.

##### Solution

---

### Problem 17

Let $A \xrightarrow{f} B \xrightarrow{g} C$ be ring homomorphisms. If $g \circ f$ is flat and $g$ is faithfully flat, then $f$ is flat.

##### Solution

---

### Problem 18

Let $f: A \to B$ be a flat homomorphism of rings, let $\mathfrak{q}$ be a prime ideal of $B$ and let $\mathfrak{p} = \mathfrak{q}^c$. Then $f^*: \operatorname{Spec}(B_{\mathfrak{q}}) \to \operatorname{Spec}(A_{\mathfrak{p}})$ is surjective. \[For $B_{\mathfrak{p}}$ is flat over $A_{\mathfrak{p}}$ by (3.10), and $B_{\mathfrak{q}}$ is a local ring of $B_{\mathfrak{p}}$, hence is flat over $B_{\mathfrak{p}}$. Hence $B_{\mathfrak{q}}$ is flat over $A_{\mathfrak{p}}$ and satisfies condition (3) of Exercise 16.\]

##### Solution

---

### Problem 19

Let $A$ be a ring, $M$ an $A$-module. The *support* of $M$ is defined to be the set $\operatorname{Supp}(M)$ of prime ideals $\mathfrak{p}$ of $A$ such that $M_{\mathfrak{p}} \neq 0$. Prove the following results:

i) $M \neq 0 \iff \operatorname{Supp}(M) \neq \emptyset$.

ii) $V(\mathfrak{a}) = \operatorname{Supp}(A/\mathfrak{a})$.

iii) If $0 \to M' \to M \to M'' \to 0$ is an exact sequence, then $\operatorname{Supp}(M) = \operatorname{Supp}(M') \cup \operatorname{Supp}(M'')$.

iv) If $M = \sum M_i$, then $\operatorname{Supp}(M) = \bigcup \operatorname{Supp}(M_i)$.

v) If $M$ is finitely generated, then $\operatorname{Supp}(M) = V(\operatorname{Ann}(M))$ (and is therefore a closed subset of $\operatorname{Spec}(A)$).

vi) If $M, N$ are finitely generated, then $\operatorname{Supp}(M \otimes_A N) = \operatorname{Supp}(M) \cap \operatorname{Supp}(N)$. \[Use Chapter 2, Exercise 3.\]

vii) If $M$ is finitely generated and $\mathfrak{a}$ is an ideal of $A$, then $\operatorname{Supp}(M/\mathfrak{a}M) = V(\mathfrak{a} + \operatorname{Ann}(M))$.

viii) If $f: A \to B$ is a ring homomorphism and $M$ is a finitely generated $A$-module, then $\operatorname{Supp}(B \otimes_A M) = f^{*-1}(\operatorname{Supp}(M))$.

##### Solution

---

### Problem 20

Let $f: A \to B$ be a ring homomorphism, $f^*: \operatorname{Spec}(B) \to \operatorname{Spec}(A)$ the associated mapping. Show that

i) Every prime ideal of $A$ is a contracted ideal $\iff f^*$ is surjective.

ii) Every prime ideal of $B$ is an extended ideal $\implies f^*$ is injective.

Is the converse of ii) true?

##### Solution

---

### Problem 21

i) Let $A$ be a ring, $S$ a multiplicatively closed subset of $A$, and $\phi: A \to S^{-1}A$ the canonical homomorphism. Show that $\phi^*: \operatorname{Spec}(S^{-1}A) \to \operatorname{Spec}(A)$ is a homeomorphism of $\operatorname{Spec}(S^{-1}A)$ onto its image in $X = \operatorname{Spec}(A)$. Let this image be denoted by $S^{-1}X$.

In particular, if $f \in A$, the image of $\operatorname{Spec}(A_f)$ in $X$ is the basic open set $X_f$ (Chapter 1, Exercise 17).

ii) Let $f: A \to B$ be a ring homomorphism. Let $X = \operatorname{Spec}(A)$ and $Y = \operatorname{Spec}(B)$, and let $f^*: Y \to X$ be the mapping associated with $f$. Identifying $\operatorname{Spec}(S^{-1}A)$ with its canonical image $S^{-1}X$ in $X$, and $\operatorname{Spec}(S^{-1}B)$ ($= \operatorname{Spec}(f(S)^{-1}B)$) with its canonical image $S^{-1}Y$ in $Y$, show that $S^{-1}f^*: \operatorname{Spec}(S^{-1}B) \to \operatorname{Spec}(S^{-1}A)$ is the restriction of $f^*$ to $S^{-1}Y$, and that $S^{-1}Y = f^{*-1}(S^{-1}X)$.

iii) Let $\mathfrak{a}$ be an ideal of $A$ and let $\mathfrak{b} = \mathfrak{a}^e$ be its extension in $B$. Let $\bar{f}: A/\mathfrak{a} \to B/\mathfrak{b}$ be the homomorphism induced by $f$. If $\operatorname{Spec}(A/\mathfrak{a})$ is identified with its canonical image $V(\mathfrak{a})$ in $X$, and $\operatorname{Spec}(B/\mathfrak{b})$ with its image $V(\mathfrak{b})$ in $Y$, show that $\bar{f}^*$ is the restriction of $f^*$ to $V(\mathfrak{b})$.

iv) Let $\mathfrak{p}$ be a prime ideal of $A$. Take $S = A - \mathfrak{p}$ in ii) and then reduce mod $S^{-1}\mathfrak{p}$ as in iii). Deduce that the subspace $f^{*-1}(\mathfrak{p})$ of $Y$ is naturally homeomorphic to $\operatorname{Spec}(B_{\mathfrak{p}}/\mathfrak{p}B_{\mathfrak{p}}) = \operatorname{Spec}(k(\mathfrak{p}) \otimes_A B)$, where $k(\mathfrak{p})$ is the residue field of the local ring $A_{\mathfrak{p}}$.

$\operatorname{Spec}(k(\mathfrak{p}) \otimes_A B)$ is called the *fiber* of $f^*$ over $\mathfrak{p}$.

##### Solution

---

### Problem 22

Let $A$ be a ring and $\mathfrak{p}$ a prime ideal of $A$. Then the canonical image of $\operatorname{Spec}(A_{\mathfrak{p}})$ in $\operatorname{Spec}(A)$ is equal to the intersection of all the open neighborhoods of $\mathfrak{p}$ in $\operatorname{Spec}(A)$.

##### Solution

---

### Problem 23

Let $A$ be a ring, let $X = \operatorname{Spec}(A)$ and let $U$ be a basic open set in $X$ (i.e., $U = X_f$ for some $f \in A$: Chapter 1, Exercise 17).

i) If $U = X_f$, show that the ring $A(U) = A_f$ depends only on $U$ and not on $f$.

ii) Let $U' = X_g$ be another basic open set such that $U' \subseteq U$. Show that there is an equation of the form $g^n = uf$ for some integer $n > 0$ and some $u \in A$, and use this to define a homomorphism $\rho: A(U) \to A(U')$ (i.e., $A_f \to A_g$) by mapping $a/f^m$ to $au^m/g^{mn}$. Show that $\rho$ depends only on $U$ and $U'$. This homomorphism is called the *restriction homomorphism*.

iii) If $U = U'$, then $\rho$ is the identity map.

iv) If $U \supseteq U' \supseteq U''$ are basic open sets in $X$, show that the diagram
$$\begin{array}{ccc}
A(U) & \longrightarrow & A(U'') \\
\searrow & & \nearrow \\
& A(U') &
\end{array}$$
(in which the arrows are restriction homomorphisms) is commutative.

v) Let $x$ ($= \mathfrak{p}$) be a point of $X$. Show that
$$\varinjlim_{U \ni x} A(U) \cong A_{\mathfrak{p}}.$$

The assignment of the ring $A(U)$ to each basic open set $U$ of $X$, and the restriction homomorphisms $\rho$, satisfying the conditions iii) and iv) above, constitutes a *presheaf of rings* on the basis of open sets $(X_f)_{f \in A}$. v) says that the *stalk* of this presheaf at $x \in X$ is the corresponding local ring $A_{\mathfrak{p}}$.

##### Solution

---

### Problem 24

Show that the presheaf of Exercise 23 has the following property. Let $(U_i)_{i \in I}$ be a covering of $X$ by basic open sets. For each $i \in I$ let $s_i \in A(U_i)$ be such that, for each pair of indices $i, j$, the images of $s_i$ and $s_j$ in $A(U_i \cap U_j)$ are equal. Then there exists a unique $s \in A$ ($= A(X)$) whose image in $A(U_i)$ is $s_i$ for all $i \in I$.

(This essentially implies that the presheaf is a *sheaf*.)

##### Solution

---

### Problem 25

Let $f: A \to B$, $g: A \to C$ be ring homomorphisms and let $h: A \to B \otimes_A C$ be defined by $h(x) = f(x) \otimes g(x)$. Let $X, Y, Z, T$ be the prime spectra of $A, B, C, B \otimes_A C$ respectively. Then $h^*(T) = f^*(Y) \cap g^*(Z)$.

\[Let $\mathfrak{p} \in X$, and let $k = k(\mathfrak{p})$ be the residue field at $\mathfrak{p}$. By Exercise 21, the fiber $h^{*-1}(\mathfrak{p})$ is the spectrum of $(B \otimes_A C) \otimes_A k \cong (B \otimes_A k) \otimes_k (C \otimes_A k)$. Hence $\mathfrak{p} \in h^*(T) \iff (B \otimes_A k) \otimes_k (C \otimes_A k) \neq 0 \iff B \otimes_A k \neq 0$ and $C \otimes_A k \neq 0 \iff \mathfrak{p} \in f^*(Y) \cap g^*(Z)$.\]

##### Solution

---

### Problem 26

Let $(B_\alpha, g_{\alpha\beta})$ be a direct system of rings and $B$ the direct limit. For each $\alpha$, let $f_\alpha: A \to B_\alpha$ be a ring homomorphism such that $g_{\alpha\beta} \circ f_\alpha = f_\beta$ whenever $\alpha \le \beta$ (i.e. the $B_\alpha$ form a direct system of $A$-algebras). The $f_\alpha$ induce $f: A \to B$. Show that
$$f^*(\operatorname{Spec}(B)) = \bigcap_\alpha f_\alpha^*(\operatorname{Spec}(B_\alpha)).$$

\[Let $\mathfrak{p} \in \operatorname{Spec}(A)$. Then $f^{*-1}(\mathfrak{p})$ is the spectrum of
$$B \otimes_A k(\mathfrak{p}) = (\varinjlim_\alpha B_\alpha) \otimes_A k(\mathfrak{p}) \cong \varinjlim_\alpha (B_\alpha \otimes_A k(\mathfrak{p}))$$
(since tensor products commute with direct limits: Chapter 2, Exercise 20). By Exercise 21 of Chapter 2 it follows that $f^{*-1}(\mathfrak{p}) = \emptyset$ if and only if $B_\alpha \otimes_A k(\mathfrak{p}) = 0$ for some $\alpha$, i.e., if and only if $f_\alpha^{*-1}(\mathfrak{p}) = \emptyset$.\]

##### Solution

---

### Problem 27

i) Let $f_\alpha: A \to B_\alpha$ be any family of $A$-algebras and let $f: A \to B$ be their tensor product over $A$ (Chapter 2, Exercise 23). Then
$$f^*(\operatorname{Spec}(B)) = \bigcap_\alpha f_\alpha^*(\operatorname{Spec}(B_\alpha)).$$
\[Use Examples 25 and 26.\]

ii) Let $f_\alpha: A \to B_\alpha$ be any finite family of $A$-algebras and let $B = \prod_\alpha B_\alpha$. Define $f: A \to B$ by $f(x) = (f_\alpha(x))$. Then $f^*(\operatorname{Spec}(B)) = \bigcup_\alpha f_\alpha^*(\operatorname{Spec}(B_\alpha))$.

iii) Hence the subsets of $X = \operatorname{Spec}(A)$ of the form $f^*(\operatorname{Spec}(B))$, where $f: A \to B$ is a ring homomorphism, satisfy the axioms for closed sets in a topological space. The associated topology is the *constructible topology* on $X$. It is finer than the Zariski topology (i.e., there are more open sets, or equivalently more closed sets).

iv) Let $X_C$ denote the set $X$ endowed with the constructible topology. Show that $X_C$ is quasi-compact.

##### Solution

---

### Problem 28

(Continuation of Exercise 27.)

i) For each $g \in A$, the set $X_g$ (Chapter 1, Exercise 17) is both open and closed in the constructible topology.

ii) Let $C'$ denote the smallest topology on $X$ for which the sets $X_g$ are both open and closed, and let $X_{C'}$ denote the set $X$ endowed with this topology. Show that $X_{C'}$ is Hausdorff.

iii) Deduce that the identity mapping $X_C \to X_{C'}$ is a homeomorphism. Hence a subset $E$ of $X$ is of the form $f^*(\operatorname{Spec}(B))$ for some $f: A \to B$ if and only if it is closed in the topology $C'$.

iv) The topological space $X_C$ is compact, Hausdorff and totally disconnected.

##### Solution

---

### Problem 29

Let $f: A \to B$ be a ring homomorphism. Show that $f^*: \operatorname{Spec}(B) \to \operatorname{Spec}(A)$ is a continuous closed mapping (i.e., maps closed sets to closed sets) for the constructible topology.

##### Solution

---

### Problem 30

Show that the Zariski topology and the constructible topology on $\operatorname{Spec}(A)$ are the same if and only if $A/\mathfrak{N}$ is absolutely flat (where $\mathfrak{N}$ is the nilradical of $A$). \[Use Exercise 11.\]

##### Solution

---