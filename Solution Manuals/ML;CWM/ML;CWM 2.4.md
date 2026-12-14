---
aliases:
  - Functor Categories
---
### Problem 1

For $R$ a ring, describe $R\text{-}\mathbf{Mod}$ as a full subcategory of the functor category $\mathbf{Ab}^{R}$.

##### Solution

We interpret $R$ as a monoid with an Abelian operation $+$ on its maps with respect to which composition is bilinear. So every object in the functor category $\mathbf{Ab}^{R}$ is a functor $\mathcal{M}$ (with image $M$ of the single object) that induces (and is uniquely determined by) a monoid homomorphism $\mu: R\to \mathrm{End}_{\mathbf{Ab}} (M)$. That is, for all $r,s\in R$, $\mu_{rs}=\mu_{r}\circ\mu_{s}$ and $\mu_{1}=\mathrm{id}_{M}$ are Abelian endomorphisms of $M$, so for $m,n\in M$, we have $$\mu_{r}(m+n)=\mu_{r}(m)+\mu_{r}(n),$$
and using the multiplicative notation, (i.e. $rm$ instead of $\mu_{r}(m)$) we see that these conditions are given by $$  1m = m,\quad (rs)m = r(sm),\quad r(m+n)=rm+rn.  $$
Moreover, the arrows in $\mathbf{Ab}^{R}$ are natural transformations, say $\varphi: \mathcal{M}\Rightarrow \mathcal{N}$, (functors with images $M$ and $N$) that induce (and are uniquely determined by) Abelian homomorphisms $\varphi: M\to N$ such that for all $r\in R$, the following diagram in $\mathbf{Ab}$ commutes:
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

