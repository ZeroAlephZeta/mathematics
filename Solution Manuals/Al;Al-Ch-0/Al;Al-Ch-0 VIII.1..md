---
aliases:
  - Sectioin 1
---
### Problem 1

Prove that $\mathbb{R}$ and $\mathbb{C}$ are isomorphic as $\mathbb{Q}$-vector spaces. (In particular, $(\mathbb{R}, +)$ and $(\mathbb{C}, +)$ are isomorphic as groups.)

##### Solution

---

### Problem 2

Prove that the sets listed in Exercise III.1.4 are all $\mathbb{R}$-vector spaces, and compute their dimensions.

##### Solution

---

### Problem 3

Prove that $\mathfrak{su}_{2}(\mathbb{C})\cong\mathfrak{so}_{3}(\mathbb{R})$ as $\mathbb{R}$-vector spaces. (This is immediate, and not particularly interesting, from the dimension computation of Exercise 1.2. However, these two spaces may be viewed as the tangent spaces to $SU_{2}(\mathbb{C})$, resp., $SO_{3}(\mathbb{R})$, at $I$; the surjective homomorphism $SU_{2}(\mathbb{C})\rightarrow SO_{3}(\mathbb{R})$ you constructed in Exercise II.8.9 induces a more 'meaningful' isomorphism $\mathfrak{su}_{2}(\mathbb{C})\rightarrow\mathfrak{so}_{3}(\mathbb{R})$. Can you find this isomorphism?)

##### Solution

---

### Problem 4

Let $V$ be a vector space over a field $k$. A Lie bracket on $V$ is an operation $[\cdot,\cdot]:V\times V\rightarrow V$ such that
• $(\forall u,v,w\in V),(\forall a,b\in k),$
$[au+bv,w]=a[u,w]+b[v,w]$, $[w,au+bv]=a[w,u]+b[w,v],$
• $(\forall v\in V),[v,v]=0$,
• and $(\forall u,v,w\in V)$, $[[u,v],w]+[[v,w],u]+[[w,u],v]=0$.
(This axiom is called the Jacobi identity.) A vector space endowed with a Lie bracket is called a Lie algebra. Define a category of Lie algebras over a given field. Prove the following:
• In a Lie algebra $V$, $[u,v]=-[v,u]$ for all $u,v\in V$.
• If $V$ is a $k$-algebra, then $[v,w]:=vw-wv$ defines a Lie bracket on $V$, so that $V$ is a Lie algebra in a natural way.
• This makes $\mathfrak{gl}_{n}(\mathbb{R})$, $\mathfrak{gl}_{n}(\mathbb{C})$ into Lie algebras. The sets listed in Exercise III.1.4 are all Lie algebras, with respect to a Lie bracket induced from $\mathfrak{gl}$.
• $\mathfrak{su}_{2}(\mathbb{C})$ and $\mathfrak{so}_{3}(\mathbb{R})$ are isomorphic as Lie algebras over $\mathbb{R}$.

##### Solution

---

### Problem 5

Let $R$ be an integral domain. Prove or disprove the following:
• Every linearly independent subset of a free $R$-module may be completed to a basis.
• Every generating subset of a free $R$-module contains a basis.

##### Solution

---

### Problem 6

Prove Lemma 1.8.

##### Solution

---

### Problem 7

Let $R$ be an integral domain, and let $M=R^{\oplus A}$ be a free $R$-module. Let $K$ be the field of fractions of $R$, and view $M$ as a subset of $V=K^{\oplus A}$ in the evident way. Prove that a subset $S\subseteq M$ is linearly independent in $M$ (over $R$) if and only if it is linearly independent in $V$ (over $K$). Conclude that the rank of $M$ (as an $R$-module) equals the dimension of $V$ (as a $K$-vector space). Prove that if $S$ generates $M$ over $R$, then it generates $V$ over $K$. Is the converse true?

##### Solution

---

### Problem 8

Deduce Corollary 1.11 from Proposition 1.9.

##### Solution

---

### Problem 9

Let $R$ be a commutative ring, and let $M$ be an $R$-module. Let $\mathfrak{m}$ be a maximal ideal in $R$, such that $\mathfrak{m}M=0$ (that is, $rm=0$ for all $r\in\mathfrak{m}$, $m\in M$). Define in a natural way a vector space structure over $R/\mathfrak{m}$ on $M$.

##### Solution

---

### Problem 10

Let $R$ be a commutative ring, and let $F=R^{\oplus B}$ be a free module over $R$. Let $\mathfrak{m}$ be a maximal ideal of $R$, and let $k=R/\mathfrak{m}$ be the quotient field. Prove that $F/\mathfrak{m}F\cong k^{\oplus B}$ as $k$-vector spaces.

