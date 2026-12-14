---
aliases:
  - Section 6
---
### Problem 1

Let $k$ be an infinite field, and let $n$ be any positive integer.
• Prove that there are finitely many equivalence classes of matrices in $\mathcal{M}_{n}(k)$.
• Prove that there are infinitely many similarity classes of matrices in $\mathcal{M}_{n}(k)$.

##### Solution

---

### Problem 2

Let $F$ be a free $R$-module of rank $n$, and let $\alpha,\beta\in End_{R}(F)$. Prove that $det(\alpha\circ\beta)=det(\alpha)det(\beta)$. Prove that $\alpha$ is invertible if and only if $det(\alpha)$ is invertible.

##### Solution

---

### Problem 3

Prove that if $\alpha$ and $\beta$ are similar, then $det(\alpha)=det(\beta)$ and $tr(\alpha)=tr(\beta)$.

##### Solution

---

### Problem 4

Let $F$ be a finitely generated free $R$-module, and let $\alpha$ be a linear transformation of $F$. Give an example of an injective $\alpha$ which is not surjective; in fact, prove that $\alpha$ is not surjective precisely when $det \alpha$ is not a unit.

##### Solution

---

### Problem 5

Let $k$ be a field, and view $k[t]$ as a vector space over $k$ in the evident way. Give an example of a $k$-linear transformation $k[t]\rightarrow k[t]$ which is injective but not surjective; give an example of a linear transformation which is surjective but not injective.

##### Solution

---

### Problem 6

Prove that two $2\times 2$ matrices have the same characteristic polynomial if and only if they have the same trace and determinant. Find two $3\times 3$ matrices with the same trace and determinant but different characteristic polynomials.

##### Solution

---

### Problem 7

Let $\alpha\in End_{R}(F)$ be a linear transformation on a free $R$-module $F$. Prove that the set of polynomials $f(t)\in R[t]$ such that $f(\alpha)=0$ is an ideal of $R[t]$.

##### Solution

---

### Problem 8

Let $A\in\mathcal{M}_{n}(R)$ be a square matrix, and let $A^{t}$ be its transpose. Prove that $A$ and $A^{t}$ have the same characteristic polynomial and the same annihilator ideals.

##### Solution

---

### Problem 9

Prove the Cayley-Hamilton theorem, as follows. Recall that every square matrix $M$ has an adjoint matrix, which we will denote $adj(M)$, and that $adj(M)\cdot M=det(M)\cdot I$ Applying this to $M=tI-A$ gives
$$ adj(tI-A)\cdot(tI-A)=P_{\alpha}(t)\cdot I. $$
Prove that there exist matrices $B_{k}\in\mathcal{M}_{n}(R)$ such that $adj(tI-A)=\sum_{k=0}^{n-1}B_{k}t^{k}$; then use the equation above to obtain $P_{\alpha}(A)=0$.

##### Solution

---

### Problem 10

Let $F_{1}, F_{2}$ be free $R$-modules of finite rank, and let $\alpha_{1}, \alpha_{2}$ be linear transformations of $F_{1}, F_{2}$. Let $F=F_{1}\oplus F_{2}$, and let $\alpha=\alpha_{1}\oplus\alpha_{2}$ be the linear transformation of $F$ restricting to $\alpha_{1}$ on $F_{1}$ and $\alpha_{2}$ on $F_{2}$.
• Prove that $P_{\alpha}(t)=P_{\alpha_{1}}(t)P_{\alpha_{2}}(t)$.
• Find an example showing that the minimal polynomial is not multiplicative under direct sums.

##### Solution

---

### Problem 11

Let $\alpha$ be a linear transformation of a finite-dimensional vector space $V$, and let $V_{1}$ be an invariant subspace, that is, such that $\alpha(V_{1})\subseteq V_{1}$ Let $\alpha_{1}$ be the restriction of $\alpha$ to $V_{1}$, and let $V_{2}=V/V_{1}$. Prove that $\alpha$ induces a linear transformation $\alpha_{2}$ on $V_{2}$, and show that $P_{\alpha}(t)=P_{\alpha_{1}(t)}P_{\alpha_{2}(t)}$. Also, prove that $tr \alpha^{r}=tr \alpha_{1}^{r}+tr \alpha_{2}^{r}$, for all $r\ge 0$.

##### Solution

---

### Problem 12

Let $\alpha$ be a linear transformation of a finite-dimensional $\mathbb{C}$-vector space $V$. Prove the identity of formal power series with coefficients in $\mathbb{C}$:
$$ \frac{1}{det(1-\alpha t)}=exp(\sum_{r=1}^{\infty}tr \alpha^{r}\frac{t^{r}}{r}) $$

##### Solution

---

### Problem 13

Let $A$ be a square matrix with integer entries. Prove that if $\lambda$ is a rational eigenvalue of $A$, then in fact $\lambda\in\mathbb{Z}$.

