---
aliases:
  - Natural transformations
---

### Problem 1

Let $S$ be a fixed set, and $X^S$ the set of all functions $h : S \to X$. Show that $X \mapsto X^S$ is the object function of a functor $\text{Set} \to \text{Set}$, and that evaluation $e_X : X^S \times S \to X$, defined by $e(h, s) = h(s)$, the value of the function $h$ at $s \in S$, is a natural transformation.

##### Solution

Taking it all in terms of $\mathrm{Hom}$-sets, we know that $\mathrm{Hom}(S,-):\mathrm{Set}\to \mathrm{Set}$ is indeed a functor, and has the object mapping $X\mapsto X^{S}=\mathrm{Hom}(S,X)$. Therefore $\mathrm{Hom}(S,-)\times S$ is a functor as well. Now since the following square commutes:
```tikz
  \usepackage{tikz-cd} 
 \usepackage{amsmath}
\begin{document}
  
 \begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

\mathrm{Hom}(S,X)\times S
	\arrow[r,"f^S\times \mathrm{id}_{S}"]
	\arrow[d,"e_{X}"']
		&  \mathrm{Hom}(S,Y)\times S
			\arrow[d,"e_{Y}"]
		\\ 
 X
	\arrow[r,"f"']
		& Y 

\end{tikzcd} 

\end{document}
```
$$  e_{Y}(fx,s) = f(x(s)) = f\circ e_{X}(x,s),\; \forall s\in S,x:S\to X.  $$
This shows that the evaluation $e$ is a natural transformation $\mathrm{Hom}(S,-)\times S\Rightarrow \mathrm{id}$.

---

### Problem 2

If $H$ is a fixed group, show that $G \mapsto H \times G$ defines a functor $H \times - : \text{Grp} \to \text{Grp}$, and that each morphism $f : H \to K$ of groups defines a natural transformation $H \times - \to K \times -$.

##### Solution

Let $\varphi:G\to G'$ be a homomorphism. Then there is $\mathrm{id}_{H}\times\varphi:H\times G\to H\times G'$. Composing them we see that $(\mathrm{id}_{H}\times \psi)(\mathrm{id}_{H}\times\varphi)=\mathrm{id}_{H}\times(\psi\varphi)$. Therefore the product is functorial, and covariant in both entries too.
Further, given a homomorphism $f:H\to K$, for every homomorphism $\varphi:G\to G'$, the following diagram commutes with $f\times\varphi$: 
```tikz
  \usepackage{tikz-cd} 
 \usepackage{amsmath}
\begin{document}
  
 \begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

H\times G
	\arrow[r,"\mathrm{id}_H\times\varphi"]
	\arrow[d,"f_{G}=f\times\mathrm{id}_{G}"']
		& H\times G' 
			\arrow[d,"f_{G'}=f\times\mathrm{id}_{G'}"]
		\\ 
 K\times G
	\arrow[r,"\mathrm{id}_K\times\varphi"']
		& K\times G'

\end{tikzcd} 

\end{document}
```
Therefore any $f:H\to K$ defined a natural transformation $H\times-\to K\times-$.

---

### Problem 3

If $B$ and $C$ are groups (regarded as categories with one object each) and $S, T : B \to C$ are functors (homomorphisms of groups), show that there is a natural transformation $S \to T$ if and only if $S$ and $T$ are conjugate; i.e., if and only if there is an element $h \in C$ with $Tg = h(Sg)h^{-1}$ for all $g \in B$.

##### Solution

Given a group element $g:B\to B$ and homomorphism functors $S,T:B\to C$, suppose there is some natural transformation $\alpha:S\Rightarrow T$. Then the following square commutes:
```tikz
  \usepackage{tikz-cd} 
 \usepackage{amsmath}
\begin{document}
  
 \begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

C
	\arrow[r,"Sg"]
	\arrow[d,"\alpha"']
		& C 
			\arrow[d,"\alpha"]
		\\ 
 C
	\arrow[r,"Tg"']
		& C

\end{tikzcd} 

\end{document}
```
 Therefore $\alpha$ has to be an "element" $\alpha:C\to C$ of the group $C$, such that for all $g\in G$, $\alpha (Sg)=(Tg)\alpha$. This shows the required property.