##### Solution

---

### Problem 11

Prove that commutative rings satisfy the IBN property. (Use Proposition V.3.5 and Exercise 1.10.)

##### Solution

---

### Problem 12

Let $V$ be a vector space over a field $k$, and let $R=End_{k-Vect}(V)$ be its ring of endomorphisms. (Note that $R$ is not commutative in general.)
• Prove that $End_{k-Vect}(V\oplus V)\cong R^{4}$ as an $R$-module.
• Prove that $R$ does not satisfy the IBN property if $V=k^{\oplus\mathbb{N}}$.
(Note that $V\cong V\oplus V$ if $V=k^{\oplus\mathbb{N}}$.)

##### Solution

---

### Problem 13

Let $A$ be an abelian group such that $End_{Ab}(A)$ is a field of characteristic 0. Prove that $A\cong\mathbb{Q}$. (Hint: Prove that $A$ carries a $\mathbb{Q}$-vector space structure; what must its dimension be?)

##### Solution

---

### Problem 14

Let $V$ be a finite-dimensional vector space, and let $\varphi:V\rightarrow V$ be a homomorphism of vector spaces. Prove that there is an integer $n$ such that $\ker \varphi^{n+1}=\ker \varphi^{n}$ and $\text{im } \varphi^{n+1}=\text{im } \varphi^{n}$. Show that both claims may fail if $V$ has infinite dimension.

##### Solution

---

### Problem 15

Consider the question of Exercise 1.14 for free $R$-modules $F$ of finite rank, where $R$ is an integral domain that is not a field. Let $\varphi:F\rightarrow F$ be an $R$-module homomorphism. What property of $R$ immediately guarantees that $\ker \varphi^{n+1}=\ker \varphi^{n}$ for $n\gg 0$? Show that there is an $R$-module homomorphism $\varphi:F\rightarrow F$ such that $\text{im } \varphi^{n+1}\subsetneq \varphi^{n}$ for all $n\ge 0$.

##### Solution

---

### Problem 16

Let $M$ be a module over a ring $R$. A finite composition series for $M$ (if it exists) is a decreasing sequence of submodules
$$M=M_{0}\supseteq M_{1}\supseteq\cdot\cdot\cdot\supseteq M_{m}=\langle 0 \rangle$$
in which all quotients $M_{i}/M_{i+1}$ are simple $R$-modules. The length of a series is the number of strict inclusions. The composition factors are the quotients $M_{i}/M_{i+1}$.
Prove a Jordan-Hölder theorem for modules: any two finite composition series of a module have the same length and the same (multiset of) composition factors. (Adapt the proof of Theorem IV.3.2.)
We say that $M$ has length $m$ if $M$ admits a finite composition series of length $m$. This notion is well-defined as a consequence of the result you just proved.

##### Solution

---

### Problem 17

Prove that a $k$-vector space $V$ has finite length as a module over $k$ if and only if it is finite-dimensional and that in this case its length equals its dimension.

##### Solution

---

### Problem 18

Let $M$ be an $R$-module of finite length $m$.
• Prove that every submodule $N$ of $M$ has finite length $n\le m$. (Adapt the proof of Proposition IV.3.4.)
• Prove that the 'descending chain condition' (d.c.c.) for submodules holds in $M$. (Use induction on the length.)
• Prove that if $R$ is an integral domain that is not a field and $F$ is a free $R$-module, then $F$ has finite length if and only if it is the $0$-module.

##### Solution

---

### Problem 19

Let $k$ be a field, and let $f(x)\in k[x]$ be any polynomial. Prove that there exists a multiple of $f(x)$ in which all exponents of nonzero monomials are prime integers. (Example: for $f(x)=1+x^{5}+x^{6}$, $(1+x^{5}+x^{6})(2x^{2}-x^{3}+x^{5}-x^{8}+x^{9}-x^{10}+x^{11}) = 2x^{2}-x^{3}+x^{5}+2x^{7}+2x^{11}-x^{13}+x^{17}$.)
(Hint: $k[x]/(f(x))$ is a finite-dimensional $k$-vector space.)

##### Solution

---

### Problem 20

Let $A, B$ be sets. Prove that the free groups $F(A)$, $F(B)$ are isomorphic if and only if there is a bijection $A\cong B$. (For the interesting direction: remember that $F(A)\cong F(B)\Rightarrow F^{ab}(A)\cong F^{ab}(B)$, by Exercise II.7.12). This extends the result of Exercise II.7.13 to possibly infinite sets $A, B$.

##### Solution

---