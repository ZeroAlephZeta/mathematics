---
aliases:
  - Section 2
---
### Problem 1

In an abelian category, prove that $A\xrightarrow{\varphi} B\xrightarrow{\psi} C$ is exact at $B$ if and only if $\psi$ and $coker\ \varphi$ have the same kernel, if and only if $\varphi$ and $\ker\ \psi$ have the same cokernel.

##### Solution

---

### Problem 2

Consider a push-out diagram
$$ \begin{CD} D @>{\alpha}>> B \\ @V{\beta}VV @VV{\beta'}V \\ A @>{\alpha'}>> A\amalg_{D}B \end{CD} $$
in an abelian category. Prove that if $\alpha$ is a monomorphism, then $\alpha'$ is a monomorphism.

##### Solution

---

### Problem 3

Prove the 'four-lemma' in every abelian category. In fact, show that it is only necessary to prove one of the two forms of the lemma, for the other then follows automatically.

##### Solution

---

### Problem 4

Prove the 'short five-lemma' in any abelian category: consider a commutative diagram
$$ \begin{CD} 0 @>>> L_{1} @>>> M_{1} @>>> N_{1} @>>> 0 \\ @. @VV{\lambda}V @VV{\mu}V @VV{\nu}V @. \\ 0 @>>> L_{0} @>>> M_{0} @>>> N_{0} @>>> 0 \end{CD} $$
with exact rows in any abelian category, and assume that $\lambda$ and $\nu$ are isomorphisms; prove that $\mu$ is an isomorphism, by an explicit arrow-theoretic chase of the diagram.

##### Solution

---

### Problem 5

Prove that the relation used in $\S$2.3 to define the notion of 'element' of an object of an abelian category is indeed an equivalence relation.

##### Solution

---

### Problem 6

Prove that a morphism $\varphi:A\rightarrow B$ in a small abelian category is a monomorphism if and only if it is injective on 'elements'.

##### Solution

---

### Problem 7

Let $\varphi:A\rightarrow B$ be a morphism in a small abelian category, and let $\ker \varphi:K\rightarrow A$ be a kernel of $\varphi$. Prove that the set of 'elements' of $K$ may be identified with $\hat{\varphi}^{-1}(0)$, where $\hat{\varphi}:\hat{A}\rightarrow\hat{B}$ is the induced function on the corresponding sets of elements.

##### Solution

---

### Problem 8

Let $\mathcal{A}$ be an abelian category, and let $A$ be an object of $\mathcal{A}$. Prove that $id_{A}:A\rightarrow A$ and $-id_{A}:A\rightarrow A$ determine the same 'element' of $A$ in the sense of $\S$2.3.

##### Solution

---

### Problem 9

Prove that the equivalence relation $\sim$ introduced in $\S$2.3 does not preserve the addition in $Hom$-sets, in the sense that $\varphi\sim\psi \Rightarrow (\varphi+\eta)\sim(\psi+\eta)$.

##### Solution

---

### Problem 10

Let $\mathcal{A}$ denote an abelian category. Prove that the functor $\mathcal{A}\rightarrow \mathbf{Set}^{*}, A\mapsto\hat{A}$ defined in $\S$2.3 is not faithful in general.

##### Solution

---

### Problem 11

Prove the five-lemma: if
$$ \begin{CD} K_{1} @>>> L_{1} @>>> M_{1} @>>> N_{1} @>>> O_{1} \\ @VVV @VV{\lambda}V @VV{\mu}V @VV{\nu}V @VVV \\ K_{0} @>>> L_{0} @>>> M_{0} @>>> N_{0} @>>> O_{0} \end{CD} $$
is a commutative diagram with exact rows in a (small) abelian category, with monomorphisms, epimorphisms, isomorphisms as indicated, then $\mu$ is an isomorphism. Use 'elements' and the material developed in $\S$2.3.

##### Solution

---

### Problem 12

Let $\lambda:M\rightarrow L$, $\nu:M\rightarrow N$ be morphisms in an abelian category. Prove that
$$ \frac{im\ \lambda}{\lambda(\ker \nu)} \cong \frac{im\ \nu}{\nu(\ker \lambda)} $$

##### Solution

---

### Problem 13

Prove that the abelian category of finite-dimensional $\mathbb{R}$-vector spaces is not equivalent to any full subcategory of $\mathbf{Ab}$. (Hint: If it were, the one-dimensional vector space $\mathbb{R}$ would correspond to an abelian group $A$ such that $End_{Ab}(A)\cong End_{\mathbb{R}\text{-}Vect}(\mathbb{R})$.)

##### Solution

---

### Problem 14

Let $\mathcal{A}$ be an abelian category, and let $\mathcal{A}'$ be a full subcategory of $\mathcal{A}$. Prove that $\mathcal{A}'$ is abelian and the inclusion functor $\mathcal{A}'\subseteq\mathcal{A}$ is exact if and only if
• $\mathcal{A}'$ contains the zero-object of $\mathcal{A}$,
• $\mathcal{A}'$ is closed under $\oplus$, and
• $\mathcal{A}'$ is closed under kernels and cokernels.

##### Solution

---

### Problem 15

Let $\mathcal{A}$ be a small abelian category. Construct a category $\mathcal{F}$ of additive contravariant functors $\mathcal{A}\rightarrow\mathbf{Ab}$, with natural transformations as morphisms, and show that it is abelian.

##### Solution

---

### Problem 16

Let $\mathcal{A}, \mathcal{B}$ be abelian categories, and let $\mathfrak{F}:\mathcal{A}\rightarrow\mathcal{B}$ be a faithful, exact functor. Prove that it is faithfully exact: a sequence $X\rightarrow Y\rightarrow Z$ is exact in $\mathcal{A}$ if and only if the corresponding sequence $\mathfrak{F}(X)\rightarrow\mathfrak{F}(Y)\rightarrow\mathfrak{F}(Z)$ is exact in $\mathcal{B}$.

##### Solution

---

### Problem 17

Upgrade the Yoneda lemma to prove that every small abelian category $\mathcal{A}$ is equivalent to a full subcategory of the category $\mathcal{F}$ of Exercise 2.15, by means of the functor assigning to each object $X$ in $\mathcal{A}$ the functor $h_{X}=Hom_{\mathcal{A}}(\_,X)$. Prove that this Yoneda embedding is left-exact and 'reflects exactness'.

##### Solution

---