M
	\arrow[r,"\varphi"]
	\arrow[d,"\mathcal{M}(r)"']
& N 
	\arrow[d,"\mathcal{N}(r)"]
\\ 

M
	\arrow[r,"\varphi"']
& N

\end{tikzcd} 

\end{document}
```
That is, for any $m\in M$, (using multiplicative notation) $\varphi(rm)=r\varphi(m)$.

Any $R$-module $M$ consists of an Abelian group $M$ with a ring homomorphism (hence a monoid homomorphism) $R\to \mathrm{End}_{\mathbf{Ab}} (M)$. This uniquely determines a unique functor $\mathcal{M}\in \mathbf{Ab}^{R}$, and any $R$-module homomorphism ($R$-linear map) $\varphi:M\to N$ determines a unique natural transformation $\varphi: \mathcal{M}\Rightarrow\mathcal{N}$ between the respective functors. This unique determinacy gives us a faithful functor injecting $R\text{-}\mathbf{Mod}$ into $\mathbf{Ab}^{R}$. This functor is full as well, because if $\mathcal{M},\mathcal{N}\in \mathbf{Ab}^{R}$ are induced by $M,N\in R\text{-}\mathbf{Mod}$, then any natural transformation $\varphi:\mathcal{M}\Rightarrow \mathcal{N}$ gives us a unique $R$-linear map $\varphi:M\to N$, and this module homomorphism again induces the same natural transformation $\varphi$. Therefore $R\text{-}\mathbf{Mod}$ admits a fully faithful functor (i.e. an embedding) into $\mathbf{Ab}^{R}$, hence can be seen as a full subcategory.

---

### Problem 2

Describe $B^{X}$ for $X$ a finite set (a finite discrete category).

##### Solution

By the description of the general product category $\prod_{i}C_{i}$ [[ML;CWM 2.3#Problem 3|here]], we see that $B^{X}$ is isomorphic to the product category $\prod_{x\in X}B$, i.e. $B^{n}$ (where $n=\lvert X \rvert$).

---

### Problem 3

Let $\mathbb{N}$ be the discrete category of natural numbers. Describe the functor category $\mathbf{Ab}^{\mathbb{N}}$ (commonly known as the category of graded Abelian groups).

##### Solution



---

### Problem 4

If $P$ and $Q$ are preorders, describe the functor category $Q^{P}$ and show that it is a preorder.

##### Solution

A functor $f: P\to Q$ between preorders is an increasing map, since if there is an arrow $a: x\to y$ in $P$ then we have an arrow $f(a):f(x)\to f(y)$ in $Q$. Moreover, for any natural transformation $\alpha: f\Rightarrow g$ between such functors, we see that for any $p\in P$, there is a uniqe arrow $\alpha_{p}: f(p)\to g(p)$ in $Q$, so necessarily $f(p)\leq g(p)$ for all $p\in P$, and this arrow is unique. So we can say that between any two such functors $f$ and $g$ there is an arrow (natural transformation) if and only if $f$ *dominates* $g$, $f\preceq g$. So indeed the category $Q^{P}$ is also a preorder of increasing maps $P\to Q$ ordered by dominance.

---

### Problem 5

If $\mathbf{Fin}$ is the category of all finite sets and $G$ is a finite group, describe $\mathbf{Fin}^{G}$ (the catgory of all permutation representations of $G$).

##### Solution

Since $\mathbf{Fin}$ is a full subcategory of $\mathbf{Set}$, the functor category $\mathbf{Fin}^{G}$ is a full subcategory of $\mathbf{Set}^{G}$, which is the category of $G$-sets. Therefore the category at hand consists of actions of $G$ on finite sets (each object functor inducing a homomorphism $\varphi :G\to \mathrm{Aut} (X)$ if the image is $X$), and the arrows are $G$-equivariant functions of sets.

---

### Problem 6

Let $M$ be the infinite cyclic monoid (elements $1,m,m^{2},\dots$). In the functor categories $(\mathbf{Matr}_{K})^{\mathbf{2}}$ and $(\mathbf{Matr}_{K})^{M}$, show that the objects are matrices and isomorphic objects are exactly equivalent and similar matrices, respectively, in the usual sense of linear algebra.

##### Solution

The functor category $\mathbf{Matr}_{K}^{\mathbf{2}}$ is just the arrow category of $\mathbf{Matr}_{K}$. The objects are matrices $M_{m\times n}$ with $m,n\geq 0$ and an arrow $\alpha:A_{m\times n}\to B_{m'\times n'}$ is a pair of $(\alpha_{n'\times n},\alpha_{m'\times m})$ of matrices such that $$  \alpha_{m'\times m}A_{m\times n}= B_{m'\times n'}\alpha_{n'\times n}.  $$
If $A$ and $B$ are isomorphic, then there has to be maps $(\beta_{n\times n'},\beta_{m\times m'})$ such that $\alpha \beta=I$ with appropriate sizes, i.e. the $\alpha$ matrices are invertible, so we get $A=\alpha_{1}^{-1}B \alpha_{2}$, so $A$ and $B$ are *equivalent* matrices. Similarly for any two equivalent matrices we can form these $\alpha$ matrices such that they are isomorphic in $\mathbf{Matr}_{K}^{\mathbf{2}}$.

Since $M$ is a monoid $(\omega,+)$, the category $\mathbf{Matr}_{K}^{M}$ is the category of actions of $M$, hence objects are monoid homomorphisms $\varphi:M\to \mathrm{End}_{\mathbf{Matr}_{K}} (n)=\mathcal{M}_{n}(K)$. The arrows $\alpha: \varphi \to \psi$ in this category are natural transformations, matrices $\alpha_{m\times n}$ (where images of $\varphi$ and $\psi$ are $m$ and $n$) such that $\alpha\varphi(k)=\psi(k)\alpha$.

Since $M$ is cyclic, and generated by $1$, this homomorphism $\varphi$ is entirely determined by the matrix $\varphi(1)$. For an arrow $\alpha: \varphi \to \psi$ if $A=\varphi(1)$ and $B=\psi(1)$, the naturality condition is reduced to $$  \alpha A^{k}=B^{k}\alpha,\quad \forall k\in\omega.  $$
If this holds for $k=1$, i.e. $\alpha A=B\alpha$ then by induction it holds for all $k\in\omega$. Therefore the objects of $\mathbf{Matr}_{K}^{M}$ can be regarded as matrices, and any arrow $\alpha: A\to B$ is a matrix such that $\alpha A=B\alpha$. If $A\cong B$ in this category then we clearly see that $A$ and $B$ are *similar* matrices.

---

### Problem 7

Given categories $B$, $C$, and the functor category $B^{\mathbf{2}}$, show that each functor $H: C\to B^{\mathbf{2}}$ determines two functors $S,T: C\to B$ and a natural transformation $\tau: S\Rightarrow T$ and show that this assignment $H\mapsto(S,T,\tau)$ is a bijection.

##### Solution

The objects of $B^{\mathbf{2}}$ are $f:b\to b'$, arrows in $B$ and an arrow $\alpha: f\to g$ is a pair of arrows $(\alpha_{1},\alpha_{2})$ in $B$ such that $\alpha_{2}f=g\alpha_{1}$. Consider any functor $H: C\to B^{\mathbf{2}}$. We have an object mapping $H:c\mapsto f$, and for any $x: c\to c'$ in $C$, we have $Hx: Hc\to Hc'$ being a pair of two arrows $(y_{1},y_{2})$. 
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

\mathrm{dom}(Hc)
	\arrow[r,"Hc"]
	\arrow[d,"(Hx)_1"']
& \mathrm{cod}(Hc)
	\arrow[d,"(Hx)_2"]
\\ 

\mathrm{dom}(Hc')
	\arrow[r,"Hc'"']
& \mathrm{cod}(Hc')

\end{tikzcd} 

\end{document}
```
Consider the functors $\mathrm{dom}(H-)$ and $\mathrm{cod}(H-)$ from $C$ to $B$, and the natural transformation $H$ between them. Then we see that for $x: c\to c'$ and $y:c'\to c''$. the square below commutes, so both of these functors are indeed functorial, and for any $x:c\to c'$. the square above commutes, so $H$ can be regarded as a natural transformation $H: \mathrm{dom}(H-)\Rightarrow \mathrm{cod}(H-)$.
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

\mathrm{dom}(Hc)
	\arrow[r,"Hc"]
	\arrow[d,"(Hx)_1"']
& \mathrm{cod}(Hc)
	\arrow[d,"(Hx)_2"]
\\ 

\mathrm{dom}(Hc')
	\arrow[r,"Hc'"]
	\arrow[d,"(Hy)_1"']
& \mathrm{cod}(Hc')
	\arrow[d,"(Hy)_2"]
\\ 

\mathrm{dom}(Hc'')
	\arrow[r,"Hc''"']
& \mathrm{cod}(Hc'')

\end{tikzcd} 

\end{document}
```
Moreover, for given any triplet $(S,T,\tau)$ of functors $S,T: C\to B$ and natural transforamtion $\tau: S\Rightarrow T$, we can form the functor $H:C \to B^{\mathbf{2}}$ such that for any object $c$ in $C$, we have $Hc\coloneqq \tau_{c}$ and for any arrow $f: c\to c'$ in $C$, we have $Hf\coloneqq(Sf,Tf)$. This defines a functor $H:C\to B^{\mathbf{2}}$ since $S,T$ are functorial and $\tau$ is natural, so all required diagrams commute:
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

Sc
	\arrow[r,"\tau_c"]
	\arrow[d,"Sf"']
& Tc
	\arrow[d,"Tf"]
\\ 

Sc'
	\arrow[r,"\tau_{c'}"]
	\arrow[d,"Sg"']
& Tc'
	\arrow[d,"Tg"]
\\ 

Sc''
	\arrow[r,"\tau_{c''}"']
& Tc''

\end{tikzcd} 

\end{document}
```
 It can be easily seen that these mappings $H\mapsto(\mathrm{dom}(H-),\mathrm{cod}(H-),H)$ and $(S,T,\tau)\mapsto H$ are inverses of each other, hence bijections.

---

### Problem 8

Relate the functor $H$ in the [[#Problem 7|last exercise]] to the functor $F$ of sec. 3 eqn. 6.

##### Solution

Every natural transformation $\tau: S\Rightarrow T$ between $S,T: C\to B$ uniquely determines both a functor $H: C\to B^{\mathbf{2}}$ and a functor $F: C\times \mathbf{2}\to B$. In fact this correspondence is not only a bijection, but an isomorphism of categories $$  (B^{\mathbf{2}})^{C}\cong B^{C\times 2}\cong (B^{C})^{\mathbf{2}} . $$
#d 

---