---
aliases:
  - Section 9
---
### Problem 1

Let $\mathcal{A}$ be an abelian category. Since the objects of $K(\mathcal{A})$ and $D(\mathcal{A})$ are simply cochain complexes, a 'universal Euler characteristic' $\chi$ is defined for bounded complexes in these categories. Prove that if $A \rightarrow B \rightarrow C \xrightarrow{+1} A[1]$ is a distinguished triangle in $K(\mathcal{A})$ or $D(\mathcal{A})$, then $\chi(B)=\chi(A)+\chi(C).$

##### Solution

---

### Problem 2

Let $\mathcal{A}$ be an abelian category, and suppose two complexes $L^{\bullet}, N^{\bullet}$ are connected by an 'upside-down roof'
$$L^{\bullet} \xrightarrow{q-iso.} M^{\bullet} \xleftarrow{} N^{\bullet}$$
Prove that they are also connected by a regular roof: there exists a complex $\underline{N}^{\bullet}$ and morphisms $\underline{N}^{\bullet}\rightarrow L^{\bullet}$ and $\underline{N}^{\bullet}\rightarrow N^{\bullet}$ such that the diagram
$$ \begin{CD} @. \underline{N}^{\bullet} @. \\ @V{q-iso.}VV @VVV \\ L^{\bullet} @. N^{\bullet} \\ @V{q-iso.}VV @VVV \\ M^{\bullet} @= M^{\bullet} \end{CD} $$
commutes in $K(\mathcal{A})$. Deduce that the composition of two roofs may be consolidated into a single roof in $K(\mathcal{A})$. (Hint: Let $\alpha^{\bullet}:L^{\bullet}\rightarrow M^{\bullet}, \beta^{\bullet}:N^{\bullet}\rightarrow M^{\bullet}$ be the given morphisms, with $\alpha^{\bullet}$ a quasi-isomorphism. Consider the composition $\gamma^{\bullet}:N^{\bullet}\rightarrow M^{\bullet}\rightarrow MC(\alpha)^{\bullet}$, and let $\underline{N}^{\bullet}:=MC(\gamma)[-1]^{\bullet}$.)

##### Solution

---

### Problem 3

Let $\alpha^{\bullet}:L^{\bullet}\rightarrow M^{\bullet}$ be an isomorphism of cochain complexes. Prove that $MC(\alpha)^{\bullet}$ is homotopy equivalent to 0.

##### Solution

---

### Problem 4

Let $\alpha^{\bullet}:L^{\bullet}\rightarrow M^{\bullet}$ be a cochain morphism, and let $\beta^{\bullet}:M^{\bullet}\rightarrow MC(\alpha)^{\bullet}$ be the natural morphism. Prove that $MC(\beta)^{\bullet}$ is homotopy equivalent to $L[1]^{\bullet}$.

##### Solution

---

### Problem 5

Let $0\longrightarrow L^{\bullet}\xrightarrow{\alpha^{\bullet}} M^{\bullet}\xrightarrow{\beta^{\bullet}} N^{\bullet}\longrightarrow 0$ be a short exact sequence of cochain complexes on an abelian category.
• Prove that there is a cochain morphism $\gamma^{\bullet}:MC(\alpha)^{\bullet}\rightarrow N^{\bullet}$ through which $\beta^{\bullet}:M^{\bullet}\rightarrow N^{\bullet}$ factors.
• Prove that $MC(\gamma)^{\bullet}$ is an exact complex.
• Conclude that $MC(\alpha)^{\bullet}$ is quasi-isomorphic to $N^{\bullet}$.

##### Solution

---

### Problem 6

Let $0\longrightarrow L^{\bullet}\xrightarrow{\alpha^{\bullet}} M^{\bullet}\xrightarrow{\beta^{\bullet}} N^{\bullet}\longrightarrow 0$ be a short exact sequence of cochain complexes on an abelian category $\mathcal{A}$. Prove that there is a morphism $N^{\bullet}\rightarrow L[1]^{\bullet}$ in the derived category $D(\mathcal{A})$, inducing the connecting morphism $H^{i}(N^{\bullet})\rightarrow H^{i+1}(L^{\bullet})$ in cohomology.

##### Solution

---

### Problem 7

Prove Claim 9.1: The derived couple $A' \xrightarrow{\alpha'} A' \xrightarrow{\beta'} E' \xrightarrow{\gamma'} A'$ is again an exact triangle.

##### Solution

---

### Problem 8

Let $(E_{r},d_{r})_{r=1,2,\dots}$ be a spectral sequence arising from an exact couple. Prove that the limit $E_{\infty}$ is isomorphic to $\gamma^{-1}(\bigcap_{r}\text{im } \alpha^{r})/\beta(\bigcup_{r}\ker \alpha^{r})$. (Hint: In fact, $Z_{r+1}=\gamma^{-1}(\text{im } \alpha^{r})$ and $B_{r+1}=\beta(\ker \alpha^{r})$.)

##### Solution

---

### Problem 9

Let ${}_{v}E_{r}$ be the spectral sequence of a first-quadrant double complex from the vertical filtration, as in $\S$9.3. Prove that ${}_{v}E_{r}^{i,j}= {}_{v}E_{\infty}^{i,j}$ for $r>j+1$.

##### Solution

---

### Problem 10

Let $\mathcal{A}, \mathcal{B}, \mathcal{C}$ be abelian categories, and let $\mathfrak{F}:\mathcal{A}\rightarrow\mathcal{B}, \mathfrak{G}:\mathcal{B}\rightarrow\mathcal{C}$ be additive functors. Assume that $\mathcal{A}$ and $\mathcal{B}$ have enough projectives, that $\mathfrak{F}$ sends projectives of $\mathcal{A}$ to $\mathfrak{G}$-acyclic objects of $\mathcal{B}$, and that $\mathfrak{G}$ is right-exact.
Let $A$ be an object of $\mathcal{A}$, and let $M^{\bullet}:\dots\rightarrow M^{-2}\rightarrow M^{-1}\rightarrow M^{0}\rightarrow 0$ be a projective resolution of $A$. Let $P_{\mathfrak{F}M^{\bullet}}^{\bullet}$ be a Cartan-Eilenberg resolution of the complex $\mathfrak{F}M^{\bullet}$. Consider the complex
$(\dagger)$  $\dots \longrightarrow \mathfrak{G}(P_{\mathfrak{F}M^{-2}}^{\bullet}) \longrightarrow \mathfrak{G}(P_{\mathfrak{F}M^{-1}}^{\bullet}) \longrightarrow \mathfrak{G}(P_{\mathfrak{F}M^{0}}^{\bullet}) \longrightarrow 0$
obtained by applying $\mathfrak{G}$ to $P_{\mathfrak{F}M^{\bullet}}^{\bullet}$.
Now take the double complex associated with $(\dagger)$, and construct the spectral sequence corresponding to the horizontal filtration. Prove that the $E_{2}$ term of this sequence has terms
${}_{h}E_{2}^{p,q}=L_{p}\mathfrak{G}(L_{q}\mathfrak{F}(A))$.
This is the Grothendieck spectral sequence mentioned at the end of $\S$9.3. Prove that it abuts to $L_{\bullet}(\mathfrak{G}\circ\mathfrak{F})(A)$.

##### Solution

---