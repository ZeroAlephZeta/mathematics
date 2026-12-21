---
aliases:
  - Chapter 7
  - Noetherian Rings
---
### Problem 1

Let $A$ be a non-Noetherian ring and let $\Sigma$ be the set of ideals in $A$ which are not finitely generated. Show that $\Sigma$ has maximal elements and that the maximal elements of $\Sigma$ are prime ideals.

\[Let $\mathfrak{a}$ be a maximal element of $\Sigma$, and suppose that there exist $x, y \in A$ such that $x \notin \mathfrak{a}$ and $y \notin \mathfrak{a}$ and $xy \in \mathfrak{a}$. Show that there exists a finitely generated ideal $\mathfrak{a}_0 \subseteq \mathfrak{a}$ such that $\mathfrak{a}_0 + (x) = \mathfrak{a} + (x)$, and that $\mathfrak{a} = \mathfrak{a}_0 + x \cdot (\mathfrak{a}:x)$. Since $(\mathfrak{a}:x)$ strictly contains $\mathfrak{a}$, it is finitely generated and therefore so is $\mathfrak{a}$.\]

Hence a ring in which every prime ideal is finitely generated is Noetherian (I. S. Cohen).

##### Solution


---

### Problem 2

Let $A$ be a Noetherian ring and let $f = \sum_{n=0}^{\infty} a_n x^n \in A[[x]]$. Prove that $f$ is nilpotent if and only if each $a_n$ is nilpotent.

##### Solution


---

### Problem 3

Let $\mathfrak{a}$ be an irreducible ideal in a ring $A$. Then the following are equivalent:

i) $\mathfrak{a}$ is primary;

ii) for every multiplicatively closed subset $S$ of $A$ we have $(S^{-1}\mathfrak{a})^c = (\mathfrak{a}:x)$ for some $x \in S$;

iii) the sequence $(\mathfrak{a}:x^n)$ is stationary, for every $x \in A$.

##### Solution


---

### Problem 4

Which of the following rings are Noetherian?

i) The ring of rational functions of $z$ having no pole on the circle $|z| = 1$.

ii) The ring of power series in $z$ with a positive radius of convergence.

iii) The ring of power series in $z$ with an infinite radius of convergence.

iv) The ring of polynomials in $z$ whose first $k$ derivatives vanish at the origin ($k$ being a fixed integer).

v) The ring of polynomials in $z, w$ all of whose partial derivatives with respect to $w$ vanish for $z = 0$.

In all cases the coefficients are complex numbers.

##### Solution


---

### Problem 5

Let $A$ be a Noetherian ring, $B$ a finitely generated $A$-algebra, $G$ a finite group of $A$-automorphisms of $B$, and $B^G$ the set of all elements of $B$ which are left fixed by every element of $G$. Show that $B^G$ is a finitely generated $A$-algebra.

##### Solution


---

### Problem 6

If a finitely generated ring $K$ is a field, it is a finite field.

\[If $K$ has characteristic $0$, we have $\mathbb{Z} \subset \mathbb{Q} \subseteq K$. Since $K$ is finitely generated over $\mathbb{Z}$ it is finitely generated over $\mathbb{Q}$, hence by (7.9) is a finitely generated $\mathbb{Q}$-module. Now apply (7.8) to obtain a contradiction. Hence $K$ is of characteristic $p > 0$, hence is finitely generated as a $\mathbb{Z}/(p)$-algebra. Use (7.9) to complete the proof.\]

##### Solution


---

### Problem 7

Let $X$ be an affine algebraic variety given by a family of equations $f_\alpha(t_1, \dots, t_n) = 0$ ($\alpha \in I$) (Chapter 1, Exercise 27). Show that there exists a finite subset $I_0$ of $I$ such that $X$ is given by the equations $f_\alpha(t_1, \dots, t_n) = 0$ for $\alpha \in I_0$.

##### Solution


---

### Problem 8

If $A[x]$ is Noetherian, is $A$ necessarily Noetherian?

##### Solution


---

### Problem 9

Let $A$ be a ring such that

(1) for each maximal ideal $\mathfrak{m}$ of $A$, the local ring $A_{\mathfrak{m}}$ is Noetherian;

