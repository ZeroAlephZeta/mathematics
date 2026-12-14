---
aliases:
  - The Category of All Categories
---
### Problem 1

For small categories $A$, $B$, and $C$, establish a bijection $$\mathrm{Hom}(A\times B,C)\cong \mathrm{Hom}(A,C^{B}),$$
and show that it is natural in $A$, $B$, and $C$. Hence show that $-\times B: \mathbf{Cat}\to \mathbf{Cat}$ has a right adjoint.

##### Solution

Given categories $A$, $B$, and $C$, we construct functors $$\varphi_{A,B,C}: \mathrm{Hom}_{}(A\times B, C)\to \mathrm{Hom}_{}(A, C^{B})\quad \text{and}\quad \psi_{A,B,C}:\mathrm{Hom}_{}(A, C^{B})\to \mathrm{Hom}_{}(A\times B, C) , $$
and show that they are inverses of each other, making the two categories isomorphic.

###### Defining $\varphi_{A,B,C}$ and showing functoriality

To define $\varphi_{A,B,C}$, for each $F,G: A\times B\to C$ and $\alpha: F\Rightarrow G$, we define functors $\tilde{F}\coloneqq\varphi_{A,B,C}F$ and $\tilde{G}\coloneqq\varphi_{A,B,C}G$, and natural transformation $\tilde{\alpha}: \tilde{F}\Rightarrow \tilde{G}$, where $\tilde{F},\tilde{G}: A\to C^{B}$, i.e. for all $a\in A$, we have functors $\tilde{F}_{a},\tilde{G}_{a}: B\to C$ and for $f: a\to a'$ in $A$, we have the natural transformations $\tilde{F}_{f}: \tilde{F}_{a}\Rightarrow \tilde{F}_{a'}$ and $\tilde{G}_{f}: \tilde{G}_{a}\Rightarrow \tilde{G}_{a'}$. We start from the rear end.

For each $a\in A$, define $\tilde{F}_{a}: B\to C$ by $\tilde{F}_{a}b\coloneqq F(a,b)$ and $\tilde{F}_{a}g\coloneqq F(\mathrm{id}_{a},g)$ for all $b\in B$ and $g: b\to b'$ in $B$. This functorial since $$\tilde{F}_{a}(\mathrm{id}_{b})=F(\mathrm{id}_{a},\mathrm{id}_{b})=\mathrm{id}_{F(a,b)}=\mathrm{id}_{\tilde{F}_{a}b},$$
and for $g_{1}: b\to b'$ and $g_{2}: b'\to b''$ in $B$, we have $$  \tilde{F}_{a}(g_{2}g_{1}) = F(\mathrm{id}_{a},g_{2}g_{1}) = F(\mathrm{id}_{a},g_{2}) (\mathrm{id}_{a},g_{1}) = F(\mathrm{id}_{a},g_{2}) \circ F(\mathrm{id}_{a},g_{1}) = \tilde{F}_{a}(g_{2}) \circ \tilde{F}_{a}(g_{1}) .   $$
Then, for $f: a\to a'$ in $A$, define the natural transformation $\tilde{F}_{f}: \tilde{F}_{a}\Rightarrow \tilde{F}_{a'}$ with the components $\tilde{F}_{f}b\coloneqq F(f,\mathrm{id}_{b})$ for all $b\in B$. This is natural because for $g: b\to b'$ in $B$ we have $$ \tilde{F}_{f}b' \circ \tilde{F}_{a} g = F(f,\mathrm{id}_{b'}) \circ F(\mathrm{id}_{a},g) =  F(f,g)  = F(\mathrm{id}_{a'},g) \circ F(f,\mathrm{id}_{b}) = \tilde{F}_{a'}g \circ \tilde{F}_{f}b.   $$
We similarly obtain functors $\tilde{G}_{a}$ and natural transformations $\tilde{G}_{f}$ defined analogously. For each $a\in A$, define the natural transformation $\tilde{\alpha}_{a}: \tilde{F}_{a}\Rightarrow \tilde{G}_{a}$ by $\tilde{\alpha}_{a}(b)\coloneqq\alpha_{(a,b)}$ for all $b\in B$. This is natural because for any $g: b\to b'$ we have $$  \tilde{\alpha}_{a}(b') \circ \tilde{F}_{a}(g) = \underbrace{ \alpha_{(a,b') }\circ F(\mathrm{id}_{a},g) = G(\mathrm{id}_{a},g) \circ \alpha_{(a,b) } }_{ \text{since }\alpha\text{ is natural} }= \tilde{G}_{a}(g) \circ \tilde{\alpha}_{a}(b) .  $$
This allows us to define the functor $\tilde{F}: A\to C^{B}$ by $\tilde{F}(a)\coloneqq \tilde{F}_{a}$, and $\tilde{F}(f)\coloneqq\tilde{F}_{f}$, for $a\in A$ and $f: a\to a'$ in $A$. This is functorial because for each $a\in A$, the natural identity on $\tilde{F}_{a}$ has $F(\mathrm{id}_{a},\mathrm{id}_{b})$ as every component ($\forall b\in B$), which is precisely the components of $\tilde{F}_{\mathrm{id}_{a}}=\tilde{F}(\mathrm{id}_{a})$, so $\tilde{F}(\mathrm{id}_{a})=\mathrm{id}_{\tilde{F}_{a}}$, i.e. $\tilde{F}$ preserves identities. Also, for $f_{1}: a\to a'$ and $f_{2}: a'\to a''$, we have $$ \forall b\in B,\quad   \tilde{F}(f_{2}f_{1})_{b} = F(f_{2}f_{1},\mathrm{id}_{b})= F(f_{2},\mathrm{id}_{b}) \circ F(f_{1},\mathrm{id}_{b}) = (\tilde{F}(f_{2}) \circ \tilde{F}(f_{1}))_{b}.   $$
Now we define the natural transformation $\tilde{\alpha}: \tilde{F}\Rightarrow \tilde{G}$ with the component $\tilde{\alpha}_{a}$ for each $a\in A$. Again, this is natural since for any $f: a\to a'$ in $A$, we have for all $b\in B$, $$   (\tilde{\alpha}_{a'}\circ \tilde{F}_{f})_{b} = \tilde{\alpha}_{a'}(b) \circ \tilde{F}_{f}(b ) = \underbrace{ \alpha_{(a',b) }F(f,\mathrm{id}_{b}) = G(f,\mathrm{id}_{b}) \alpha_{(a,b) } }_{ \text{since }\alpha\text{ is natural} }=\tilde{G}_{f}(b) \circ \tilde{\alpha}_{a}(b) = (\tilde{G}_{f}\circ \tilde{\alpha}_{a}) _{b},  $$
so $\tilde{\alpha}_{a'}\circ\tilde{F}_{f}=\tilde{G}_{f}\circ\tilde{\alpha}_{a}$, since they have the same components, hence $\tilde{\alpha}$ is natural. Therefore, define $$  \varphi_{A,B,C}F \coloneqq \tilde{F},\quad \varphi_{A,B,C}G\coloneqq \tilde{G},\quad \varphi_{A,B,C}\alpha\coloneqq \tilde{\alpha}.  $$
This is functorial, because for $\alpha: F\Rightarrow G$ and $\beta: G\Rightarrow H$ in $\mathrm{Hom}_{}(A\times B, C)$, for all $a\in A$, $b\in B$, $$  \widetilde{\beta\alpha}_{a}(b) = (\beta\alpha) _{(a,b) }= \beta_{(a,b) }\alpha_{(a,b) }=\tilde{\beta}_{a}(b) \tilde{\alpha}_{a}(b) , $$
so $\widetilde{\beta\alpha}_{a}=\tilde{\beta}_{a}\tilde{\alpha}_{a}$ for all $a\in A$, which in turn gives $\widetilde{\beta \alpha}=\tilde{\beta}\tilde{\alpha}$, since these respective pairs have the same components. Also, we can see from previous exertions that $\widetilde{\mathrm{id}_{F}}=\mathrm{id}_{\tilde{F}}$ for all $F:A\times B\to C$. Therefore we conclude the $\varphi_{A,B,C}$ is a functor.

###### Defining $\psi_{A,B,C}$ and showing functoriality



---

### Problem 2

For categories $A$, $B$, and $C$ establish the natural isomorphisms $$  (A\times B)^{C}\cong  A^{C}\times B^{C},\quad C^{A\times B}\cong (C^{B})^{A}.  $$
Compare the second isomorphism with the bijection of [[#Problem 1|exercise 1]].

##### Solution

---

### Problem 3

Use theorem 1 to show that the horizontal composition is a functor $$  (\circ ): A^{B}\times B^{C}\to A^{C}.  $$

##### Solution

---

### Problem 4

Let $G$ be a topological group with identity element $e$, while $\sigma$, $\sigma'$, $\tau$, $\tau'$, are continuous paths in $G$ starting and ending at $e$ (so if $I$ is the unit interval, $\sigma: I\to G$ is continuous with $\sigma(0)=\sigma(1)=e$). Define Define $\tau \circ\sigma$ to be the path $\sigma$ followed by the path $\tau$. Define $\tau \cdot\sigma$ to be the pointwise product of $\tau$ and $\sigma$. Prove that the interchange law holds.

##### Solution

We want to show that $(\sigma \circ\sigma')\cdot(\tau \circ\tau')=(\sigma \cdot \tau)\circ(\sigma'\cdot \tau')$. For $t\in\left[ 0, \frac{1}{2} \right]$ we know that $(\sigma \circ\sigma')(t)=\sigma(2t)$, and $(\tau \circ\tau')(t)=\tau(2t)$. And $$  [(\sigma \cdot \tau) \circ (\sigma'\cdot \tau') ](t) = (\sigma \cdot \tau) (2t) = \sigma(2t) \tau(2t) .     $$
Therefore the law holds for $t\leq \frac{1}{2}$. Similarly it does for $t\geq \frac{1}{2}$.

---

### Problem 5

(Hilton-Eckmann) Let $S$ be a set with two binary operations $(\cdot),(\circ): S\times S\to S$, which both have the same unit element $e$ and which satisfy the interchange identity. Prove that $\cdot$ and $\circ$ are equal, and that each is commutative.

##### Solution

Since for all $x,y,x',y'\in S$, we have $(x\cdot y)\circ(x'\cdot y')=(x\circ x')\cdot(y\circ y')$, note that taking $x'=y=e$ we see that $$  x\circ y' = (x\cdot e) \circ (e\cdot y') = (x\circ e) \cdot(e\circ y') = x\cdot y',\quad \forall x,y'\in S.  $$
So these operations are indeed equal, and also for all $x,y\in S$, $$  x\circ y = (e\circ x)\circ (y\circ e) = (e\circ y) \circ (x\circ e) = y\circ x,   $$
so this operation is commutative.

---

### Problem 6

Combine exercises [[#Problem 4|4]] and [[#Problem 5|5]] to prove that the funcdmental group of a topological group is Abelian.

##### Solution

For the fundamental group we choose the base point to be the identity $e\in X$. Then the operations of loop concatenation and pointwise multiplication are two operations on the loops in $X$ based at $e$, and they satisfy the interchange law, so both are the same operation, and is Abelian. In particular, since concatenation is the operation of the fundamental group, the fundamental group of a topological group is Abelian.

---

### Problem 7

If $T:A\to D$ is a functor, show that its arrow functions $T_{a,b}: \mathrm{Hom}_{A}(a,b)\to \mathrm{Hom}_{D}(Ta,Tb)$ define a natural transformation between functors $A^{\mathrm{op}}\times A\to \mathbf{Set}$.

##### Solution

The functors $A^{\mathrm{op}}\times A\to \mathbf{Set}$ that we consider are $\mathrm{Hom}_{A}(-, -)$ and $\mathrm{Hom}_{D}(T-, T-)$. We want to show that given any $(f^{\mathrm{op}}\times g):(a,b)\to(a',b')$, the following diagram commutes
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

{\mathrm{Hom}_A (a,b)}
	\arrow[r,"{\mathrm{Hom}_A(f,g)}"]
	\arrow[d,"{T_{a,b}}"']
& {\mathrm{Hom}_A (a',b')}
	\arrow[d,"{T_{a',b'}}"]
\\ 

{\mathrm{Hom}_D (Ta, Tb)}
	\arrow[r,"{\mathrm{Hom}_D (Tf,Tg)}"']
& {\mathrm{Hom}_D (Ta',Tb')}

\end{tikzcd} 

\end{document}
```


---

### Problem 8

For the identity functor $I_{C}$ of any category, the natural transformations $\alpha:I_{C}\to I_{C}$ form a commutative monoid. Find this monoid in the cases $C$ is $\mathbf{Grp}$, $\mathbf{Ab}$, and $\mathbf{Set}$.

##### Solution

