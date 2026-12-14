---
aliases:
  - Section 3
---
### Problem 1

Verify that a combination of pure tensors $\sum_{i}(m_{i}\otimes n_{i})$ is zero in the tensor product $M\otimes_{R}N$ if and only if $\sum_{i}(m_{i},n_{i})\in\mathbb{Z}^{\oplus(M\times N)}$ is a combination of elements of the form
$(m,n_{1}+n_{2})-(m,n_{1})-(m,n_{2})$,
$(m_{1}+m_{2},n)-(m_{1},n)-(m_{2},n)$,
$(rm,n)-(m,rn)$,
with $m, m_{1}, m_{2}\in M, n, n_{1}, n_{2} \in N, r\in R$.

##### Solution

---

### Problem 2

If $f:R\rightarrow S$ is a ring homomorphism and $M, N$ are $S$-modules (hence $R$-modules by restriction of scalars), prove that there is a canonical homomorphism of $R$-modules $M\otimes_{R}N\rightarrow M\otimes_{S}N.$

##### Solution

---

### Problem 3

Let $R, S$ be commutative rings, and let $M$ be an $R$-module, $N$ an $(R, S)$-bimodule, and $P$ an $S$-module. Prove that there is an isomorphism of $R$-modules
$M\otimes_{R}(N\otimes_{S}P)\cong(M\otimes_{R}N)\otimes_{S}P.$
In this sense, $\otimes$ is 'associative'.

##### Solution

---

### Problem 4

Use the associativity of the tensor product (Exercise 3.3) to prove again the formulas given in Exercise 2.6. (Use Exercise 2.5.)

##### Solution

---

### Problem 5

Let $f:R\rightarrow S$ be a ring homomorphism. Prove that $f^{!}$ commutes with limits, $f^{*}$ commutes with colimits, and $f_{*}$ commutes with both. In particular, deduce that these three functors all preserve finite direct sums.

##### Solution

---

### Problem 6

Let $f:R\rightarrow S$ be a ring homomorphism, and let $\varphi:N_{1}\rightarrow N_{2}$ be a homomorphism of $S$-modules. Prove that $\varphi$ is an isomorphism if and only if $f_{*}(\varphi)$ is an isomorphism. In fact, prove that $f_{*}$ is faithfully exact: a sequence of $S$-modules $0\longrightarrow L\longrightarrow M\longrightarrow N\longrightarrow 0$ is exact if and only if the sequence of $R$-modules $0\longrightarrow f_{*}(L)\longrightarrow f_{*}(M)\longrightarrow f_{*}(N)\longrightarrow 0$ is exact. In particular, a sequence of $R$-modules is exact if and only if it is exact as a sequence of abelian groups.

##### Solution

---

### Problem 7

Let $i:k\subseteq F$ be a finite field extension, and let $W$ be an $F$-vector space of finite dimension $n$. Compute the dimension of $i_{*}(W)$ as a $k$-vector space (where $i_{*}$ is restriction of scalars).

##### Solution

---

### Problem 8

Let $i:k\subseteq F$ be a finite field extension, and let $V$ be a $k$-vector space of dimension $n$. Compute the dimension of $i^{*}(V)$ and $i^{!}(V)$ as $F$-vector spaces.

##### Solution

---

### Problem 9

Let $f:R\rightarrow S$ be a ring homomorphism, and let $M$ be an $R$-module. Prove that the extension $f^{*}(M)$ satisfies the following universal property: if $N$ is an $S$-module and $\varphi:M\rightarrow N$ is an $R$-linear map, then there exists a unique $S$-linear map $\tilde{\varphi}:f^{*}(M)\rightarrow N$ making the diagram commute:
$$M \xrightarrow{\iota} f^{*}(M), \quad \varphi: M \rightarrow N, \quad \tilde{\varphi}: f^{*}(M) \rightarrow N$$
where $\iota:M\rightarrow f^{*}(M)=M\otimes_{R}S$ is defined by $m\mapsto m\otimes 1$. (Thus, $f^{*}(M)$ is the 'best approximation' to the $R$-module $M$ in the category of $S$-modules.)

##### Solution

---

### Problem 10

