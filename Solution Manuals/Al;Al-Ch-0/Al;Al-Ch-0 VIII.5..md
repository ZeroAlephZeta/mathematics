---
aliases:
  - Section 5
---
### Problem 1

Prove that if $F$ is a free $R$-module of finite rank and $N$ is any $R$-module, then $Hom_{R}(F,N)\cong F^{\vee}\otimes_{R}N.$

##### Solution

---

### Problem 2

Let $\alpha:A\rightarrow B$ be a homomorphism of $R$-modules. Prove that $\alpha$ is an epimorphism if the induced map $\alpha^{*}:Hom_{R}(B,N)\rightarrow Hom_{R}(A,N)$ is injective for all $R$-modules $N$ and $\alpha$ is a monomorphism if $\alpha^{*}$ is surjective for all $N$.
Prove that the converse to the first statement holds and the converse to the second statement does not hold. However, show that if $\alpha$ admits a left-inverse, then $\alpha^{*}$ is surjective for all $N$.

##### Solution

---

### Problem 3

Prove that a sequence $0\longrightarrow A\xrightarrow{\alpha} B\xrightarrow{\beta} C\longrightarrow 0$ of $R$-modules is exact if the induced sequence
(*) $0\longrightarrow Hom_{R}(C,N)\xrightarrow{\beta^{*}} Hom_{R}(B,N)\xrightarrow{\alpha^{*}} Hom_{R}(A,N)\longrightarrow 0$
is exact for all $R$-modules $N$. Remember that the converse does not hold, since in general $Hom_{R}(\_,N)$ is not exact. What extra hypothesis on $\alpha$ would guarantee the exactness of (*) for all $N$?

##### Solution

---

### Problem 4

Let $I$ be an ideal of $R$. As $I^{2}\subseteq I$, there is a natural restriction map $Hom_{R}(I,R/I)\rightarrow Hom_{R}(I^{2},R/I)$. Prove that the image of this map is 0. Prove that $Hom_{R}(I/I^{2},R/I)\cong Hom_{R}(I,R/I)$.

##### Solution

---

### Problem 5

Prove that the evaluation map $M^{\vee}\otimes_{R}F\rightarrow Hom_{R}(M,F)$ is an isomorphism if $F$ is free of finite rank, providing an alternative proof of Proposition 5.5.

##### Solution

---

### Problem 6

Show that $(\mathbb{Z}/2\mathbb{Z})^{\vee}=Hom_{\mathbb{Z}}(\mathbb{Z}/2\mathbb{Z},\mathbb{Z})=0.$

##### Solution

---

### Problem 7

Prove 'directly' that $(R^{\oplus S})^{\vee}\cong R^{S}$: how does an $R$-linear map $R^{\oplus S}\rightarrow R$ determine a function $S\rightarrow R$ and what is the inverse of this correspondence?

##### Solution

---

### Problem 8

Prove that the datum of an $R$-linear map $M\rightarrow M^{\vee}$ is equivalent to the datum of an $R$-bilinear map $M\times M\rightarrow R$, and explain why this equivalence can be set up in two ways. If $F=R^{n}$ is a free $R$-module of finite rank, determine the bilinear map $F\times F\rightarrow R$ corresponding to the isomorphism $F\cong F^{\vee}$ given in Corollary 5.7.

##### Solution

---

### Problem 9

An $R$-bilinear map $\varphi:M\times M\rightarrow R$ is nondegenerate if the induced maps $M\rightarrow M^{\vee}$ are injective, and it is nonsingular if they are isomorphisms. The notions coincide if $M$ is a finite-dimensional vectors space. Prove that the 'standard inner product' in $\mathbb{R}^{n}$ is nondegenerate.
If $M$ is free of rank $n$, let $(e_{1},...,e_{n})$ be a basis of $M$, and let $A=(a_{ij})$ be the matrix with entries $a_{ij}=\varphi(e_{i},e_{j})$. Prove that $\varphi$ is nondegenerate if and only if $\det A$ is nonzero, and it is nonsingular if and only if $\det A$ is a unit.

##### Solution

---

### Problem 10

Prove Lemma 5.15.

##### Solution

---

### Problem 11

