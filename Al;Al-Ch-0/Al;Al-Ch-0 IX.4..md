---
aliases:
  - Section 4
---
### Problem 1

Verify that the cone of a morphism of complexes is a complex.

##### Solution

---

### Problem 2

Let $L^{\bullet}=\cdot\cdot\cdot\rightarrow 0\rightarrow L\rightarrow 0\rightarrow\cdot\cdot\cdot$ and $M^{\bullet}=\cdot\cdot\cdot\rightarrow 0\rightarrow M\rightarrow 0\rightarrow\cdot\cdot\cdot$ be two complexes concentrated in degree 0. Giving a morphism $\alpha^{\bullet}:L^{\bullet}\rightarrow M^{\bullet}$ is then the same as giving a morphism $\alpha:L\rightarrow M$. Describe the mapping cone in this case and its cohomology.

##### Solution

---

### Problem 3

Let $\alpha^{\bullet}:L^{\bullet}\rightarrow M^{\bullet}$ be a morphism of bounded complexes. Note that the mapping cone $MC(\alpha)^{\bullet}$ of $\alpha$ is also bounded; thus, the three complexes $L^{\bullet}, M^{\bullet}, MC(\alpha)^{\bullet}$ have a well-defined universal Euler characteristic $\chi$. Prove that $\chi(MC(\alpha)^{\bullet})=\chi(M^{\bullet})-\chi(L^{\bullet})$.

##### Solution

---

### Problem 4

Prove that the homotopy relation between morphisms of complexes and the relation of homotopy equivalence between complexes are equivalence relations.

##### Solution

---

### Problem 5

Let $\alpha_{k}^{\bullet},\beta_{k}^{\bullet}:L_{k}^{\bullet}\rightarrow M_{k}^{\bullet}, k=0,1$, be morphisms of cochain complexes. Assume that $\alpha_{0}\sim\beta_{0}, \alpha_{1}\sim\beta_{1}$. Prove that $\alpha_{0}\oplus\alpha_{1}\sim\beta_{0}\oplus\beta_{1}$ as morphisms $L_{0}^{\bullet}\oplus L_{1}^{\bullet}\rightarrow M_{0}^{\bullet}\oplus M_{1}^{\bullet}.$

##### Solution

---

### Problem 6

Let $\alpha^{\bullet},\alpha_{0}^{\bullet},\alpha_{1}^{\bullet}:L^{\bullet}\rightarrow M^{\bullet}$ and $\beta^{\bullet},\beta_{0}^{\bullet},\beta_{1}^{\bullet}:M^{\bullet}\rightarrow N^{\bullet}$ be morphisms of cochain complexes.
(i) Assume that $\alpha^{\bullet}\sim 0$ or $\beta^{\bullet}\sim 0$. Prove that $\beta^{\bullet}\circ\alpha^{\bullet}\sim 0$.
(ii) Assume that $\alpha_{0}^{\bullet}\sim\alpha_{1}^{\bullet}$ and $\beta_{0}^{\bullet}\sim\beta_{1}^{\bullet}$. Prove that $\beta_{0}^{\bullet}\circ\alpha_{0}^{\bullet}\sim\beta_{1}^{\bullet}\circ\alpha_{1}^{\bullet}$.

##### Solution

---

### Problem 7

Prove that the equivalence class of morphisms of complexes $L^{\bullet}\rightarrow M^{\bullet}$ homotopic to a given morphism is parametrized by the set of collections of morphisms $h^{i}:L^{i}\rightarrow M^{i-1}$, modulo the morphisms of complexes $L[1]^{\bullet}\rightarrow M^{\bullet}.$

##### Solution

---

### Problem 8

Let $\alpha^{\bullet}$ be a morphism of complexes, homotopic to the identity. Prove directly (without appealing to Corollary 4.2) that the mapping cone of $\alpha^{\bullet}$ is exact.

##### Solution

---

### Problem 9