---

### Problem 4

For functors $S, T : C \to P$ where $C$ is a category and $P$ a preorder, show that there is a natural transformation $S \to T$ (which is then unique) if and only if $Sc \leq Tc$ for every object $c \in C$.

##### Solution

Suppose there is a natural transformation $\alpha:S\to T$ with $S,T:C\to P$ with a preorder $P$. Then for each object $c\in C$ there is $\alpha_{c}:Sc\to Tc$, hence $Sc\leq Tc$ for all $c\in C$. Moreover, since $P$ is a preorder, for each $c\in C$ there can be at most one such map $\alpha_{c}:Sc\to Tc$, so $\alpha$ is unique as well.

---

### Problem 5

Show that every natural transformation $\tau : S \to T$ defines a function (also called $\tau$) which sends each arrow $f : c \to c'$ of $C$ to an arrow $\tau f : Sc \to Tc'$ of $B$ in such a way that $$Tg \circ \tau f = \tau(gf) = \tau g \circ Sf$$ for each composable pair $\langle g, f \rangle$. Conversely, show that every such function $\tau$ comes from a unique natural transformation with $\tau_c = \tau(1_c)$. (This gives an “arrows only” description of a natural transformation.)

##### Solution

```tikz
  \usepackage{tikz-cd} 
 \usepackage{amsmath}
\begin{document}
  
 \begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

         & Sa
			\arrow[r,"Sf"]
			\arrow[d,"\tau f"']
			\arrow[dl,"\tau_a"']
			\arrow[dr,"\tau (gf)"']
			\arrow[rr, bend left, "S(gf)"]
		& Sb
			\arrow[d,"\tau g"]
			\arrow[r,"Sg"]
		& Sc
			\arrow[dl,"\tau_c"]
		\\ 
Ta
	\arrow[r,"Tf"']
	\arrow[rr,bend right, "T(gf)"']
		& Tb
			\arrow[r,"Tg"']
		& Tc
		&

\end{tikzcd} 

\end{document}
```