(2) for each $x \neq 0$ in $A$, the set of maximal ideals of $A$ which contain $x$ is finite.

Show that $A$ is Noetherian.

\[Let $\mathfrak{a} \neq 0$ be an ideal in $A$. Let $\mathfrak{m}_1, \dots, \mathfrak{m}_r$ be the maximal ideals which contain $\mathfrak{a}$. Choose $x_0 \neq 0$ in $\mathfrak{a}$ and let $\mathfrak{m}_1, \dots, \mathfrak{m}_{r+s}$ be the maximal ideals which contain $x_0$. Since $\mathfrak{m}_{r+1}, \dots, \mathfrak{m}_{r+s}$ do not contain $\mathfrak{a}$ there exist $x_j \in \mathfrak{a}$ such that $x_j \notin \mathfrak{m}_{r+j}$ ($1 \le j \le s$). Since each $A_{\mathfrak{m}_i}$ ($1 \le i \le r$) is Noetherian, the extension of $\mathfrak{a}$ in $A_{\mathfrak{m}_i}$ is finitely generated. Hence there exist $x_{s+1}, \dots, x_t$ in $\mathfrak{a}$ whose images in $A_{\mathfrak{m}_i}$ generate $A_{\mathfrak{m}_i}\mathfrak{a}$ for $i = 1, \dots, r$. Let $\mathfrak{a}_0 = (x_0, \dots, x_t)$. Show that $\mathfrak{a}_0$ and $\mathfrak{a}$ have the same extension in $A_{\mathfrak{m}}$ for every maximal ideal $\mathfrak{m}$, and deduce by (3.9) that $\mathfrak{a}_0 = \mathfrak{a}$.\]

##### Solution


---

### Problem 10

Let $M$ be a Noetherian $A$-module. Show that $M[x]$ (Chapter 2, Exercise 6) is a Noetherian $A[x]$-module.

##### Solution


---

### Problem 11

Let $A$ be a ring such that each local ring $A_{\mathfrak{p}}$ is Noetherian. Is $A$ necessarily Noetherian?

##### Solution


---

### Problem 12

Let $A$ be a ring and $B$ a faithfully flat $A$-algebra (Chapter 3, Exercise 16). If $B$ is Noetherian, show that $A$ is Noetherian. \[Use the ascending chain condition.\]

##### Solution


---

### Problem 13

Let $f: A \to B$ be a ring homomorphism of finite type and let $f^*: \operatorname{Spec}(B) \to \operatorname{Spec}(A)$ be the mapping associated with $f$. Show that the fibers of $f^*$ are Noetherian subspaces of $B$.

##### Solution


---

### Problem 14

*Nullstellensatz, strong form*

Let $k$ be an algebraically closed field, let $A$ denote the polynomial ring $k[t_1, \dots, t_n]$ and let $\mathfrak{a}$ be an ideal in $A$. Let $V$ be the variety in $k^n$ defined by the ideal $\mathfrak{a}$, so that $V$ is the set of all $x = (x_1, \dots, x_n) \in k^n$ such that $f(x) = 0$ for all $f \in \mathfrak{a}$. Let $I(V)$ be the ideal of $V$, i.e. the ideal of all polynomials $g \in A$ such that $g(x) = 0$ for all $x \in V$. Then $I(V) = r(\mathfrak{a})$.

\[It is clear that $r(\mathfrak{a}) \subseteq I(V)$. Conversely, let $f \notin r(\mathfrak{a})$, then there is a prime ideal $\mathfrak{p}$ containing $\mathfrak{a}$ such that $f \notin \mathfrak{p}$. Let $\bar{f}$ be the image of $f$ in $B = A/\mathfrak{p}$, let $C = B_f = B[1/f]$, and let $\mathfrak{m}$ be a maximal ideal of $C$. Since $C$ is a finitely generated $k$-algebra we have $C/\mathfrak{m} \cong k$, by (7.9). The images $x_i$ in $C/\mathfrak{m}$ of the generators $t_i$ of $A$ thus define a point $x = (x_1, \dots, x_n) \in k^n$, and the construction shows that $x \in V$ and $f(x) \neq 0$.\]

##### Solution


---

### Problem 15