Let $M$ be a finitely generated module over a PID, of rank $r$. 'Compute' the dual $M^{\vee}$.

##### Solution

---

### Problem 12

Let $M, N$ be $R$-modules. Show that there is a canonical bijection $Hom_{R}(N,M^{\vee})\cong Hom_{R}(M,N^{\vee}).$ Choosing $N=M^{\vee}$ the left-hand side has a distinguished element, namely the identity $M^{\vee}\rightarrow M^{\vee}$. Prove that the corresponding element on the right is the map $\omega:M\rightarrow M^{\vee\vee}$ defined in §5.2.

##### Solution

---

### Problem 13

Let $F\cong R^{n}$ be a finite-rank free $R$-module. Verify that the composition of the (noncanonical) isomorphisms $F\cong F^{\vee}\cong F^{\vee\vee}$ from Corollary 5.7 is the (canonical) isomorphism $\omega$ defined in §5.2.

##### Solution

---

### Problem 14

Let $F$ be a free $R$-module (of any rank). Prove that the canonical map $F\rightarrow F^{\vee\vee}$ is injective. What is the simplest example you know of a module $M$ such that $M\rightarrow M^{\vee\vee}$ is not injective?

##### Solution

---

### Problem 15

Let $V$ be a vector space, and let $W\subseteq V$ be a subspace. The annihilator of $W$ is $W^{\perp}:=\{\tilde{v}\in V^{\vee}|(\forall w\in W),\tilde{v}(w)=0\}$.
Prove that $W^{\perp}$ is a subspace of $V^{\vee}$. If $\dim V=n$ and $\dim W=r$, prove that $\dim W^{\perp}=n-r$.
Assuming $V$ is finite dimensional, prove that, under the canonical isomorphism $V^{\vee\vee}\cong V$, $W^{\perp\perp}$ maps isomorphically to $W$.

##### Solution

---

### Problem 16

Let $0\longrightarrow F_{1}\longrightarrow F_{2}\longrightarrow F_{3}\longrightarrow 0$ be an exact sequence of free $R$-modules. Viewing $F_{1}$ as a submodule of $F_{2}$ and extrapolating the notation introduced for vector spaces in Exercise 5.15, prove that $F_{1}^{\perp}\cong F_{3}^{\vee}$.

##### Solution

---

### Problem 17

Let $V$ be a vector space of dimension $n$. Prove that there is a natural bijection between the Grassmannian $Gr(r,V)$ of $r$-dimensional subspaces of $V$ and the Grassmannian $Gr(n-r,V^{\vee})$ of $(n-r)$-dimensional subspaces of the dual of $V$. (Use Exercise 5.15.)
In particular, the Grassmannian $Gr_{k}(n-1,n)$ has the same structure as the projective space $\mathbb{P}V=Gr_{k}(1,n)$.

##### Solution

---

### Problem 18

Let $F$ be a free $R$-module of finite rank. For any $r\ge 1$, define a multilinear map
$$\delta: \underbrace{F\times\cdot\cdot\cdot\times F}_{r} \times \underbrace{F^{\vee}\times\cdot\cdot\cdot\times F^{\vee}}_{r} \rightarrow R$$
by $\delta(v_{1},...,v_{r},\tilde{w}_{1},...,\tilde{w}_{r})=det(\tilde{w}_{i}(v_{j}))_{i=1,\cdot\cdot\cdot,r}.$
• Prove that $\delta$ is multilinear and alternating in the first $r$ and in the last $r$ entries.
• Deduce that $\delta$ induces a bilinear map $\tilde{\delta}:\Lambda^{r}(F)\times\Lambda^{r}(F^{\vee})\rightarrow R$.
• Prove that $\tilde{\delta}$ induces an isomorphism $(\Lambda^{r}(F))^{\vee}\cong\Lambda^{r}(F^{\vee}).$

##### Solution

---

### Problem 19

Let $R$ be a ring, not necessarily commutative, and let $M$ be a left-$R$-module. Prove that $M^{\vee}$ carries a natural right-$R$-module structure. Prove that $R^{\vee}$ is isomorphic as a ring to the opposite ring $R^{\circ}$.

##### Solution

---