##### Solution

---

### Problem 14

Let $\lambda$ be an eigenvalue of two similar transformations $\alpha, \beta$. Prove that the geometric multiplicities of $\lambda$ with respect to $\alpha$ and $\beta$ coincide.

##### Solution

---

### Problem 15

Let $\alpha$ be a linear transformation on a free $R$-module $F$, and let $v_{1},\dots,v_{n}$ be eigenvectors corresponding to pairwise distinct eigenvalues $\lambda_{1},\dots,\lambda_{n}$. Prove that $v_{1},\dots,v_{n}$ are linearly independent.

##### Solution

---

### Problem 16

The standard inner product on $V=\mathbb{R}^{n}$ is the map $V\times V\rightarrow\mathbb{R}$ defined by $(v,w):=v^{t}\cdot w$. The standard hermitian product on $W=\mathbb{C}^{n}$ is the map $W\times W\rightarrow\mathbb{C}$ defined by $(v,w):=v^{\dagger}\cdot w,$ where $v^{\dagger}$ stands for the conjugate transpose. These products satisfy linearity properties. Prove that a matrix $M\in\mathcal{M}_{n}(\mathbb{R})$ belongs to $O_{n}(\mathbb{R})$ if and only if it preserves the standard inner product on $\mathbb{R}^{n}$. Likewise, prove that a matrix $M\in\mathcal{M}_{n}(\mathbb{C})$ belongs to $U_{n}(\mathbb{C})$ if and only if it preserves the standard hermitian product on $\mathbb{C}^{n}$.

##### Solution

---

### Problem 17

We say that two vectors $v, w$ of $\mathbb{R}^{n}$ or $\mathbb{C}^{n}$ are orthogonal if $(v,w)=0$. The orthogonal complement $v^{\perp}$ of $v$ is the set of vectors $w$ that are orthogonal to $v$. Prove that if $v\ne 0$ in $V=\mathbb{R}^{n}$ or $\mathbb{C}^{n}$, then $v^{\perp}$ is a subspace of $V$ of dimension $n-1$.

##### Solution

---

### Problem 18

Let $V=\mathbb{R}^{n}$, endowed with the standard inner product. A set of distinct vectors $v_{1},\dots,v_{r}$ is orthonormal if $(v_{i},v_{j})=0$ for $i\ne j$ and 1 for $i=j$. Prove that $M\in O_{n}(\mathbb{R})$ if and only if the columns of $M$ are orthonormal, if and only if the rows of $M$ are orthonormal. Formulate and prove an analogous statement for $U_{n}(\mathbb{C})$.

##### Solution

---

### Problem 19

Let $v_{1},\dots,v_{r}$ form an orthonormal set of vectors in $\mathbb{R}^{n}$.
• Prove that $v_{1},\dots,v_{r}$ are linearly independent; so they form an orthonormal basis of the space $V$ they span.
• Let $w=a_{1}v_{1}+\dots+a_{r}v_{r}$ be a vector of $V$. Prove that $a_{i}=(v_{i},w)$.
• More generally, prove that if $w\in\mathbb{R}^{n}$, then $(v_{i},w)$ is the component of $v_{i}$ in the orthogonal projection $w_{V}$ of $w$ onto $V$. (That is, prove that $w-w_{V}$ is orthogonal to all vectors of $V$.)

##### Solution

---

### Problem 20

The Gram-Schmidt process takes as input a choice of linearly independent vectors $v_{1},\dots,v_{r}$ of $\mathbb{R}^{n}$ and returns vectors $w_{1},\dots,w_{r}$ spanning the same space $V$ spanned by $v_{1},\dots,v_{r}$ and such that $(w_{i},w_{j})=0$ for $i\ne j$. Scaling each $w_{i}$ by its length, this yields an orthonormal basis for $V$. Here is how the process works: $w_{1}:=v_{1}$. For $k\ge 1, w_{k}:=v_{k}$ minus its orthogonal projection onto $\langle w_{1},\dots,w_{k-1}\rangle$. Prove that this process accomplishes the stated goal.

##### Solution

---

### Problem 21

A matrix $M\in\mathcal{M}_{n}(\mathbb{R}^{n})$ is symmetric if $M^{t}=M$ Prove that $M$ is symmetric if and only if $(\forall v,w\in\mathbb{R}^{n})$, $(Mv,w)=(v,Mw)$. A matrix $M\in\mathcal{M}_{n}(\mathbb{C}^{n})$ is hermitian if $M^{\dagger}=M$ Prove that $M$ is hermitian if and only if $(\forall v,w\in\mathbb{C}^{n}), (Mv,w)=(v,Mw)$.

##### Solution

---

### Problem 22

Prove that the eigenvalues of a hermitian matrix are real. Also, prove that if $v, w$ are eigenvectors of a hermitian matrix, corresponding to different eigenvalues, then $(v,w)=0$.

##### Solution

---