---
aliases:
  - Section 8
---
### Problem 1

Let $\mathcal{A}, \mathcal{B}$ be abelian categories, let $A^{\bullet}$ be an exact complex in $C(\mathcal{A})$, and let $\mathfrak{F}$ be a right-exact functor $\mathcal{A}\rightarrow\mathcal{B}$. Let $K^{i}$ be the kernel of $d_{A^{\bullet}}^{i}$. Prove that
$$H^{i}(C(\mathfrak{F})(A^{\bullet}))\cong \ker(\mathfrak{F}(K^{i+1})\rightarrow\mathfrak{F}(A^{i+1})).$$

##### Solution

---

### Problem 2

Let $M$ be an object of an abelian category $\mathcal{A}$ with enough projectives, and let $\mathfrak{F}:\mathcal{A}\rightarrow\mathcal{B}$ be an additive functor. Let $A^{\bullet}$ be an $\mathfrak{F}$-acyclic resolution of $M$, and let $J^{i}:=\text{im } d_{A^{\bullet}}^{i}$. Prove that $L_{i}\mathfrak{F}(M)\cong L_{1}\mathfrak{F}(J^{-i+1})$ for all $i>1$.

##### Solution

---

### Problem 3

Verify carefully that $d_{tot}\circ d_{tot}=0$ (cf. Claim 8.7).

##### Solution

---

### Problem 4

We have obtained a double complex from a commutative array of objects $M^{i,j}$ and differentials $d_{h}^{\bullet,\bullet}, d_{v}^{\bullet,\bullet}$ by 'changing the signs of every other column'. Prove that changing the sign of every other row leads to an isomorphic double complex. (In particular, the cohomology of the total complex is essentially unaffected by flipping the original array.)

##### Solution

---

### Problem 5

With notation as in Example 8.8, prove that the $i$-th cohomology of the total complex of $Hom_{\mathcal{A}}(L^{\bullet},M^{\bullet})$ is isomorphic to $Hom_{K(\mathcal{A})}(L^{\bullet},M^{\bullet}[i])$. (Warning: These isomorphisms require careful sign adjustments.)

##### Solution

---

### Problem 6

Let $M^{\bullet,\bullet}$ be a double complex on an abelian category $\mathcal{A}$, such that (for example) $M^{i,j}=0$ for $i, j>0$. Prove that $H^{k}(TC(M)^{\bullet})=0$ if the rows (or the columns) of $M^{\bullet,\bullet}$ are exact at all $M^{i,j}$ with $i+j=k$.

##### Solution

---

### Problem 7

Prove Claim 8.11.

##### Solution

---

### Problem 8

Let $\mathcal{A}, \mathcal{B}, \mathcal{C}$ be abelian categories, and let $\mathfrak{F}:\mathcal{A}\rightarrow\mathcal{B}, \mathfrak{G}:\mathcal{B}\rightarrow\mathcal{C}$ be additive functors. Assume that $\mathcal{A}$ and $\mathcal{B}$ have enough projectives, that $\mathfrak{F}$ sends projectives of $\mathcal{A}$ to $\mathfrak{G}$-acyclic objects of $\mathcal{B}$, and that $\mathfrak{G}$ is right-exact.
Let $A$ be an object of $\mathcal{A}$, and let $M^{\bullet}:\dots\rightarrow M^{-2}\rightarrow M^{-1}\rightarrow M^{0}\rightarrow 0$ be a projective resolution of $A$. Let $P_{\mathfrak{F}M^{\bullet}}^{\bullet}$ be a Cartan-Eilenberg resolution of the complex $\mathfrak{F}M^{\bullet}$ (as constructed in Corollary 7.9). Consider the complex
$(\dagger)$  $\dots \longrightarrow \mathfrak{G}(P_{\mathfrak{F}M^{-2}}^{\bullet}) \longrightarrow \mathfrak{G}(P_{\mathfrak{F}M^{-1}}^{\bullet}) \longrightarrow \mathfrak{G}(P_{\mathfrak{F}M^{0}}^{\bullet}) \longrightarrow 0$
obtained by applying $\mathfrak{G}$ to $P_{\mathfrak{F}M^{\bullet}}^{\bullet}$. Let $T^{\bullet}$ be the total complex corresponding to $(\dagger)$.
Prove that $H^{n}(T^{\bullet})\cong L_{n}(\mathfrak{G}\circ\mathfrak{F})(A).$
(Hint: Prove that the cohomology of each term of $(\dagger)$ is concentrated in degree 0, and apply Theorem 8.12.)