For $S,T:B\to C$ and natural transformation $\tau:S\to T$, we know that for all $c,c'\in C$ and $f:c\to c'$, $\tau_{c'}\circ Sf=Tf\circ\tau_{c}$. We define this to be the morphism $\tau f$. Then we see that for $f:a\to b$ and $g: b\to c$, $$  Tg\circ \tau f = Tg\circ Tf\circ \tau _{a}=  T(gf)\circ \tau_{a} = \tau(gf) = \tau_{c}\circ S(gf)=\tau_{c}\circ Sg\circ Sf= \tau g\circ Sf.  $$
Now suppose we have such a function $\tau$ on the morphisms of $C$. Then $\tau$ can be seen as a natural transformation, with the components being $\tau_{c}\coloneqq \tau(\mathrm{id}_{c})$. The naturality condition is satisfied because for any morphism $f:c\to c'$, we can write $f= \mathrm{id}_{c'}\circ f=f \circ\mathrm{id}_{c}$. Then $$  Tf\circ \tau_{c} = Tf\circ \tau(\mathrm{id}_{c})=\tau (f \mathrm{id}_{c})=\tau(\mathrm{id}_{c'}f) = \tau(\mathrm{id}_{c'})\circ Sf = \tau_{c'}Sf.  $$

---

### Problem 6

Let $F$ be a field. Show that the category of all finite-dimensional vector spaces over $F$ (with morphisms all linear transformations) is equivalent to the category $\text{Matr}_F$.

##### Solution

Denote the category of finite-dimensional vector spaces over $F$ by $\mathrm{fdVect}_{F}$. For every $V\in \mathrm{fdVect}_{F}$, choose an ordered basis $\mathcal{B}_{V}$ such that for all $n\geq 0$, $\mathcal{B}_{F^{n}}$ is the canonical basis. Now define the following functors $$  \mathrm{dim}: \mathrm{fdVect}_{F}\to \mathrm{Matr}_{F}\quad \text{and}\quad \mathrm{list}: \mathrm{Matr}_{F}\to \mathrm{fdVect}_{F}  $$
as follows: $\mathrm{dim}(V)$ is the dimension of $V$ over $F$. For any $T: V\to W$, let $\mathrm{dim}(T)\coloneqq[T]_{\mathcal{B}}$, the matrix of $T$ with respect to the bases $\mathcal{B}_{V}$ and $\mathcal{B}_{W}$. Let $\mathrm{list}(n)\coloneqq F^{n}$, and for any matrix $M_{m\times n}$, let $\mathrm{list}(M)$ be the matrix $M$ as a linear map $M:F^{n}\to F^{m}$ with respect to the canonical basis. 

Both of these maps are functors. For any vector space $V$, the identity map $I_{V}$ has the identity matrix with respect to any basis $\mathcal{B}_{V}$. And for linear maps $S: U\to V$ and $T:V\to W$, the matrix of $TS$ with respect to $\mathcal{B}_{U}$ and $\mathcal{B}_{W}$ is the product of the matrices of $T$ and $S$ with respect to the bases $\mathcal{B}$. So $\mathrm{dim}$ is functorial. Also, the identity matrix $I_{n}$ is the identity map on $F^{n}$, and product of matrices acts as composition of maps between $F^{n}$ spaces. So $\mathrm{list}$ is functorial as well. Moreover, we have the equality of functors: $$  \mathrm{dim}\circ \mathrm{list} = \mathrm{id}_{\mathrm{Matr}_{F}}.  $$
Now we form a natural isomorphism $\alpha :\mathrm{id}_{\mathrm{fdVect}_{F}}\Rightarrow \mathrm{list}\circ\mathrm{dim}$. For any $V$ with the basis $\mathcal{B}_{V}$ and dimension $n$, let $\alpha_{V}$ be the isomorphism $V\to F^{n}$ taking $\mathcal{B}_{V}$ to $\mathcal{B}_{n}$. This is natural in $V$ since for any $T:V\to W$, we see that $\mathrm{list}\circ\mathrm{dim}(T)$ is $[T]_{\mathcal{B}}$, the matrix of $T$ with respect to the bases $\mathcal{B}_{V}$ and $\mathcal{B}_{W}$. Then $[T]_{\mathcal{B}}\circ\alpha_{V}:V\to F^{m}$ takes $v\in V$ to $[T]_{\mathcal{B}}[v]_{\mathcal{B}_{V}}$. Also, $\alpha_{W}\circ T:V\to F^{m}$ takes $v_{i}$ to $[Tv]_{\mathcal{B}_{V}}$, which is the same as $[T]_{\mathcal{B}}[v]_{\mathcal{B}_{V}}$. Therefore $$  (\mathrm{list}\circ \mathrm{dim}(T))\circ \alpha_{V}  = \alpha_{W}\circ T,  $$
```tikz
\usepackage{tikz-cd} 
\usepackage{amsmath}
\begin{document}

\begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

V
	\arrow[r,"T"]
	\arrow[d,"\alpha_{V}"']
		& W 
			\arrow[d,"\alpha_{W}"]
		\\ 
 F^{n}
	\arrow[r,"{[T]}_{\mathcal{B}}"']
		& F^{m} 

\end{tikzcd} 

\end{document}
```

and $\alpha$ is a natural transformation. Since each $\alpha_{V}$ is an isomorphism, it is a natural isomorphism, so $$  \mathrm{list}\circ \mathrm{dim}\cong \mathrm{id}_{\mathrm{fdVect}_{F}}.  $$
Therefore we have establised the equivalence of $\mathrm{fdVect}_{F}$ and $\mathrm{Matr}_{F}$ for all $F$.