Let $A$ be a Noetherian local ring, $\mathfrak{m}$ its maximal ideal and $k$ its residue field, and let $M$ be a finitely generated $A$-module. Then the following are equivalent:

i) $M$ is free;

ii) $M$ is flat;

iii) the mapping of $\mathfrak{m} \otimes M$ into $A \otimes M$ is injective;

iv) $\operatorname{Tor}_1^A(k, M) = 0$.

\[To show that iv) $\Rightarrow$ i), let $x_1, \dots, x_n$ be elements of $M$ whose images in $M/\mathfrak{m}M$ form a $k$-basis of this vector space. By (2.8), the $x_i$ generate $M$. Let $F$ be a free $A$-module with basis $e_1, \dots, e_n$ and define $\varphi: F \to M$ by $\varphi(e_i) = x_i$. Let $E = \operatorname{Ker}(\varphi)$. Then the exact sequence $0 \to E \to F \to M \to 0$ gives us an exact sequence
$$0 \to k \otimes_A E \to k \otimes_A F \to k \otimes_A M \to 0.$$
Since $k \otimes F$ and $k \otimes M$ are vector spaces of the same dimension over $k$, it follows that $1 \otimes \varphi$ is an isomorphism, hence $k \otimes E = 0$, hence $E = 0$ by Nakayama's Lemma ($E$ is finitely generated because it is a submodule of $F$, and $A$ is Noetherian).\]

##### Solution


---

### Problem 16

Let $A$ be a Noetherian ring, $M$ a finitely generated $A$-module. Then the following are equivalent:

i) $M$ is a flat $A$-module;

ii) $M_{\mathfrak{p}}$ is a free $A_{\mathfrak{p}}$-module, for all prime ideals $\mathfrak{p}$;

iii) $M_{\mathfrak{m}}$ is a free $A_{\mathfrak{m}}$-module, for all maximal ideals $\mathfrak{m}$.

In other words, flat = locally free. \[Use Exercise 15.\]

##### Solution


---

### Problem 17

Let $A$ be a ring and $M$ a Noetherian $A$-module. Show (by imitating the proofs of (7.11) and (7.12)) that every submodule $N$ of $M$ has a primary decomposition (Chapter 4, Exercises 20–23).

##### Solution


---

### Problem 18

Let $A$ be a Noetherian ring, $\mathfrak{p}$ a prime ideal of $A$, and $M$ a finitely generated $A$-module. Show that the following are equivalent:

i) $\mathfrak{p}$ belongs to $0$ in $M$;

ii) there exists $x \in M$ such that $\operatorname{Ann}(x) = \mathfrak{p}$;

iii) there exists a submodule of $M$ isomorphic to $A/\mathfrak{p}$.

Deduce that there exists a chain of submodules
$$0 = M_0 \subset M_1 \subset \cdots \subset M_r = M$$
such that each quotient $M_i/M_{i-1}$ is of the form $A/\mathfrak{p}_i$, where $\mathfrak{p}_i$ is a prime ideal of $A$.

##### Solution


---

### Problem 19

Let $\mathfrak{a}$ be an ideal in a Noetherian ring $A$. Let
$$\mathfrak{a} = \bigcap_{i=1}^r \mathfrak{b}_i = \bigcap_{j=1}^s \mathfrak{c}_j$$
be two minimal decompositions of $\mathfrak{a}$ as intersections of irreducible ideals. Prove that $r = s$ and that (possible after re-indexing the $\mathfrak{c}_j$) $r(\mathfrak{b}_i) = r(\mathfrak{c}_i)$ for all $i$.

\[Show that for each $i = 1, \dots, r$ there exists $j$ such that
$$\mathfrak{a} = \mathfrak{b}_1 \cap \cdots \cap \mathfrak{b}_{i-1} \cap \mathfrak{c}_j \cap \mathfrak{b}_{i+1} \cap \cdots \cap \mathfrak{b}_r.]$$

State and prove an analogous result for modules.

##### Solution


---

### Problem 20

Let $X$ be a topological space and let $\mathcal{F}$ be the smallest collection of subsets of $X$ which contains all open subsets of $X$ and is closed with respect to the formation of finite intersections and complements.