##### Solution

---

### Problem 9

Prove Theorem 8.14: Let $M, N$ be modules over a commutative ring $R$, and let $P_{M}^{\bullet}$, resp., $Q_{N}^{\bullet}$, be a projective resolution of $M$, resp., an injective resolution of $N$; prove that
$$H^{i}(Hom_{R}(P_{M}^{\bullet},N))\cong H^{i}(Hom_{R}(M,Q_{N}^{\bullet})),$$
completing the justification for the definition of the $Ext$ functors given in $\S$VIII.6.4.

##### Solution

---

### Problem 10

If an abelian category $\mathcal{A}$ has enough projectives and injectives, we can define functors $Ext_{\mathcal{A}}^{i}$ as derived functors of $Hom_{\mathcal{A}}$, by resolving either component.
Prove that an object $P$ of $\mathcal{A}$ is projective if and only if $Ext_{\mathcal{A}}^{1}(P,B)=0$ for all objects $B$ of $\mathcal{A}$, if and only if $Ext_{\mathcal{A}}^{i}(P,B)=0$ for all objects $B$ of $\mathcal{A}$ and all $i\ge 1$.
Prove that an object $Q$ of $\mathcal{A}$ is injective if and only if $Ext_{\mathcal{A}}^{1}(A,Q)=0$ for all objects $A$ of $\mathcal{A}$, if and only if $Ext_{\mathcal{A}}^{i}(A,Q)=0$ for all objects $A$ of $\mathcal{A}$ and all $i\ge 1$.

##### Solution

---

### Problem 11

Let $\mathcal{A}$ be an abelian category with enough injectives and projectives. The projective dimension of an object $A$ of $\mathcal{A}$ is the minimum number $d=pd(A)$ such that there exists a projective resolution
$\dots\longrightarrow P^{-d}\longrightarrow P^{-d+1}\longrightarrow\cdot\cdot\cdot\longrightarrow P^{0}\longrightarrow 0 \longrightarrow \dots$
of $A$, if this number exists, or $\infty$ if $A$ has no finite projective resolution. Prove that the following are equivalent:
(i) $pd(A)\le d.$
(ii) If $0\rightarrow K\rightarrow P^{-d+1}\rightarrow\cdot\cdot\cdot\rightarrow P^{0}\rightarrow A \rightarrow 0$ is a resolution of $A$ and all $P^{i}$ are projective, then $K$ is also projective.
(iii) $Ext^{n}(A,B)=0$ for all objects $B$ and all $n>d$.
(iv) $Ext^{d+1}(A,B)=0$ for all objects $B$.

##### Solution

---

### Problem 12

Let $\mathcal{A}$ be an abelian category with enough injectives and projectives. The injective dimension of an object $B$ of $\mathcal{A}$ is the minimum number $d=id(B)$ such that there exists an injective resolution
$\cdot\cdot\cdot\longrightarrow 0 \longrightarrow B \longrightarrow Q^{0}\longrightarrow\cdot\cdot\cdot\longrightarrow Q^{d-1}\longrightarrow Q^{d}\longrightarrow 0 \longrightarrow \cdot\cdot\cdot$
of $B$, if this number exists, or $\infty$ if $B$ has no finite injective resolution. Prove that the following are equivalent:
(i) $id(B)\le d.$
(ii) If $0\rightarrow B \rightarrow Q^{0}\rightarrow\cdot\cdot\cdot\rightarrow Q^{d-1}\rightarrow C\rightarrow 0$ is a resolution of $B$ and all $Q^{i}$ are injective, then $C$ is also injective.
(iii) $Ext^{n}(A,B)=0$ for all objects $A$ and all $n>d$.
(iv) $Ext^{d+1}(A,B)=0$ for all objects $A$.

##### Solution

