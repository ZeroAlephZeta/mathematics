---
aliases:
  - Section 3
---
### Problem 1

Let $(M^{\bullet},d^{\bullet})$ be a resolution of an object $A$ of an abelian category. Verify that there are exact complexes
$\dots \xrightarrow{d^{-3}} M^{-2} \xrightarrow{d^{-2}} M^{-1} \longrightarrow \ker d^{0} \longrightarrow A \longrightarrow 0 \longrightarrow \dots,$
$\dots \longrightarrow 0 \longrightarrow A \longrightarrow coker\ d^{0} \longrightarrow M^{1} \xrightarrow{d^{1}} M^{2} \xrightarrow{d^{2}} \dots$
and that replacing $A$ by 0 in these complexes produces new resolutions of $A$.

##### Solution

---

### Problem 2

Let $\mathbf{I}$ be the category whose objects are the integers and where $Hom_{\mathbf{I}}(m,n)$ consists of a singleton if $m\le n$ and is $\emptyset$ otherwise. Show that the category $C(\mathcal{A})$ of cochain complexes is a full subcategory of the abelian category $\mathcal{A}^{\mathbf{I}}$.

##### Solution

---

### Problem 3

Verify that the category $C(\mathcal{A})$ of cochain complexes in an abelian category is itself an abelian category.

##### Solution

---

### Problem 4

Let $\mathcal{A}$ be an abelian category. Define a category $Seq(\mathcal{A})$ whose objects are short exact sequences in $\mathcal{A}$ and where morphisms are commutative diagrams linking two such sequences.
• Prove that $Seq(\mathcal{A})$ is an additive category.
• Prove that $Seq(\mathcal{A})$ has kernels and cokernels.
• Show that, for every object $X$ of $\mathcal{A}$, the diagram with $id_X$ morphisms is both a monomorphism and an epimorphism in $Seq(\mathcal{A})$, although it is neither a monomorphism nor an epimorphism in $C(\mathcal{A})$ if $X\ne 0$.
• Prove that $Seq(\mathcal{A})$ is not abelian if $\mathcal{A}$ has nonzero objects.

##### Solution

---

### Problem 5

Let $(L^{\bullet},d_{L^{\bullet}}^{\bullet})$ be a cochain complex; define new differentials ${d^{\prime}}_{L^{\bullet}}^{\bullet}$ by arbitrarily changing the sign of $d_{L^{\bullet}}^{i}:{d^{\prime}}_{L^{\bullet}}^{i}=\pm d_{L^{\bullet}}^{i}.$ Show that $(L^{\bullet},{d^{\prime}}_{L^{\bullet}}^{\bullet})$ is a cochain complex isomorphic to $(L^{\bullet},d_{L^{\bullet}}^{\bullet})$.

##### Solution

---

### Problem 6

Provide an arrow-theoretic proof of Lemma 3.4.

##### Solution

---

### Problem 7

Let $\mathcal{A}, \mathcal{B}$ be abelian categories. An additive functor $\mathfrak{F}:\mathcal{A}\rightarrow\mathcal{B}$ is exact if it maps short exact sequences in $\mathcal{A}$ to short exact sequences in $\mathcal{B}$. Prove that exact functors commute with cohomology: if $\mathfrak{F}$ is exact and $L^{\bullet}$ is a cochain complex in $\mathcal{A}$, then $H^{\bullet}(\mathfrak{F}(L^{\bullet}))\cong\mathfrak{F}(H^{\bullet}(L^{\bullet})).$

##### Solution

---

### Problem 8

For any $i$, give an example of a short exact sequence of complexes $0\longrightarrow L^{\bullet}\longrightarrow M^{\bullet}\longrightarrow N^{\bullet}\longrightarrow 0$ such that the sequence $0\longrightarrow H^{i}(L^{\bullet})\longrightarrow H^{i}(M^{\bullet})\longrightarrow H^{i}(N^{\bullet})\longrightarrow 0$ is not exact at either $H^{i}(L^{\bullet})$ or $H^{i}(N^{\bullet})$.

##### Solution

---

### Problem 9

Provide the gory details for the long exact cohomology sequence (Theorem 3.5).

##### Solution

---

### Problem 10

Every complex $(L^{\bullet},\lambda^{\bullet})$ determines a complex $ker^{\bullet}$, with the object $\ker \lambda^{i+1}$ in degree $i$, connected by zero-morphisms, and a complex $coker^{\bullet}$, with the object $coker\ \lambda^{i-1}$ in degree $i$, also connected by zero-morphisms. Prove that $\lambda^{\bullet}$ induces a morphism $\overline{\lambda}^{\bullet}:coker^{\bullet}\rightarrow ker^{\bullet}$ in the abelian category of complexes, such that $\ker \overline{\lambda}^{\bullet}\cong H^{\bullet}(L^{\bullet})$ and $coker\ \overline{\lambda}^{\bullet}\cong H(L^{\bullet})[1]^{\bullet}$. Now work out the whole long exact cohomology sequence as a consequence of the snake lemma.

##### Solution

---

### Problem 11

Prove that the long exact cohomology sequence is functorial, in the sense that it defines a covariant functor from the category $Seq(C(\mathcal{A}))$ of short exact sequences of complexes to the category of complexes.

##### Solution

---

### Problem 12

Redo Exercise III.7.17.

##### Solution

---

### Problem 13

Let $\mathcal{A}$ be an abelian category. Define a new category $d\mathcal{A}$, whose objects are pairs $(A, d)$, where $A$ is an object of $\mathcal{A}$ and $d:A\rightarrow A$ is a morphism such that $d^{2}=0$. Morphisms $(A,d_{A})\rightarrow(B,d_{B})$ in $d\mathcal{A}$ are morphisms $\varphi:A\rightarrow B$ commuting with the differentials.
• Prove that $d\mathcal{A}$ is an abelian category.
• For any $(A, d)$ in $d\mathcal{A}$, prove that $d$ induces a morphism $\overline{d}: coker\ d \rightarrow \ker d$.
• Define $H(A,d)$ to be $coker\ \overline{d} \cong H(A,d)$. Show that $H$ defines an additive functor $d\mathcal{A}\rightarrow\mathcal{A}$ and that this functor is not exact in general.
• Prove that every short exact sequence $0\longrightarrow(A,d_{A})\longrightarrow(B,d_{B})\longrightarrow(C,d_{C})\longrightarrow 0$ in $d\mathcal{A}$ induces an exact triangle $H(A,d_{A}) \xrightarrow{} H(B,d_{B}) \xrightarrow{} H(C,d_{C}) \xrightarrow{+1} H(A,d_{A})$.

##### Solution

---

### Problem 14

Prove that if one of the vertices of a 'special' triangle arising from a short exact sequence of complexes is exact, then the other two vertices have isomorphic cohomologies, possibly up to a shift.

##### Solution

---