i) Show that a subset $E$ of $X$ belongs to $\mathcal{F}$ if and only if $E$ is a finite union of sets of the form $U \cap C$, where $U$ is open and $C$ is closed.

ii) Suppose that $X$ is irreducible and let $E \in \mathcal{F}$. Show that $E$ is dense in $X$ (i.e., that $\overline{E} = X$) if and only if $E$ contains a non-empty open set in $X$.

##### Solution


---

### Problem 21

Let $X$ be a Noetherian topological space (Chapter 6, Exercise 5) and let $E \subseteq X$. Show that $E \in \mathcal{F}$ if and only if, for each irreducible closed set $X_0 \subseteq X$, either $\overline{E \cap X_0} \neq X_0$ or else $E \cap X_0$ contains a non-empty open subset of $X_0$. \[Suppose $E \notin \mathcal{F}$. Then the collection of closed sets $X' \subseteq X$ such that $E \cap X' \notin \mathcal{F}$ is not empty and therefore has a minimal element $X_0$. Show that $X_0$ is irreducible and then that each of the alternatives above leads to the conclusion that $E \cap X_0 \in \mathcal{F}$.]

The sets belonging to $\mathcal{F}$ are called the *constructible* subsets of $X$.

##### Solution


---

### Problem 22

Let $X$ be a Noetherian topological space and let $E$ be a subset of $X$. Show that $E$ is open in $X$ if and only if, for each irreducible closed subset $X_0$ in $X$, either $E \cap X_0 = \emptyset$ or else $E \cap X_0$ contains a non-empty open subset of $X_0$. \[The proof is similar to that of Exercise 21.]

##### Solution


---

### Problem 23

Let $A$ be a Noetherian ring, $f: A \to B$ a ring homomorphism of finite type (so that $B$ is Noetherian). Let $X = \operatorname{Spec}(A)$, $Y = \operatorname{Spec}(B)$ and let $f^*: Y \to X$ be the mapping associated with $f$. Then the image under $f^*$ of a constructible subset $E$ of $Y$ is a constructible subset of $X$.

\[By Exercise 20 it is enough to take $E = U \cap C$ where $U$ is open and $C$ is closed in $Y$; then, replacing $B$ by a homomorphic image, we reduce to the case where $E$ is open in $Y$. Since $Y$ is Noetherian, $E$ is quasi-compact and therefore a finite union of open sets of the form $\operatorname{Spec}(B_g)$. Hence reduce to the case $E = Y$. To show that $f^*(Y)$ is constructible, use the criterion of Exercise 21. Let $X_0$ be an irreducible closed subset of $X$ such that $f^*(Y) \cap X_0$ is dense in $X_0$. We have $f^*(Y) \cap X_0 = f^*(f^{*-1}(X_0))$, and $f^{*-1}(X_0) = \operatorname{Spec}((A/\mathfrak{p}) \otimes_A B)$, where $X_0 = \operatorname{Spec}(A/\mathfrak{p})$. Hence reduce to the case where $A$ is an integral domain and $f$ is injective. If $Y_1, \dots, Y_n$ are the irreducible components of $Y$, it is enough to show that some $f^*(Y_i)$ contains a non-empty open set in $X$. So finally we are brought down to the situation in which $A, B$ are integral domains and $f$ is injective (and still of finite type); now use Chapter 5, Exercise 21 to complete the proof.\]

##### Solution


---

### Problem 24

With the notation and hypotheses of Exercise 23, $f^*$ is an open mapping $\iff f$ has the going-down property (Chapter 5, Exercise 10). \[Suppose $f$ has the going-down property. As in Exercise 23, reduce to proving that $E = f^*(Y)$ is open in $X$. The going-down property asserts that if $\mathfrak{p} \in E$ and $\mathfrak{p}' \subseteq \mathfrak{p}$, then $\mathfrak{p}' \in E$: in other words, that if $X_0$ is an irreducible closed subset of $X$ and $X_0$ meets $E$, then $E \cap X_0$ is dense in $X_0$. By Exercises 20 and 22, $E$ is open in $X$.\]

##### Solution


---

### Problem 25

Let $A$ be Noetherian, $f: A \to B$ of finite type and flat (i.e., $B$ is flat as an $A$-module). Then $f^*: \operatorname{Spec}(B) \to \operatorname{Spec}(A)$ is an open mapping. \[Exercise 24 and Chapter 5, Exercise 11.]