---

### Problem 13

Let $\mathcal{A}$ be an abelian category with enough injectives and projectives. Prove that the supremum of $pd(A), A\in Obj(\mathcal{A})$, equals the supremum of $id(B), B\in Obj(\mathcal{A})$, and give an $Ext$ interpretation for this number.
This is called the global dimension of $\mathcal{A}$.

##### Solution

---

### Problem 14

Let $\mathcal{A}, \mathcal{B}, \mathcal{C}$ be categories. A bifunctor $\mathfrak{F}:\mathcal{A}\times\mathcal{B}\rightarrow\mathcal{C}$ is an assignment of an object $\mathfrak{F}(A,B)$ of $\mathcal{C}$ for every object $A$ of $\mathcal{A}$ and $B$ of $\mathcal{B}$, such that for all objects $A$ in $\mathcal{A}, B$ in $\mathcal{B}$, $\mathfrak{F}^{A}:=\mathfrak{F}(A,\_)$ is a functor and $\mathfrak{F}_{B}:=\mathfrak{F}(\_,B)$ is a functor; further, for all morphisms $A_{1}\rightarrow A_{2}$ in $\mathcal{A}, B_{1}\rightarrow B_{2}$ in $\mathcal{B}$, the induced diagram commutes.
Now assume that $\mathcal{A}, \mathcal{B}, \mathcal{C}$ are abelian categories and that $\mathfrak{F}:\mathcal{A}\times\mathcal{B}\rightarrow\mathcal{C}$ is a bifunctor, such that $\mathfrak{F}^{A}$ is additive and covariant, $\mathfrak{F}_{B}$ is additive and contravariant, and both are left-exact. Also, assume that $\mathcal{B}$ has enough injectives.
Say that an object $E$ of $\mathcal{A}$ is $\mathfrak{F}$-exact if the functor $\mathfrak{F}^{E}$ is exact. An '$\mathfrak{F}$-exact resolution' of an object $A$ of $\mathcal{A}$ is a resolution in $C^{\le 0}(\mathcal{A})$ consisting of $\mathfrak{F}$-exact objects. The category $\mathcal{A}$ has 'enough $\mathfrak{F}$-exact objects' if every object $A$ admits an epimorphism $E\rightarrow A$ with $\mathfrak{F}$-exact source. Assume that this is the case, so that every object of $\mathcal{A}$ admits an $\mathfrak{F}$-exact resolution.
Since $\mathcal{B}$ has enough injectives, the functor $\mathfrak{F}^{A}$ can be right-derived for every object $A$. Define $T^{i}\mathfrak{F}_{B}(A)$ to be $R^{i}\mathfrak{F}^{A}(B)$; note that $T^{0}\mathfrak{F}_{B}(A)=\mathfrak{F}^{A}(B)=\mathfrak{F}(A,B)=\mathfrak{F}_{B}(A)$.
• Prove that every exact sequence $0\rightarrow A_{1}\rightarrow A_{2}\rightarrow A_{3}\rightarrow 0$ in $\mathcal{A}$ induces a long exact sequence
$0\longrightarrow\mathfrak{F}_{B}(A_{3})\longrightarrow\mathfrak{F}_{B}(A_{2})\longrightarrow\mathfrak{F}_{B}(A_{1}) \xrightarrow{\delta_{0}} T^{1}\mathfrak{F}_{B}(A_{3}) \dots$
• Prove that the $T^{i}\mathfrak{F}_{B}$ form a $\delta$-functor.
• Prove that if $E$ is an $\mathfrak{F}$-exact object of $\mathcal{A}$, then $T^{i}\mathfrak{F}_{B}(E)=0$ for $i>0$, and deduce that the $T^{i}\mathfrak{F}_{B}$ form a universal $\delta$-functor.
Let $E^{\bullet}:\dots\rightarrow E^{-2}\rightarrow E^{-1}\rightarrow E^{0}\rightarrow A\rightarrow 0$ be an $\mathfrak{F}$-exact resolution of $A$. Then $T^{i}\mathfrak{F}_{B}\cong H^{i}(\mathfrak{F}_{B}(E^{\bullet}))$.

##### Solution

---