Let $\alpha^{\bullet}:L^{\bullet}\rightarrow M^{\bullet}$ be a morphism of cochain complexes. The mapping cylinder $MCyl(\alpha)^{\bullet}$ is the cochain complex with objects $L^{i}\oplus L^{i+1}\oplus M^{i}$ in degree $i$ and differential $d_{MCyl(\alpha)}^{\bullet}$ defined by
$$d_{MCyl(\alpha)}^{i}(l,l^{\prime},m)=(d_{L^{\bullet}}^{i}(l)+l^{\prime},-d_{L^{\bullet}}^{i+1}(l^{\prime}),\alpha^{i+1}(l^{\prime})+d_{M^{\bullet}}^{i}(m)).$$
Verify that $d_{MCyl(\alpha)^{\bullet}}^{i+1}\circ d_{MCyl(\alpha)}^{i}=0$ and hence that $MCyl(\alpha)^{\bullet}$ is indeed a cochain complex.

##### Solution

---

### Problem 10

Prove that two cochain maps $\alpha^{\bullet},\beta^{\bullet}:L^{\bullet}\rightarrow M^{\bullet}$ are homotopic in the sense of Definition 4.8 if and only if they extend to a cochain morphism $(-\alpha^{\bullet},h^{\bullet},\beta^{\bullet}): MCyl(id_{L^{\bullet}})\rightarrow M^{\bullet}.$

##### Solution

---

### Problem 11

For a cochain morphism $\alpha^{\bullet}:L^{\bullet}\rightarrow M^{\bullet}$, prove that there is an exact sequence of cochain complexes
$$ 0\longrightarrow L^{\bullet}\longrightarrow MCyl(\alpha)^{\bullet}\longrightarrow MC(\alpha)^{\bullet}\longrightarrow 0. $$

##### Solution

---

### Problem 12

With notation as in Exercise 4.9, prove that there is an exact sequence of cochain complexes
$$ 0\longrightarrow M^{\bullet}\longrightarrow MCyl(\alpha)^{\bullet}\longrightarrow MC(id_{L^{\bullet}})^{\bullet}\longrightarrow 0. $$
Deduce that there is a quasi-isomorphism $M^{\bullet}\rightarrow MCyl(\alpha)^{\bullet}$.

##### Solution

---

### Problem 13

Define maps $\rho^{\bullet}:M^{\bullet}\rightarrow MCyl(\alpha)^{\bullet}$ and $\sigma^{\bullet}:MCyl(\alpha)^{\bullet}\rightarrow M^{\bullet}$ by $\rho^{i}(m)=(0,0,m), \sigma^{i}(l,l^{\prime},m)=m-\alpha^{i}(l)$. Prove that $\rho^{\bullet}, \sigma^{\bullet}$ are both cochain morphisms. Note that $\sigma^{\bullet}\rho^{\bullet}=id_{M^{\bullet}}$, and prove that $\rho^{\bullet}\sigma^{\bullet}$ is homotopic to $id_{MCyl(\alpha)^{\bullet}}$. Conclude that $M^{\bullet}$ and $MCyl(\alpha)^{\bullet}$ are homotopy equivalent.

##### Solution

---

### Problem 14

Combine Exercises 4.11, 4.12, and 4.13 to conclude that, up to homotopy equivalence, a cochain morphism $\alpha^{\bullet}:L^{\bullet}\rightarrow M^{\bullet}$ may be replaced with a monomorphism $L^{\bullet}\rightarrow MCyl(\alpha)^{\bullet}$ that induces the same morphism $H^{\bullet}(\alpha^{\bullet})$ in cohomology and whose cokernel is the mapping cone $MC(\alpha)^{\bullet}$.

##### Solution

---

### Problem 15

Prove that, in general, additive functors do not preserve quasi-isomorphisms. Prove that exact functors do.

##### Solution

---

### Problem 16

Prove Theorem 4.14.[cite: 8]

##### Solution

---