##### Solution


---

### Problem 26

*Grothendieck groups*

Let $A$ be a Noetherian ring and let $F(A)$ denote the set of all isomorphism classes of finitely generated $A$-modules. Let $C$ be the free abelian group generated by $F(A)$. With each short exact sequence $0 \to M' \to M \to M'' \to 0$ of finitely generated $A$-modules we associate the element $(M') - (M) + (M'')$ of $C$, where $(M)$ is the isomorphism class of $M$, etc. Let $D$ be the subgroup of $C$ generated by these elements, for all short exact sequences. The quotient group $C/D$ is called the *Grothendieck group* of $A$, and is denoted by $K(A)$. If $M$ is a finitely generated $A$-module, let $\gamma(M)$, or $\gamma_A(M)$, denote the image of $(M)$ in $K(A)$.

i) Show that $K(A)$ has the following universal property: for each additive function $\lambda$ on the class of finitely generated $A$-modules, with values in an abelian group $G$, there exists a unique homomorphism $\lambda_0: K(A) \to G$ such that $\lambda(M) = \lambda_0(\gamma(M))$ for all $M$.

ii) Show that $K(A)$ is generated by the elements $\gamma(A/\mathfrak{p})$, where $\mathfrak{p}$ is a prime ideal of $A$. \[Use Exercise 18.]

iii) If $A$ is a field, or more generally if $A$ is a principal ideal domain, then $K(A) \cong \mathbb{Z}$.

iv) Let $f: A \to B$ be a finite ring homomorphism. Show that restriction of scalars gives rise to a homomorphism $f_!: K(B) \to K(A)$ such that $f_!(\gamma_B(N)) = \gamma_A(N)$ for a $B$-module $N$. If $g: B \to C$ is another finite ring homomorphism, show that $(g \circ f)_! = f_! \circ g_!$.

##### Solution


---

### Problem 27

Let $A$ be a Noetherian ring and let $F_1(A)$ be the set of all isomorphism classes of finitely generated flat $A$-modules. Repeating the construction of Exercise 26 we obtain a group $K_1(A)$. Let $\gamma_1(M)$ denote the image of $(M)$ in $K_1(A)$.

i) Show that tensor product of modules over $A$ induces a commutative ring structure on $K_1(A)$, such that $\gamma_1(M) \cdot \gamma_1(N) = \gamma_1(M \otimes N)$. The identity element of this ring is $\gamma_1(A)$.

ii) Show that tensor product induces a $K_1(A)$-module structure on the group $K(A)$, such that $\gamma_1(M) \cdot \gamma(N) = \gamma(M \otimes N)$.

iii) If $A$ is a (Noetherian) local ring, then $K_1(A) \cong \mathbb{Z}$.

iv) Let $f: A \to B$ be a ring homomorphism, $B$ being Noetherian. Show that extension of scalars gives rise to a ring homomorphism $f^!: K_1(A) \to K_1(B)$ such that $f^!(\gamma_1(M)) = \gamma_1(B \otimes_A M)$. \[If $M$ is flat and finitely generated over $A$, then $B \otimes_A M$ is flat and finitely generated over $B$.] If $g: B \to C$ is another ring homomorphism (with $C$ Noetherian), then $(f \circ g)^! = f^! \circ g^!$.

v) If $f: A \to B$ is a finite ring homomorphism then
$$f_!(f^!(x)y) = x f_!(y)$$
for $x \in K_1(A)$, $y \in K(B)$. In other words, regarding $K(B)$ as a $K_1(A)$-module by restriction of scalars, the homomorphism $f_!$ is a $K_1(A)$-module homomorphism.

*Remark.* Since $F_1(A)$ is a subset of $F(A)$ we have a group homomorphism $\varepsilon: K_1(A) \to K(A)$, given by $\varepsilon(\gamma_1(M)) = \gamma(M)$. If the ring $A$ is finite-dimensional and regular, i.e., if all its local rings $A_{\mathfrak{p}}$ are regular (Chapter 11) it can be shown that $\varepsilon$ is an isomorphism.

##### Solution


---