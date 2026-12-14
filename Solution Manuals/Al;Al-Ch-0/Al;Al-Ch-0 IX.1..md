---
aliases:
  - Section 1
---
### Problem 1

Prove that if $\psi\circ\varphi$ is an epimorphism, then $\psi$ is an epimorphism. Prove that if $\psi\circ\varphi$ is a monomorphism, then $\varphi$ is a monomorphism.

##### Solution

---

### Problem 2

Let $\varphi:A\rightarrow B$ be a morphism in an additive category. Prove that $\varphi$ is a monomorphism, resp., epimorphism, if and only if $\varphi^{op}$ is.

##### Solution

---

### Problem 3

A preadditive category is a category in which each $Hom$-set is endowed with an abelian group structure in such a way that composition maps are bilinear. Prove that a ring is 'the same as' a preadditive category with a single object.

##### Solution

---

### Problem 4

Let $\mathcal{A}$ be an additive category (preadditive would suffice), and let $A$ be an object of $\mathcal{A}$. Show that $End_{\mathcal{A}}(A)$ has a natural ring structure.

##### Solution

---

### Problem 5

Let $A, B$ be objects of an additive category $\mathcal{A}$, with zero-object 0. Since 0 is both final and initial, $Hom_{\mathcal{A}}(A,0)$ and $Hom_{\mathcal{A}}(0,B)$ are both singletons, so the image of the composition $A\rightarrow 0\rightarrow B$ is a single element $e$ of $Hom_{\mathcal{A}}(A,B)$. Prove that this is the identity element of the abelian group $Hom_{\mathcal{A}}(A,B)$. (Hint: Prove $e+e=e.$) In the text, this element is denoted 0, the 'zero-morphism'. Prove that for every morphism $\varphi$ in $\mathcal{A}, \varphi\circ 0=0$ and $0\circ\varphi=0$.

##### Solution

---

### Problem 6

Prove that an object $A$ of an additive category $\mathcal{A}$ is a zero-object if and only if $id_{A}$ equals the zero-morphism $A\rightarrow A$.

##### Solution

---

### Problem 7

Give a categorical definition of cokernel in the spirit of the definition for kernel given in Example VIII.1.11, and verify that the ordinary notion of cokernel in $R$-$\mathbf{Mod}$ satisfies this categorical requirement. Verify that your definition agrees with the one given in Definition 1.2.

##### Solution

---

### Problem 8

Let $\varphi:A\rightarrow B$ be a morphism in an additive category $\mathcal{A}$. Prove that $\iota:K\rightarrow A$ is a kernel for $\varphi$ if and only if for all objects $Z$ the induced sequence $0\longrightarrow Hom_{\mathcal{A}}(Z,K)\longrightarrow Hom_{\mathcal{A}}(Z,A)\longrightarrow Hom_{\mathcal{A}}(Z,B)$ is exact. Formulate an analogous result for cokernels.

##### Solution

---

### Problem 9

This exercise completes the proofs of results given in the text. Let $\mathcal{A}$ be an additive category.
• Let $\iota:K\rightarrow A$ be a kernel in $\mathcal{A}$; prove that $\iota$ is a monomorphism.
• Let $\varphi:A\rightarrow B$ be a morphism in $\mathcal{A}$. If $\varphi$ has a cokernel, prove that $\varphi$ is an epimorphism if and only if $B\rightarrow 0$ is its cokernel.
• If $\mathcal{A}$ is abelian, prove that every kernel in $\mathcal{A}$ is the kernel of its cokernel.

##### Solution

---

### Problem 10

Prove that the opposite $\mathcal{A}^{op}$ of an abelian category is an abelian category.

##### Solution

---

### Problem 11

Let $\mathcal{A}$ be an abelian category, and let $\mathcal{C}$ be any small category. Prove that the functor category $\mathcal{A}^{\mathcal{C}}$ is an abelian category. For every object $X$ of $\mathcal{C}$, prove that the assignment $\mathfrak{F}\mapsto\mathfrak{F}(X)$ determines an exact functor $\mathbb{X}:\mathcal{A}^{\mathcal{C}}\rightarrow\mathcal{A}$.

##### Solution

---

### Problem 12

For a ring $R$, let $\mathbf{R}$ denote the preadditive category with a single object determined by $R$. Prove that the category $R$-$\mathbf{Mod}$ of left-$R$-modules is equivalent to the full subcategory consisting of additive functors in the functor category $\mathbf{Ab}^{\mathbf{R}}$. What about the category of right-$R$-modules?

##### Solution

---

### Problem 13

Let $R$ be a commutative ring, and let $R$-$\mathbf{Mod}^{fg}$ denote the category of finitely generated $R$-modules. Show that $R$-$\mathbf{Mod}^{fg}$ need not be an abelian category; prove that it is, provided $R$ is Noetherian.

##### Solution

---

### Problem 14

Let $T$ be a topological space. Define the category of $\mathcal{A}$-valued sheaves on $T$. Prove that presheaves on $T$ with values in an abelian category form an abelian category.

##### Solution

---

### Problem 15

Consider the presheaf of continuous complex-valued functions $\mathcal{C}$ on a circle $S^{1}$ and the presheaf $\mathcal{C}^{*}$ of continuous complex-valued functions that do not vanish anywhere along the circle. Use the exponential map to define a morphism $\exp:\mathcal{C}\rightarrow\mathcal{C}^{*}$. Prove that $\exp$ is not an epimorphism of presheaves.

##### Solution

---

### Problem 16

Consider the pull-back diagram
$$ \begin{CD} A\times_{C}B @>>> B \\ @VVV @VV{\psi}V \\ A @>{\varphi}>> C \end{CD} $$
in an abelian category; prove that the induced morphism from the source of $\ker \psi'$ to the source of $\ker \psi$ is an isomorphism. State and prove an analogous result for push-outs.

##### Solution

---

### Problem 17

Prove that the morphism $(\pi_{A},\pi_{B}): A\amalg B\rightarrow A\times B$ defined for objects $A, B$ of an abelian category is an epimorphism.

##### Solution

---

### Problem 18

Formulate a notion of 'intersection' of two monomorphisms with a common target $A\rightarrowtail Z, B\rightarrowtail Z$ in an abelian category. Prove that the intersection of the natural monomorphisms $A\longrightarrow A\oplus B, B\longrightarrow A\oplus B$ is 0.

##### Solution

---

### Problem 19

Formulate the universal property satisfied by the coimage of a morphism in an abelian category.

##### Solution

---

### Problem 20

Let $\varphi:A\rightarrow B$ be a morphism in an abelian category, with coimage $A\rightarrow C$ and let $C\rightarrow B$ be the induced morphism. Prove that $C\rightarrow B$ is a monomorphism.

##### Solution

---

### Problem 21

Let $\varphi:A\rightarrow B$ be a morphism in an abelian category, and assume $\varphi$ decomposes as an epimorphism $\pi$ followed by a monomorphism $i$: $A\xrightarrow{\pi}C\xrightarrow{i}B$. Prove that necessarily $\pi = coim \varphi$ and $i = im \varphi$.

##### Solution

---