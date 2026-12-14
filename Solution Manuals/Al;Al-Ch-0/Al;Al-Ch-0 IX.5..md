---
aliases:
  - Section 5
---
### Problem 1

Prove that the homotopic categories $K(\mathcal{A}), K^{-}(\mathcal{A}), K^{+}(\mathcal{A})$ of an abelian category $\mathcal{A}$ are additive.

##### Solution

---

### Problem 2

Prove Proposition 5.4.

##### Solution

---

### Problem 3

Provide a reasonable definition of 'projective' and 'injective' objects in any category, and prove that, according to your definition, every set is both projective and injective in $\mathbf{Set}$.

##### Solution

---

### Problem 4

Prove that finite products and coproducts of projective (resp. injective) objects are projective (resp. injective).

##### Solution

---

### Problem 5

Let $F$ be a nontrivial finite abelian group. Prove that there are exact sequences of finite abelian groups $0\rightarrow A_{1}\rightarrow A_{2}\rightarrow F\rightarrow 0, 0\rightarrow F\rightarrow B_{1}\rightarrow B_{2}\rightarrow 0$ which do not split. Deduce that the category of finite abelian groups has no nontrivial projective or injective objects.

##### Solution

---

### Problem 6

Let $\mathcal{A}, \mathcal{B}$ be abelian categories, and let $\mathfrak{F}:\mathcal{A}\rightarrow\mathcal{B}, \mathfrak{G}:\mathcal{B}\rightarrow\mathcal{A}$ be additive functors. Assume that $\mathfrak{F}$ is left-adjoint to $\mathfrak{G}$ and that $\mathfrak{G}$ preserves epimorphisms. Prove that if $P$ is a projective object in $\mathcal{A}$, then $\mathfrak{F}(P)$ is a projective object in $\mathcal{B}$. Formulate an analogous result for injective objects.

##### Solution

---

### Problem 7

Let $\mathcal{A}$ be an abelian category, and let $\mathcal{C}$ be a small category. Assume that $\mathcal{A}$ contains all products indexed by any set. For any object $X$ of $\mathcal{C}$, we will define a functor $\hat{\mathcal{X}}:\mathcal{A}\rightarrow\mathcal{A}^{\mathcal{C}}$. For every object $A$ of $\mathcal{A}$, $\hat{\mathcal{X}}(A)Y:=A^{Hom_{\mathcal{C}}(Y,X)}$.
• Prove that this prescription defines $\hat{\mathcal{X}}(A)$ as a functor $\mathcal{C}\rightarrow\mathcal{A}.$
• Prove that $\hat{\mathcal{X}}$ is a functor $\mathcal{A}\rightarrow\mathcal{A}^{\mathcal{C}},$ with the evident action on morphisms.
• Prove that $\hat{\mathcal{X}}$ is right-adjoint to $\mathbb{X}$ (as defined in Exercise 1.11).

##### Solution

---

### Problem 8

As in Exercise 5.7, let $\mathcal{C}$ be a small category and let $\mathcal{A}$ be an abelian category containing all products indexed by sets. Prove that the functor $\hat{\mathcal{X}}$ preserves injectives for all objects $X$ of $\mathcal{C}$: if $Q$ is an injective object of $\mathcal{A}$, then $\hat{\mathcal{X}}(Q)$ is injective in $\mathcal{A}^{\mathcal{C}}$.

##### Solution

---

### Problem 9

Let $\mathcal{C}$ be a small category, and let $\mathcal{A}$ be an abelian category containing all products indexed by sets. Assume that $\mathcal{A}$ has enough injectives. Let $\mathfrak{F}:\mathcal{C}\rightarrow\mathcal{A}$ be a functor. For every object $X$ of $\mathcal{C}$, let $Q_{X}$ be an injective object of $\mathcal{A}$ admitting a monomorphism $\mathfrak{F}(X)\rightarrow Q_{X}$.
• With notation as in Exercise 5.7, let $\mathcal{Q}:=\prod_{X\in Obj(\mathcal{C})}\hat{\mathcal{X}}(Q_{X}).$
• Prove that $\mathcal{Q}$ is injective in $\mathcal{A}^{\mathcal{C}}$.
• Define a morphism $\mathfrak{F}\rightarrow\mathcal{Q}$, and prove it is a monomorphism.
Therefore, we can conclude that $\mathcal{A}^{\mathcal{C}}$ has enough injectives if $\mathcal{A}$ is an abelian category with enough injectives and $\mathcal{A}$ is closed with respect to products indexed by sets.

##### Solution

---

### Problem 10

Prove that the category of presheaves of abelian groups on a topological space has enough injectives and enough projectives.

##### Solution

---

### Problem 11

Let $N^{\bullet}$ be a complex. Prove that $id_{N^{\bullet}}$ is homotopic to 0 if and only if $N^{\bullet}$ is isomorphic to a complex of the form $\cdot\cdot\cdot \xrightarrow{d^{-2}} M^{-1}\oplus M^{0}\xrightarrow{d^{-1}} M^{0}\oplus M^{1}\xrightarrow{d^{0}} M^{1}\oplus M^{2} \xrightarrow{d^{1}} \cdot\cdot\cdot$ where $d^{i}$ is 0 on the $M^{i}$ factor, and $(id_{M^{i+1}}, 0)$ on the $M^{i+1}$ factor.

##### Solution

---

### Problem 12

Prove that every exact, bounded-above complex of projectives is homotopy equivalent to zero. Prove that every exact, bounded-below complex of injectives is homotopy equivalent to zero.

##### Solution

---

### Problem 13

Let $\mathcal{A}$ be an abelian category, and let $\alpha^{\bullet}:L^{\bullet}\rightarrow M^{\bullet}$ be a quasi-isomorphism in $C(\mathcal{A})$. Assume that $\beta^{\bullet}$ is a homotopy one-sided inverse of $\alpha^{\bullet}$. Prove that $\beta^{\bullet}$ is also a quasi-isomorphism.

##### Solution

---

### Problem 14

Let $P_{0}^{\bullet}, P_{1}^{\bullet}$ be bounded-above complexes of projective objects in an abelian category $\mathcal{A}$. Let $L^{\bullet}$ be a (not necessarily bounded) complex in $C(\mathcal{A})$.
• Assume that there are quasi-isomorphisms $L^{\bullet} \xrightarrow{q-iso.} P_{0}^{\bullet}$ and $L^{\bullet} \xrightarrow{q-iso.} P_{1}^{\bullet}$. Prove that $P_{0}^{\bullet}$ and $P_{1}^{\bullet}$ are homotopy equivalent.
• Assume that there are quasi-isomorphisms $P_{0}^{\bullet} \xrightarrow{q-iso.} L^{\bullet}$ and $P_{1}^{\bullet} \xrightarrow{q-iso.} L^{\bullet}$. Prove that $P_{0}^{\bullet}$ and $P_{1}^{\bullet}$ are homotopy equivalent.

##### Solution

---