Prove the following projection formula: if $f:R\rightarrow S$ a ring homomorphism, $M$ is an $R$-module, and $N$ is an $S$-module, then $f_{*}(f^{*}(M)\otimes_{S}N)\cong M\otimes_{R}f_{*}(N)$ as $R$-modules.

##### Solution

---

### Problem 11

Let $f:R\rightarrow S$ be a ring homomorphism, and let $M$ be a flat $R$-module. Prove that $f^{*}(M)$ is a flat $S$-module.

##### Solution

---

### Problem 12

In 'geometric' contexts, one would actually work with categories which are opposite to the category of commutative rings. A ring homomorphism $f:R\rightarrow S$ corresponds to a morphism $f^{\circ}:S^{\circ}\rightarrow R^{\circ}$ in the opposite category, and we can simply define $f^{\circ}_{*}$, etc., to be $f_{*}$, etc. For morphisms $f^{\circ}:S^{\circ}\rightarrow R^{\circ}$ and $g^{\circ}:T^{\circ}\rightarrow S^{\circ}$ in the opposite category, prove that
• $(f^{\circ}\circ g^{\circ})_{*}\cong {f^{\circ}}_{*}\circ {g^{\circ}}_{*}$,
• $(f^{\circ}\circ g^{\circ})^{*}\cong g^{\circ*}\circ f^{\circ*}$,
• $(f^{\circ}\circ g^{\circ})^{!}\cong g^{\circ!}\circ f^{\circ!}$
where $\cong$ stands for 'naturally isomorphic'.

##### Solution

---

### Problem 13

Let $p>0$ be a prime integer, and let $\pi:\mathbb{Z}\rightarrow\mathbb{Z}/p\mathbb{Z}$ be the natural projection. Compute $\pi^{*}(A)$ and $\pi^{!}(A)$ for all finitely generated abelian groups $A$, as a vector space over $\mathbb{Z}/p\mathbb{Z}$. Compute $\iota^{*}(A)$ and $\iota^{!}(A)$ for all finitely generated abelian groups $A$, where $\iota:\mathbb{Z}\hookrightarrow\mathbb{Q}$ is the natural inclusion.

##### Solution

---

### Problem 14

Let $f:R\rightarrow S$ be an onto ring homomorphism; thus, $S\cong R/I$ for some ideal $I$ of $R$.
• Prove that, for all $R$-modules $M, f^{!}(M)\cong\{m\in M|\forall a\in I, am = 0\}$, while $f^{*}(M)\cong M/IM$.
• Prove that, for all $S$-modules $N, f^{!}f_{*}(N)\cong N$ and $f^{*}f_{*}(N)\cong N$.
• Prove that $f_{*}$ is fully faithful.
• Deduce that if there is an onto homomorphism $R\rightarrow S$ then $S$-$\mathbf{Mod}$ is equivalent to a full subcategory of $R$-$\mathbf{Mod}$.

##### Solution

---

### Problem 15

Let $f:R\rightarrow S$ be a ring homomorphism, and assume that the functor $f_{*}: S\text{-}\mathbf{Mod} \rightarrow R\text{-}\mathbf{Mod}$ is an equivalence of categories.
• Prove that there is a homomorphism of rings $\overline{g}:S\rightarrow End_{Ab}(R)$ such that the composition $R\rightarrow S\rightarrow End_{Ab}(R)$ is the homomorphism realizing $R$ as a module over itself (that is, the homomorphism studied in Proposition III.2.7).
• Use the fact that $S$ is commutative to deduce that $\overline{g}(S)$ is isomorphic to $R$. Deduce that $f_{*}$ has a left-inverse $g_{*}: R\text{-}\mathbf{Mod} \rightarrow S\text{-}\mathbf{Mod}$ induced by some $g:S\rightarrow R$.
• Therefore, $f_{*}\circ g_{*}$ is naturally isomorphic to the identity; in particular, $f_{*}g_{*}(S)\cong S$ as an $R$-module. Prove that this implies that $g$ is injective. (If $a\in ker~g$, prove that $a$ is in the annihilator of $f_{*}g_{*}(S).$)
• Conclude that $f$ is an isomorphism.

##### Solution

---