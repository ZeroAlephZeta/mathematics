---
aliases:
  - Chapter 2
---
## Section 2.1. Motivating example: The sheaf of smooth functions

### Exercise 2.1.A

Show that $\mathfrak{m}_{p}$ is the only maximal ideal of $\mathscr{O}_{p}$.

*Here $\mathfrak{m}_{p}$ is the ideal of functions in $\mathscr{O}_{p}$ vanishing at $p$.*

##### Solution

We show that the complement $\mathscr{O}_{p}\setminus \mathfrak{m}_{p}$ is the group of units of $\mathscr{O}_{p}$. Indeed if a function $f$ does not vanish at $p$ then there is a function $g$ such that $f(p)g(p)=1$. This is primarily because we can find a neighbourhood of $p$ on which $f$ does not vanish at all, i.e. is nonzero everywhere, and we can take the reciprocal of $f$ there.

---

### Exercise 2.1.B. 

*For those with differential geometric background*

Show that $\mathfrak{m}_{p} /\mathfrak{m}_{p}^{2}$ is the cotangent space at $p$ of whatever manifold we are taking the sheaf on.

##### Solution

---

## Section 2.2. Definition of sheaf and presheaf

### Exercise 2.2.A. 

*For category-lovers*

Given any topological space $X$, we have a “category of open sets” (Example 1.1.9), where the objects are the open sets and the morphisms are inclusions. Verify that the data of a presheaf is precisely the data of a contravariant functor from the category of open sets of $X$ to the category of sets.

##### Solution

Let $\mathcal{T}$ be the category of open sets of the space $X$. We interpret the morphisms as the inclusion maps of open sets.

Let $\mathscr{F}$ be a presheaf on $X$. Then for each $U\in \mathcal{T}$, i.e. $U\subseteq X$ open we have a set $\mathscr{F}(U)$, and for each inclusion $U\hookrightarrow V$ in $\mathcal{T}$, we have $\mathrm{res}_{V,U}:\mathscr{F}(V)\to \mathscr{F}(U)$, the restriction map. The data of the properties these data have to satisfy tell us that the identity $\mathrm{id}_{U}:U\hookrightarrow U$ gives us the identity restriction, i.e. $\mathrm{res}_{U,U}=\mathrm{id}_{\mathscr{F}(U)}$, and that the composition of two inclusions is sent to the composition of the restrictions. So we obtain a (contravariant) functor $\mathscr{F}: \mathcal{T}^{\mathrm{op}}\to \mathsf{Set}$ such that $U$ is sent to $\mathscr{F}(U)$ and inclusions $U\hookrightarrow V$ are sent to restrictions $\mathrm{res}_{V,U}$.

Now given any functor $F:\mathcal{T}^{\mathrm{op}}\to \mathsf{Set}$, for each open set $U$ we obtain a set $F(U)$ and for each inclusion $U\hookrightarrow V$ we obtain a surjection $F_{V,U}:F(V)\to F(U)$, such that the identity inclusion gives the identity and composition of inclusions gives us the composition of the surjections. This gives us a presheaf on $X$ if we take the restriction maps $\mathrm{res}_{V,U}$ to be these surjections $F_{V,U}$.

---

### Exercise 2.2.B. 

*Unimportant*

he following are presheaves on $\mathbb{C}$ (with the classical topology), but not sheaves:
1. bounded functions,
2. holomorphic functions admitting a holomorphic square root.

##### Solution

#d

---

### Exercise 2.2.C

The identity and gluability axioms may be interpreted as saying that $\mathscr{F}\left( \bigcup_{i}U_{i} \right)$ is a certain limit. What is that limit?

##### Solution

A $\mathcal{C}$-valued presheaf on $(X,\mathcal{T})$ is a functor $\mathscr{F}: \mathcal{T}^{\mathrm{op}}\to \mathcal{C}$. We claim that $\mathscr{F}$ is a sheaf if and only if it preserves *filtered limits*.

Notice that if we have an indexing set $I$ and open sets $\left\{ U_{i} \right\}_{i\in I}$ with $U=\bigcup U_{i}$, then we can form the following #d

https://math.stackexchange.com/q/3268691/1607483

----

### Exercise 2.2.D

1. Verify that the examples of §2.1 are indeed sheaves (of smooth functions, or continuous functions, or real-analytic functions, or plain real-valued functions, on a manifold or $\mathbb{R}^{n}$).
2. Show that real-valued continuous functions on (open sets of) a topological space $X$ form a sheaf.

##### Solution

1. Let $X$ be the manifold and let $\mathscr{F}:\mathcal{T}_{X}\to \mathsf{Set}$ be the corresponding functor that we want to prove is a sheaf. If $f\in \mathscr{F}(U)$ then restricting $f$ to $U$ gives $f$. If we restrict $f$ twice then the result is the same as restricting to the smallest of the three open sets at hand. If we have an open cover $\left\{ U_{i} \right\}_{i\in I}$ of $X$, then for each point $x\in X$, say $x\in U_{i}$, and if $f_{1}|_{U_{i}}f_{2}|_{U_{i}}$ then $f_{1}(x)=f_{2}(x)$, for all $x\in X$. Therefore $f_{1}=f_{2}$ on $X$. Moreover, considering any open cover $\left\{ U_{i} \right\}_{i\in I}$ of $U$, let $x\in U_{i}$. Define $f(x)\coloneqq f_{i}(x)$. If $x\in U_{i}\cap U_{j}$, then necessarily $f_{i}(x)=f_{j}(x)$, but that is true since $f_{i}|_{U_{i}\cap U_{j}}=f_{j}|_{U_{i}\cap U_{j}}$. Therefore we have a function $f$ on $U$ itself. This holds for all functions, smooth, analytic, continuous, etc. Finally, restrictions of smooth, continuous, or analytic functions are smooth, continuous, and analytic respectively.
2. The functor $\mathcal{C}: \mathcal{T}^{\mathrm{op}}\to \mathsf{Set}$ is representable, as $\mathcal{C}=\mathrm{Hom}_{\mathsf{Top}}(-, \mathbb{R})$. Therefore it commutes with limits and is a sheaf.

---

### Exercise 2.2.E 

*Constant Sheaves*

Now let $\mathscr{F}(U)$ be the set of maps $U\to S$ that are locally constant, i.e., for any point $p$ in $U$, there is an open neighborhood of $p$ where the function is constant. Show that this is a sheaf.

##### Solution

We indeed use the "better description" that $\mathscr{F}(U)=\mathrm{Hom}_{\mathsf{Top}}(U, S)$ where $S$ carries the discrete topology. Any contravariant representable is a sheaf. Therefore this *constant sheaf* is indeed a sheaf.

To show that the "better description" is indeed the description of the same thing, we show that the locally constant functions and continuous functions to the discrete space are the same.
($\quad\Longrightarrow\quad$) If a function is locally constant, let $s\in S$. Either $s\not\in \mathrm{im}(f)$, in which case $f^{-1}\left\{ s \right\}=\emptyset$ which is open, or $f^{-1}\left\{ s \right\}$ is nonempty. For any point $x\in f^{-1}\left\{ s \right\}$, there is open $U$ such that $x\in U$ and $U\subseteq f^{-1}\left\{ s \right\}$, i.e. every $x\in f^{-1}\left\{ s \right\}$ is an interior point, i.e. $f^{-1}\left\{ s \right\}$ is open. Therefore $f:U\to S$ is continuous with $S$ having the discrete topology.
($\quad\Longleftarrow\quad$) For a continuous map $f: U\to S$, we see that for each point $x\in U$, there is a neighbourhood $f^{-1}\left\{ f(x) \right\}$ of $x$ on which $f$ is constant with value $f(x)$.

---

### Exercise 2.2.F

Suppose $Y$ is a topological space. Show that “continuous maps to $Y$” form a sheaf of sets on $X$. More precisely, to each open set $U$ of $X$, we associate the set of continuous maps of $U$ to $Y$.

##### Solution

Note that $\mathrm{Hom}_{\mathsf{Top}}(-, Y)$ is a representable contravariant functor.

---

### Exercise 2.2.G 

This is a fancier version of the [[#Exercise 2.2.F|previous exercise]].
1. *Sheaf of sections of a map.* Suppose we are given a continuous map $\mu: Y\to X$. Show that “sections of $\mu$” form a sheaf. More precisely, to each open set $U$ of $X$, associate the set of continuous maps $s: U\to Y$ such that $\mu \circ s=\mathrm{id}_{U}$. Show that this forms a sheaf.
2. Suppose that $Y$ is a topological group. Show that continuous maps to $Y$ form a sheaf of groups.

##### Solution

1. 
2. A topological group $Y$ is a group object in $\mathsf{Top}$. Therefore $\mathrm{Hom}_{\mathsf{Top}}(-, Y)$ is a group-valued functor. Since it is contravariant and representable, it is a sheaf of groups.

---

### Exercise 2.2.H 

*Pushforward Sheaf*

Suppose $\pi: X\to Y$is a continuous map, and $\mathscr{F}$ is a presheaf on $X$. Then define a presheaf $\pi_{*}\mathscr{F}$ on $Y$ by $\pi_{*}\mathscr{F}(V)=\mathscr{F}(\pi ^{-1}(V))$, where $V$ is an open subset of $Y$. Show that $\pi_{*}\mathscr{F}$ is a presheaf on $Y$, and is a sheaf if $\mathscr{F}$ is.

##### Solution

If $\pi:X\to Y$ is continuous and $\mathcal{T}_{X}$ and $\mathcal{T}_{Y}$ are the topologies (as categories), then the preimage map $\pi ^{-1}$ gives a functor $\pi ^{-1}:\mathcal{T}_{Y}\to \mathcal{T}_{X}$. Moreover, by the properties of preimages, this functor preserves limits and colimits, i.e. intersections and unions in topologies. Therefore the functor $\pi_{*}\mathscr{F}$, which is just the composed functor $\mathscr{F}\circ \pi ^{-1}$ is not just a presheaf but also a sheaf (since it preserves the same kind of colimits that $\mathscr{F}$ preserves).

---

### Exercise 2.2.I 

*Pushforward induces maps of stalks*

Suppose $\pi: X\to Y$ is a continuous map, and $\mathscr{F}$ is a sheaf of sets (or rings or $A$-modules) on $X$. If $\pi(p)=q$, describe the natural morphism of stalks $(\pi_{*}\mathscr{F})_{q}\to \mathscr{F}_{p}$.

##### Solution 1

We consider the following mapping: for each equivalence class $[s,V]\in (\pi_{*}\mathscr{F})_{q}$, we have $s\in \mathscr{F}(\pi ^{-1}(V))$. So we map $[s,V]$ to $[s,\pi ^{-1}(V)]$. This is independent of the choice of representative because if $(s_{1},V_{1})\sim(s_{2},V_{2})$, then there is $V$ such that $s_{1}|_{V}=s_{2}|_{V}$. This means $s_{1}|_{\pi ^{-1}(V)}=s_{2}|_{\pi ^{-1}(V)}$ as well, so $(s_{1},\pi ^{-1}(V_{1}))\sim(s_{2},\pi ^{-1}(V_{2}))$.

##### Solution 2

For all $V\ni q$ there is a map $\mathscr{F}(\pi ^{-1}(V))\to \mathop{\operatorname{colim}}_{U\ni p}\mathscr{F}(U)$ giving us a map $$  (\pi_{\ast}\mathscr{F} )_{q} = \mathop{\operatorname{colim}} _{V\ni q} \pi_{\ast}\mathscr{F}(V) \to \mathop{\operatorname{colim}} _{U\ni p} \mathscr{F}(U) =\mathscr{F}_{p}.   $$

---

### Exercise 2.2.J

If $(X,\mathscr{O}_{X})$ is a ringed space and $\mathscr{F}$ is an $\mathscr{O}_{X}$-module, describe how for each $p\in X$, $\mathscr{F}_{p}$ is an $\mathscr{O}_{X,p}$-module.

##### Solution

The action maps
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

{\mathcal{O}_X(U) \times \mathcal{F}(U)}
	\arrow[r]
	\arrow[d,"\mathrm{res}_{U,V}"']
& {\mathcal{F}(U)} 
	\arrow[d,"\mathrm{res}_{U,V}"]
\\ 

{\mathcal{O}_X(V)\times \mathcal{F}(V)}
	\arrow[r]
& {\mathcal{F}(V)}

\end{tikzcd} 

\end{document}
```
 
 gives a bilinear morphism of $\mathsf{Ab}$-sheaves $\mathcal{O}_{X}\times \mathscr{F}\to \mathscr{F}$. Taking colimits we obtain a bilinear map $$ \mathop{\operatorname{colim}} _{U\ni p} \mathcal{O}_{X}(U) \times \mathscr{F}(U) = \mathcal{O}_{X,p}\times \mathscr{F}_{p}\to \mathscr{F}_{p} =\mathop{\operatorname{colim}} _{U\ni p} \mathscr{F}(U) ,  $$
making $\mathscr{F}_{p}$ an $\mathcal{O}_{X,p}$-module.

---

## Section 2.3. Morphisms of presheaves and sheaves

### Exercise 2.3.A 

*Morphisms of Sheaves Induce Morhpisms of Stalks*

If $\psi: \mathscr{F}\to \mathscr{G}$ is a morphism of presheaves on $X$, and $p\in X$, describe an induced morphism of stalks $\psi_{p}: \mathscr{F}_{p}\to \mathscr{G}_{p}$.

##### Solution

Let $\mathcal{T}$ be the topology on $X$ and let $P\coloneqq{\left\{ p \right\}}^{\uparrow}$ be the open sets containing $p$. For this inclusion functor ${\left\{ p \right\}}^{\uparrow}=P\hookrightarrow\mathcal{T}$ there is a corresponding restriction functor $$\mathrm{Psh}(X)\twoheadrightarrow\mathrm{Psh}_{p}(X)\quad \text{and}\quad \mathrm{Sh}(X) \twoheadrightarrow \mathrm{Sh}_{p}(X) .$$
Note that $\mathrm{Psh}(X)$ could be $[\mathcal{T}^{\mathrm{op}},\mathcal{C}]$ for any appropriate category $\mathcal{C}$, and similarly, $\mathrm{Sh}(X)$ is just a full subcategory of $\mathrm{Psh}(X)$. Moreover, $\mathrm{Psh}_{p}(X)$ is just $[P^{\mathrm{op}},\mathcal{C}]$. The image of $\mathrm{Sh}(X)$ under the restriction functor is precisely $\mathrm{Sh}_{p}(X)$. Therefore the colimit functor $\mathrm{colim}_{P}: \mathrm{Psh}_{p}(X)\to \mathcal{C}$ also restricts to $\mathrm{colim}_{P}:\mathrm{Sh}_{p}(X)\to \mathcal{C}$.

If $\mathscr{F},\mathscr{G}\in \mathrm{Psh}(X)$, then $\mathscr{F}_{p}=\varinjlim \mathscr{F}|_{P}$ and $\mathscr{G}_{p}=\varinjlim\mathscr{G}|_{P}$. Any morphism $\phi: \mathscr{F}\to \mathscr{G}$ therefore gives a map $\psi_{p}: \mathscr{F}_{p}\to \mathscr{G}_{p}$. $$  [\mathcal{T}^{\mathrm{op}},\mathcal{C}] \stackrel{\mathrm{res}}{\longrightarrow} \mathrm{Psh}_{p}(X) \stackrel{\varinjlim }{\longrightarrow} \mathcal{C}.  $$

---

### Exercise 2.3.B

Suppose $\pi: X\to Y$ is a continuous map of topological spaces. Show that pushforward gives a functor $\pi_{*}: \mathsf{Set}_{X}\to \mathsf{Set}_{Y}$. Here $\mathsf{Set}$ can be replaced by other categories.

##### Solution

Follows from [[#Exercise 2.2.H|this solution]].

---

### Exercise 2.3.C 

*Important: Sheaf $\mathcal{Hom}$*

Suppose $\mathscr{F}$ and $\mathscr{G}$ are two sheaves of sets on $X$. (In fact, it will suffice that $\mathscr{F}$ is a presheaf.) Let $\mathcal{Hom}(\mathscr{F},\mathscr{G})$ be the collection of data $$  \mathcal{Hom}(\mathscr{F},\mathscr{G}) (U) \coloneqq \mathrm{Hom}_{\mathrm{Sh}(U) }(\mathscr{F}|_{U}, \mathscr{G}|_{U}) .  $$
Show that this is a sheaf of sets on $X$. This sheaf is called "sheaf $\mathcal{Hom}$". It will be clear from your construction that, like $\mathrm{Hom}$, $\mathcal{Hom}$ is a contravariant functor in its first argument and a covariant functor in its second argument.

##### Solution

Note that for $W\subseteq U$ and $\mathscr{F}$ on $X$, we have $\mathscr{F}|_{U}(W)=\mathscr{F}(W)$. For $V\subseteq U$, define the restriction $\mathrm{Hom}(\mathscr{F}|_{U}, \mathscr{G}|_{U})\to\mathrm{Hom}(\mathscr{F}|_{V}, \mathscr{G}|_{V})$ by $$  \phi \mapsto \phi^{V}\coloneqq \left\{ \phi_{W} \mid W\subseteq V \right\}.  $$
This essentially chooses a subfamily from the family $\phi=\left\{ \phi_{W}\mid W\subseteq U \right\}$. This shows that the restrictions commute appropriately, making $\mathcal{Hom}(\mathscr{F},\mathscr{G})$ a presheaf on $X$.

Given any cover $\left\{ U_{i} \right\}_{i\in I}$ of $X$ and $\alpha,\beta\in \mathcal{H}om(\mathscr{F},\mathscr{G})(X)=\mathrm{Hom}(\mathscr{F}, \mathscr{G})$ such that $\operatorname{res}_{U_{i}}\alpha=\operatorname{res}_{U_{i}}\beta$ for all $i\in I$. Looking at the components we see that $\alpha_{V}=\beta_{V}$ for all $V\subseteq U_{i}$ and $i\in I$. Let $V\subseteq X$ be open. Then $$\alpha_{V\cap U_{i}}=\beta_{V\cap U_{i}}:\mathscr{F}(V\cap U_{i})\to \mathscr{G}(V\cap U_{i})$$
for all $i\in I$. Composing these maps with the restriction maps we see obtain two equal families of maps $$   \begin{rcases}  \hat{\alpha}_{i} \coloneqq \alpha_{V\cap U_{i}}\circ \operatorname{res} _{V,V\cap U_{i}}  \\
\hat{\beta}_{i}\coloneqq \beta_{V\cap U_{i}}\circ \operatorname{res}_{V,V\cap U_{i}}   \end{rcases} : \mathscr{F}(V) \to \mathscr{G}(V\cap U_{i}), \quad \forall i\in I  $$
and since $\mathscr{G}$ is a sheaf, this gives us a unique map $\gamma:\mathscr{F}(V)\to \mathscr{G}(V)$ such that $\operatorname{res}_{V,V\cap U_{i}}\circ\gamma=\hat{\alpha}_{i}=\hat{\beta}_{i}$. Now, we know that both $\alpha_{V}$ and $\beta_{V}$ are maps that satisfy this condition. Therefore $\alpha_{V}=\beta_{V}$ for all $V\in \mathcal{T}_{X}$. Therefore $\alpha=\beta$.

Now suppose we have $\alpha^{i}\in \mathcal{H}om(\mathscr{F},\mathscr{G})(U_{i})$ such that $\alpha^{i}\vert_{U_{i}\cap U_{j}}=\alpha^{j}\vert_{U_{i}\cap U_{j}}$, whence the morphisms are given by families $\left\{ \alpha^{i}_{W} \right\}_{W\subseteq U_{i}}$, we see that $\alpha^{i}_{V}=\alpha^{j}_{V}$ for all $V\subseteq U_{i}\cap U_{j}$. Then we obtain a family of maps $$\left\{ \alpha^{i}_{V\cap U_{i}}\cap \operatorname{res}_{V,V\cap U_{i}} : \mathscr{F}(V)\to \mathscr{G}(V\cap U_{i}) \right\}_{i\in I}$$
which, since $\mathscr{G}$ is a sheaf, uniquely gives us a map $\alpha_{V}:\mathscr{F}(V)\to \mathscr{G}(V)$ such that $\operatorname{res}_{V,V\cap U_{i}}\circ\alpha_{V}=\alpha^{i}_{V,V\cap U_{i}}\circ\operatorname{res}_{V,V\cap U_{i}}$. Therefore we obtain a morphism $\alpha: \mathscr{F}\Rightarrow \mathscr{G}$ i.e. $\alpha\in \mathrm{Hom}(\mathscr{F}, \mathscr{G})$. Moreover, by the sheaf condition on $\mathscr{G}$ we see that this $\alpha$ is unique.

---

### Exercise 2.3.D 

*Unimportant: Reality Check*

1. If $\mathscr{F}$ is a sheaf of sets on $X$, then show that $\mathcal{Hom}(\underline{1},\mathscr{F})\cong\mathscr{F}$, where $\underline{1}$ is the constant sheaf with values in the one-element set $1$.
2. If $\mathscr{F}$ is a sheaf of Abelian groups on $X$, then show that $\mathcal{Hom}_{\mathsf{Ab}_{X}}(\underline{\mathbb{Z}}, \mathscr{F})\cong\mathscr{F}$.
3. If $\mathscr{F}$ is an $\mathscr{O}_{X}$-module, then show that $\mathcal{Hom}_{\mathscr{O}_{X}}(\mathscr{O}_{X}, \mathscr{F})\cong\mathscr{F}$.

##### Solution

1. We want to show that $\mathrm{Hom}_{}(\underline{1}|_{U}, \mathscr{F}|_{U})\cong\mathscr{F}(U)$, naturally in $U$. Natural transformations from $\underline{1}|_{U}$ boil down to families of maps $1\to \mathscr{F}(W)$ for each $W\subseteq U$. Paired with the naturality condition, we see that a map $1\to \mathscr{F}(W)$ is determined by a map $1\to \mathscr{F}(U)$ and the restriction $\mathscr{F}(U)\to \mathscr{F}(W)$. Therefore these natural transformations directly correspond to elements of $\mathscr{F}(U)$. Explicitly, this bijection is given by $\alpha \mapsto \alpha_{U}(\ast)$ where $1=\left\{ \ast \right\}$.
   We obtain naturality by noticing that one side of the equation is $\mathrm{res}_{U,V}(\alpha_{U}(\ast))$ while the other side is $\alpha_{V}^{V}(\ast)$. These are in fact equal: $$  \alpha_{V}^{V}(\ast) = \alpha_{V}(\ast) = \mathrm{res}_{U,V}(\alpha_{U}(\ast) ) .   $$
2. Again, natural transformations from $\underline{\mathbb{Z}}$ are uniquely determined by maps $\mathbb{Z}\to \mathscr{F}(W)$ for each $W\subseteq U$, and these maps are also determined by the maps $\mathbb{Z}\to \mathscr{F}(U)$ and the corresponding restrictions. And $\mathrm{Hom}_{\mathsf{Ab}}(\mathbb{Z}, G)\cong G$. Again, the isomorphism is given by $\alpha \mapsto\alpha_{U}(1)$.
   We obtain naturality by noticing that $$  \alpha_{V}^{V}(1) =\alpha_{V}(1) =\mathrm{res}_{U,V}(\alpha_{U}(1) ) .  $$
3. We show that $\mathrm{Hom}_{\mathcal{O}_{U}}(\mathcal{O}_{U}, \mathscr{F}\vert_{U})\cong\mathscr{F}\vert_{U}$ naturally in $U$. Any $\mathcal{O}_{U}$-linear morphism $\alpha: \mathcal{O}_{U}\Rightarrow \mathscr{F}\vert_{U}$ is a family $\left\{ \alpha_{V}\in \mathrm{Hom}_{\mathcal{O}_{U}(V)}(\mathcal{O}_{U}(V), \mathscr{F}\vert_{U}(V)) \right\}_{V\in \mathcal{T}_{U}}$ since $\mathcal{O}_{U}(V)=\mathcal{O}_{X}(V)$ and $\mathscr{F}\vert_{U}(V)=\mathscr{F}(V)$, we see that $\alpha$ is a family $\left\{ \alpha_{V} \in \mathrm{Hom}_{\mathcal{O}_{X}(V)}(\mathcal{O}_{X}(V), \mathscr{F}(V))  \right\}_{V\in \mathcal{T}_{U}}$ and such a family is the bijective image a family $\left\{ \hat{\alpha}_{V}\in \mathscr{F}(V) \right\}_{V\in \mathcal{T}_{U}}$ such that $\hat{\alpha}_{U}\mapsto \hat{\alpha}_{V}$ under the restriction $V\hookrightarrow U$. Therefore such a family is uniquely determined by one $\hat{\alpha}_{U}\in \mathscr{F}(U)$. Therefore the $\mathcal{O}_{U}$-linear morphisms $\mathcal{O}_{U}\Rightarrow \mathscr{F}\vert_{U}$ uniquely correspond to elements in $\mathscr{F}(U)$ under the map $$  \begin{cases}  \mathrm{Hom}_{\mathcal{O}_{U}}(\mathcal{O}_{U}, \mathscr{F}\vert_{U} ) \to \mathscr{F}(U) \\ \alpha \mapsto \alpha_{U}(1)   \end{cases}  $$
   which is injective since $\alpha_{U}(1)=0$ implies $\alpha_{U}: \mathcal{O}_{X}(U)\to \mathscr{F}(U)$ is the zero map which is unique. Moreover, it is surjective since for any $x\in \mathscr{F}(U)$ we can define $\overline{x}: \mathcal{O}_{U}\Rightarrow \mathscr{F}\vert_{U}$ by $\overline{x}_{V}: r \mapsto \operatorname{res}_{U,V}(x)r$. Therefore we see that $\mathrm{Hom}_{\mathcal{O}_{U}}(\mathcal{O}_{U}, \mathscr{F}\vert_{U})\cong\mathscr{F}(U)$. To show naturality, we just chase $\alpha\in \mathrm{Hom}_{\mathcal{O}_{U}}(\mathcal{O}_{U}, \mathscr{F}\vert_{U})$ along the following diagram:
   ```tikz
   \usepackage{tikz-cd}
   \usepackage{amsmath}
   \usepackage{amsfonts}
   \begin{document}
     
   \begin{tikzcd}[scale=1,transform shape,column sep=6em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]
   
   \mathrm{Hom}_{\mathcal{O}_{U}}(\mathcal{O}_{U}, \mathcal{F}\vert_{U})
	\arrow[r,"\operatorname{res}_{U,V}"]
	\arrow[d,"\sim"']
   & \mathrm{Hom}_{\mathcal{O}_{V}}(\mathcal{O}_{V}, \mathcal{F}\vert_{V})
	\arrow[d,"\sim"]
   \\ 
   
   \mathcal{F}(U)
	\arrow[r,"\operatorname{res}_{U,V}"']
   & \mathcal{F}(V)
   
   \end{tikzcd} 
   
   \end{document}
   ```
    The image of $\alpha$ long top-right is $\operatorname{res}_{U,V}(\alpha)_{V}(1)=\alpha_{V}(1)$ since $\operatorname{res}_{U,V}(\alpha)$ is just a smaller family than $\alpha$ and contains $\alpha_{V}$. The image along bottom-left is $\operatorname{res}_{U,V}(\alpha_{U}(1))=\operatorname{res}_{U,V}(\alpha_{U})(\operatorname{res}_{U,V}(1))=\alpha_{V}(1)$. Therefore the diagram commutes and the isomorphism above is natural in $U$. We have established that $$  \mathcal{Hom}_{\mathcal{O}_{X}}(\mathcal{O}_{X},\mathscr{F}) \cong \mathscr{F}.  $$

---

### Exercise 2.3.E

Show that $\operatorname{ker}_{\text{pre}}\varphi$ is a presheaf.

##### Solution

We show that the restriction map $\operatorname{ker}(\varphi_{U})\to \operatorname{ker}(\varphi_{V})$ is well-defined. If $x\in \operatorname{ker}(\varphi_{U})$ then $\varphi_{U}(x)=0$, so $\operatorname{res}_{U,V}(\varphi_{U}(x))=\varphi_{V}(\operatorname{res}_{U,V}(x))$, so $\operatorname{res}_{U,V}(x)\in \operatorname{ker}(\varphi_{V})$. Then by the composition criteria of the restriction maps we see that $\operatorname{ker}\varphi$ is a presheaf.

---

### Exercise 2.3.F 

*The cokernel deserves it's name.*

Show that the presheaf cokernel satisfies the universal property of cokernels (Definition 1.5.4) in the category of presheaves.

##### Solution

#d

---

### Exercise 2.3.G

*Easy*

Show (or observe) that for a topological space $X$ with open set $U$, $\mathscr{F}\mapsto \mathscr{F}(U)$ gives a functor from presheaves of abelian groups on $X$, $\mathsf{Ab}_{X}^{\text{pre}}=[\mathcal{T}_{X}^{\mathrm{op}},\mathsf{Ab}]$ to abelian groups $\mathsf{Ab}$ Then show that this functor is exact.

##### Solution

We show that $\operatorname{ev}_{U}:\mathscr{F}\mapsto \mathscr{F}(U)$ is exact. Given a short exact sequence $0\to \mathscr{F}\xrightarrow{\alpha} \mathscr{G}\xrightarrow{\beta} \mathscr{H}\to 0$ of $\mathsf{Ab}$-presheaves, we get a chain complex $0\to \mathscr{F}(U)\xrightarrow{\alpha_{U}} \mathscr{G}(U)\xrightarrow{\beta_{U}} \mathscr{H}(U)\to 0$. We know that $\operatorname{ker}\beta=\operatorname{ker}(\operatorname{coker}(\alpha))$, and since they are presheaves we see that $\operatorname{ker}(\beta_{U})=\operatorname{ker}(\operatorname{coker}(\alpha_{U}))$, hence the sequence is exact.

---

### Exercise 2.3.H

Show that a sequence $0\to \mathscr{F}_{1}\to \cdots \to \mathscr{F}_{n}\to 0$ is exact if and only if $0\to \mathscr{F}_{1}(U) \to \cdots \to \mathscr{F}_{n}(U) \to 0$ is exact for all open $U$.

##### Solution

We show that if we have an exact sequence $\left\{ \alpha^{i} : \mathscr{F}_{i-1}\to \mathscr{F}_{i} \right\}_{i\in \mathbb{Z}}$ then the sequence $$\left\{ \alpha^{i}_{U}: \mathscr{F}_{i-1}(U)\to \mathscr{F}_{i}(U) \right\}_{i\in \mathbb{Z}}$$
is also exact. This is exact at $i\in \mathbb{Z}$ if and only if the sequence $0\to\operatorname{ker}(\alpha^{i+1}_{U})\to \mathscr{F}_i(U)\to \operatorname{coker}(\alpha^{i}_{U})\to 0$ is exact, which is exact by the [[#Exercise 2.3.G|previous exercise]] (and the fact that the given sequence of $\mathscr{F}_{i}$ is exact). Therefore $\left\{ \alpha^{i}_{U} \right\}_{i\in \mathbb{Z}}$ is exact.

----

### Exercise 2.3.I

*Important*

Suppose $\varphi:\mathscr{F}\to \mathscr{G}$ is a morphism of sheaves. Show that the presheaf kernel $\operatorname{ker}\varphi$ is in fact a sheaf. Show that it satisfies the universal property of kernels (Definition 1.5.4).

##### Solution

Consider an open cover $\left\{ U_{i} \right\}_{i\in I}$ and $\varphi\in \mathrm{Hom}_{\mathcal{C}_{X}}(\mathscr{F}, \mathscr{G})$. Let $A\in \mathcal{C}$ with family of maps $\left\{ f_{i}: A\to \operatorname{ker}(\varphi_{U_{i}}) \right\}_{i\in I}$. Composing with $\left\{ \iota_{U_{i}}: \operatorname{ker}(\varphi_{U_{i}})\hookrightarrow \mathscr{F}(U_{i}) \right\}_{i\in I}$ we get a family of maps $$  \left\{ \tilde{f}_{i}: A\to \mathscr{F}(U_{i})  \right\}_{i\in I}  $$
which gives us a unique map $\tilde{f}: A\to \mathscr{F}(U_{i})$ such that $\tilde{f}_{i}=\operatorname{res}_{U_{i}}\circ \tilde{f}$ for all $i\in I$. Moreover, we know that $\varphi_{U_{i}}\circ\tilde{f}_{i}=0$, hence since $\mathscr{G}$ is also a sheaf we see that $\varphi_{X}\circ\tilde{f}=0$. Therefore $\tilde{f}$ factors through a unique map $f: A\to \operatorname{ker}(\varphi_{X})$ such that $\tilde{f}=\iota_{X}\circ f$. This map is unique because all previous maps were unique.

---

### Exercise 2.3.J

*Important*

Let $X$ be $\mathbb{C}$ with the classical topology, let $\mathcal{O}_{X}$ be the sheaf of holomorphic functions, and let $\mathscr{F}$ be the presheaf of functions admitting a holomorphic logarithm. Describe an exact sequence of presheaves on $X$: $$  0\to \underline{\mathbb{Z}}\to \mathcal{O}_{X}\to \mathscr{F}\to 0  $$
where $\underline{\mathbb{Z}}\to \mathcal{O}_{X}$ is the natural inclusion and $\mathcal{O}_{X}\to \mathscr{F}$ is given by $f\mapsto \operatorname{exp}(2\pi if)$. (Be sure to verify exactness.) Show that $\mathscr{F}$ is not a sheaf.

##### Solution

#d

---

## Section 2.4 Properties determined at the level of stalks, and sheafification

### Exercise 2.4.A

*Easy Important: Sections are determined by germs*

Prove that a section of a sheaf of sets is determined by its germs, i.e., the natural map $$  \mathscr{F}(U) \to \prod_{p\in U}\mathscr{F}_{p}   $$
is injective.

##### Solution

The stalks being colimits give us maps $\begin{cases} \mathscr{F}(U)\to \mathscr{F}_{p} \\ x \mapsto [x,U]_{p} \end{cases}$ which gives us a map $\mathscr{F}(U)\to \prod \mathscr{F}_{p}$, defined by $x\mapsto([x,U]_{p})_{p\in U}$. Suppse we have $x,y\in \mathscr{F}(U)$ such that $([x,U]_{p})_{p\in U}=([y,U]_{p})_{p\in U}$. Then $[x,U]_{p}=[y,U]_{p}$ for all $p\in U$. Then for all $p\in U$ there is $V_{p}\subseteq U$ such that $p\in V_{p}$ and $\operatorname{res}_{U,V_{p}}(x)=\operatorname{res}_{U,V_{p}}(y)$. Since $\left\{ V_{p} \right\}_{p\in U}$ forms a cover of $U$, so $x=y$. Therefore the map is injective. This holds for any separated presheaf with values in any category with a forgetful functor to $\mathsf{Set}$.

---

### Exercise 2.4.B

*Important*

Prove that any choice of compatible germs of a sheaf $\mathscr{F}$ of sets over $U$ is the image of a section of $\mathscr{F}$ over $U$.

##### Solution

Suppose $(s_{p})_{p\in U}$ are compatible germs. Then there is cover $\left\{ U_{i} \right\}_{i\in I}$ and sections $\left\{ f_{i}\in \mathscr{F}(U_{i}) \right\}_{i\in I}$ such that if $p\in U_{i}$ then image of $f_{i}$ in $\mathscr{F}_{p}$ is $s_{p}$. Let $i,j\in I$. If $U_{i}\cap U_{j}=\emptyset$ then $f_{i}\vert_{U_{i}\cap U_{j}}=f_{j}\vert_{U_{i}\cap U_{j}}$ trivially. Otherwise for all $p\in U_{i}\cap U_{j}$, we see that $(s_{p})_{p\in U_{i}\cap U_{j}}$ is the image of both $f_{i}\vert_{U_{i}\cap U_{j}}$ and $f_{j}\vert_{U_{i}\cap U_{j}}$. Therefore $f_{i}\vert_{U_{i}\cap U_{j}}=f_{j}\vert_{U_{i}\cap U_{j}}$ for all $i,j\in I$, and we can glue them to get $f\in \mathscr{F}(U)$ such that $f\vert_{U_{i}}=f_{i}$ for all $i\in I$, and the image of $f$ is $(s_{p})_{p\in U}$.

---

### Exercise 2.4.C

*Morphisms are determined by stalks*

If $\varphi_{1},\varphi_{2}:\mathscr{F}\to \mathscr{G}$ from a presheaf of sets $\mathscr{F}$ to a sheaf of sets $\mathscr{G}$ give the same functions between each pair of stalks $\mathscr{F}_{p},\mathscr{G}_{p}$ then $\varphi_{1}=\varphi_{2}$.

##### Solution

Considerm $\varphi,\psi: \mathscr{F}\to \mathscr{G}$ such that $\varphi_{p}=\psi_{p}$ for all $p\in X$. Then we see that $$\tilde{\varphi}_{U}=\tilde{\psi}_{U}: \prod_{p\in U} \mathscr{F}_{p}\to \prod_{p\in U} \mathscr{G}$$
for all $U\in \mathcal{T}_{X}$. Moreover we have the following commutative diagram.

```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=6em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

{\mathcal{F}(U)}
	\arrow[r,"\varphi_U",bend left=5]
	\arrow[r,"\psi_U"', bend right=5]
	\arrow[d,"j_U"']
& {\mathcal{G}(U)}
	\arrow[d,"\iota_U",hook]
\\ 

{\prod_{p\in U} \mathcal{F}_p}
	\arrow[r,"{\tilde{\varphi}_U=\tilde{\psi}_U}"']
& {\prod_{p\in U} \mathcal{G}_p}

\end{tikzcd} 

\end{document}
```
We know that for all $x\in \mathscr{F}(U)$, $$ \iota_{U}(\varphi_{U}(x))=\tilde{\varphi}_{U}(j_{U}(x))=\tilde{\psi}_{U}(j_{U}(x))=\iota_{U}(\psi_{U}(x)). $$
Since $\iota_{U}$ is injective, we have $\varphi_{U}(x)=\psi_{U}(x)$ for all $x\in U$, so we conclude that $\varphi_{U}=\psi_{U}$ for all $U\in \mathcal{T}_{X}$, so $\varphi=\psi$.

---

### Exercise 2.4.D

*Tricky: Isomorphisms are determined by stalks*

Show that a morphism of sheaves of sets is an isomorphism if and only if it induces an isomorphism of all stalks.

##### Solution

($\quad\Longrightarrow\quad$) Suppose $(\varphi,\psi)$ is an isomorphism pair between $\mathscr{F}$ and $\mathscr{G}$. Then $\psi\varphi=\mathrm{id}_{\mathscr{F}}$ and $\varphi \psi=\mathrm{id}_{\mathscr{G}}$, so taking the stalks we see that $$  \psi_{p}\varphi_{p}=(\psi\varphi) _{p}= (\mathrm{id}_{\mathscr{F}}) _{p}= \mathrm{id}_{\mathscr{F}_{p}} \quad \text{and}\quad \varphi_{p}\psi_{p}=(\varphi \psi) _{p} = (\mathrm{id}_{\mathscr{G}}) _{p } = \mathrm{id}_{\mathscr{G}_{p}},  $$
so we have $\mathscr{F}_{p}\cong \mathscr{G}_{p}$ for all $p\in X$.

($\quad\Longleftarrow\quad$) Suppose $\left\{ \varphi_{p}: \mathscr{F}_{p}\to \mathscr{G}_{p} \right\}_{p\in X}$ are isomorphisms between stalks induced by $\varphi: \mathscr{F}\to \mathscr{G}$. For any $U\in \mathcal{T}_{X}$ let $x,y\in \mathscr{F}(U)$. Consider the following diagram:
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=6em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

{\mathcal{F}(U)}
	\arrow[r,"\varphi_U"]
	\arrow[d,"i_U"',hook]
& {\mathcal{G}(U)}
	\arrow[d,"j_U",hook]
\\ 

{\prod_{p\in U} \mathcal{F}_p}
	\arrow[r,"{\tilde{\varphi}_U}"']
& {\prod_{p\in U} \mathcal{G}_p}

\end{tikzcd} 

\end{document}
```
If $\varphi_{U}(x)=\varphi_{U}(y)$ then $$  i_{U}(x) = \tilde{\varphi}_{U}^{-1}(j_{U}(x) ) = \tilde{\varphi}_{U}^{-1}(j_{U}(y) ) = i_{U}(y) ,  $$
and since $i_{U}$ is injective we see that $x=y$, so $\varphi_{U}$ is injective as well. Suppose $g\in \mathscr{G}(U)$. We see that for every $p\in U$ there is $U_{p}\subseteq U$ and $f_{p}\in \mathscr{F}(U_{p})$ such that $$  \tilde{\varphi}_{U}([f_{p},U_{p}] _{p}) _{p\in U} = ([g,U] _{p}) _{p\in U}. $$
This means that $\varphi_{U_{p}}(f_{p})=g\vert_{U_{p}}$ for all $p\in U$. To show that $f_{p}\vert_{U_{p}\cap U_{q}}=f_{q}\vert_{U_{p}\cap U_{q}}$ for all $p,q\in U$, notice that $$\varphi_{U_{p}\cap U_{q}}(f_{p}\vert_{U_{p}\cap U_{q}})=\varphi_{p}(f_{p})\vert_{U_{p}\cap U_{q}}   = g\vert_{U_{p}\cap U_{q}} = \varphi_{q}(f_{q}) \vert_{U_{p}\cap U_{q}} = \varphi_{U_{p}\cap U_{q}}(f_{q}\vert_{U_{p}\cap U_{q}} ),  $$
and since $\varphi_{U_{p}\cap U_{q}}$ is injective we conclude that $f_{p}\vert_{U_{p}\cap U_{q}}=f_{q}\vert_{U_{p}\cap U_{q}}$. Then we obtain $f\in \mathscr{F}(U)$ such that $f\vert_{U_{p}}=f_{p}$ for all $p\in U$. Then $$  \varphi_{U}(f)\vert_{U_{p}}  = \varphi_{U_{p}}(f\vert_{U_{p}} ) = g\vert_{U_{q}} , \quad \forall p\in U,   $$
hence by identity axiom, we conclude that $\varphi_{U}(f)=g$, so $\varphi_{U}$ is surjective, hence bijective, for all $U\in \mathcal{T}_{X}$, and $\varphi: \mathscr{F}\to \mathscr{G}$.

----

### Exercise 2.4.E

1. Show that [[#Exercise 2.4.A]] is false for general presheaves.
2. Show that [[#Exercise 2.4.C]] is false for general presheaves.
3. Show that [[#Exercise 2.4.D]] is false for general presheaves.

##### Solution

#d

---

### Exercise 2.4.F

Show that sheafification is unique up to unique isomorphism, assuming it exists. Show that if $\mathscr{F}$ is a sheaf, then the sheafification is $\mathrm{id}_{\mathscr{F}}$.

##### Solution

Suppose $\mathscr{F}$ has two sheafifications $(\mathscr{F}_{1},\operatorname{sh}_{1})$ and $(\mathscr{F}_{2},\operatorname{sh}_{2})$. Then there are unique maps $f: \mathscr{F}_{1}\to \mathscr{F}_{2}$ and $g: \mathscr{F}_{2}\to \mathscr{F}_{1}$ such that $f\operatorname{sh}_{1}=\operatorname{sh}_{2}$ and $g\operatorname{sh}_{2}=\operatorname{sh}_{1}$. Then composing them we see that $gf: \mathscr{F}_{1}\to \mathscr{F}_{1}$ and $fg: \mathscr{F}_{2}\to \mathscr{F}_{2}$ which commute with the respective sheafification maps. By uniqueness, we see that $gf=\mathrm{id}_{\mathscr{F}_{1}}$ and $fg=\mathrm{id}_{\mathscr{F}_{2}}$. Therefore the two sheafifications are isomorphic.

If $\mathscr{F}$ is a sheaf then for any map $f: \mathscr{F}\to \mathscr{G}$ of sheaves there is a unique $f: \mathscr{F}\to \mathscr{G}$ such that $f\operatorname{id}_{\mathscr{F}}=f$. Since the sheafification is unique upto isomorphism we see that the sheafification of a sheaf is itself.

----

### Exercise 2.4.G

*Easy: Sheafification is a functor*

Assume for now that sheafification exists. Use the universal property to show that for any morphism of presheaves $\varphi: \mathscr{F}\to \mathscr{G}$, we get a natural induced morphism of sheaves $\varphi^{\text{sh}}: \mathscr{F}^{\text{sh}}\to \mathscr{G}^{\text{sh}}$. Show that sheafification is a functor from presheaves on $X$ to sheaves on $X$.

##### Solution

Given a morphism $\varphi: \mathscr{F}\to \mathscr{G}$ of presheaves, can compose with $\operatorname{sh}_{\mathscr{F}}$ to get a morphism $\mathscr{F}\to \mathscr{G}^{\mathrm{sh}}$ which passes through $\operatorname{sh}_{\mathscr{G}}$ to give a map $\varphi^{\mathrm{sh}}: \mathscr{F}^{\mathrm{sh}}\to \mathscr{G}^{\mathrm{sh}}$ of sheaves. Moreover, the following diagram commutes, so we have composition.
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=6em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

\mathcal{F}
	\arrow[r,"f"]
	\arrow[d,"{\operatorname{sh}_\mathcal{F}}"']
& \mathcal{G}
	\arrow[r,"g"]
	\arrow[d,"{\operatorname{sh}_\mathcal{G}}"]
& \mathcal{H}
	\arrow[d,"{\operatorname{sh}_\mathcal{H}}"]
\\ 

\mathcal{F}^\mathrm{sh}
	\arrow[r,"f^\mathrm{sh}"']
& \mathcal{G}^\mathrm{sh}
	\arrow[r,"g^\mathrm{sh}"']
& \mathcal{H}^\mathrm{sh}

\end{tikzcd} 

\end{document}
```
Identity is carried over trivially. Therefore sheafification is a functor $(-)^{\mathrm{sh}}: \operatorname{PSh}(X)\to \operatorname{Sh}(X)$.

---

### Exercise 2.4.H

*Easy*

Show that $\mathscr{F}^{\text{sh}}$ forms a sheaf.

##### Solution

$$  \mathscr{F}^{\mathrm{sh}} (U) \coloneqq \left\{ (f_{p}\in \mathscr{F}_{p}) _{p \in U} \mid \exists \text{ cover }\left\{ U_{i} \right\}_{i\in I} \text{ and } \left\{ f_{i}\in \mathscr{F}(U_{i})  \right\}_{i\in I} : \forall p\in U,\, p\in U_{i}\implies f_{i}\mapsto f_{p} \right\}.  $$
We define the restriction map by taking a subfamily of germs: $$  \operatorname{res}_{U,V} : \begin{cases}  \mathscr{F}^{\mathrm{sh}}(U) \to \mathscr{F}^{\mathrm{sh}}(V) \\ (f_{p}) _{p\in U}\mapsto (f_{p}) _{p\in V}  \end{cases}  $$
This trivially is a presheaf. Given $(f_{p}),(g_{p})\in \mathscr{F}^{\mathrm{sh}}(U)$ and a cover $\left\{ U_{i} \right\}_{i\in I}$ of $U$ such that $(f_{p})_{p\in U_{i}}=(g_{p})_{p\in U_{i}}$ for all $i\in I$, let $p\in U_{i}$. There is $i\in I$ such that $p \in U_{i}$, so $(f_{p})_{p\in U_{i}}=(g_{p})_{p\in U_{i}}$ hence $f_{p}=g_{p}$ for all $p\in U$, so $(f_{p})=(g_{p})$. Moreover, if we have $\left\{ (f_{p}^{i})_{p\in U_{i}} \right\}_{i\in I}$ defined such that $f_{p}^{i}=f_{p}^{j}$ for all $p\in U_{i}\cap U_{j}$, then we can define $(f_{p})_{p\in U}$ by letting $f_{p}\coloneqq f_{p}^{i}$ for some $i\in I$ such that $p\in U_{i}$. Therefore we conclude that $\mathscr{F}^{\mathrm{sh}}$ is a sheaf.

---

### Exercise 2.4.I

*Easy*

Describe a natural map of presheaves $\mathrm{sh}: \mathscr{F}\to \mathscr{F}^{\text{sh}}$.

##### Solution

Consider the canonical map $\mathscr{F}(U)\to \prod_{p\in U} \mathscr{F}_{p}$. The image is contained in $\mathscr{F}^{\mathrm{sh}}(U)$, so we get a map $\operatorname{sh}_{U}: \mathscr{F}(U)\to \mathscr{F}^{\mathrm{sh}}(U)$ by corestriction. Also these maps commute with restrictions because the germ of a restriction is the same original germ. Therefore we have a morphism $\operatorname{sh}: \mathscr{F}\to \mathscr{F}^{\mathrm{sh}}$.

---

### Exercise 2.4.J

Show that the map $\mathrm{sh}$ satisfies the universal property of sheafification (Definition 2.4.5).

##### Solution

Earlier exercises show that the map $\operatorname{sh}_{\mathscr{G}}: \mathscr{G}\to \mathscr{G}^{\mathrm{sh}}$ is an isomorphism by showing that all maps $\operatorname{sh}_{\mathscr{G}U}$ are [[#Exercise 2.4.A|injective]] and [[#Exercise 2.4.B|surjective]]. Therefore we show that sheafification is a functor, i.e. that for each map $\varphi: \mathscr{F}\to \mathscr{G}$ of presheaves there is a map $\varphi^{\mathrm{sh}}: \mathscr{F}^{\mathrm{sh}}\to \mathscr{G}^{\mathrm{sh}}$ of sheaves, and that this is the unique map such that the following diagram commutes.
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=6em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

\mathcal{F}
	\arrow[r,"\varphi"]
	\arrow[d,"{\operatorname{sh}_\mathcal{F}}"']
& \mathcal{G}
	\arrow[d,"{\operatorname{sh}_\mathcal{G}}"]
\\ 

\mathcal{F}^\mathrm{sh}
	\arrow[r,"{\varphi^\mathrm{sh}}"']
& \mathcal{G}^\mathrm{sh}

\end{tikzcd} 

\end{document}
```

For all $U\in \mathcal{T}_{X}$, the map $\tilde{\varphi}_{U}: \prod \mathscr{F}_{p}\to \prod \mathscr{G}_{p}$ can be restricted to $\mathscr{F}^{\mathrm{sh}}(U)$, and for any $(f_{p})_{p\in U}\in \mathscr{F}^{\mathrm{sh}}(U)$, the image $\tilde{\varphi}_{U}(f_{p})_{p\in U}=(\varphi_{p}(f_{p}))_{p\in U}$ consists of compatible germs since for each $p\in U$ there is $U_{p}\subseteq U$ such that $p\in U$ and there is $f^{p}\in \mathscr{F}(U_{p})$ such that $f^{p}\mapsto f_{p}$. Therefore $\varphi_{p}(f_{p}) \mathrel{\unicode{x21A4}} \varphi_{U_{p}}(f^{p})$ and we have compatible germs $(\varphi_{p}(f_{p}))_{p\in U}\in \mathscr{G}^{\mathrm{sh}}(U)$. Therefore we get $\varphi^{\mathrm{sh}}_{U}: \mathscr{F}^{\mathrm{sh}}(U)\to \mathscr{G}^{\mathrm{sh}}(U)$. This mapping trivially commutes with the restrictions, and therefore sheafification is a functor.

Now suppose there is a map $\psi: \mathscr{F}^{\mathrm{sh}}\to \mathscr{G}^{\mathrm{sh}}$ of sheaves such that this diagram commutes.
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=6em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

\mathcal{F}
	\arrow[r,"\varphi"]
	\arrow[d,"{\operatorname{sh}_\mathcal{F}}"']
& \mathcal{G}
	\arrow[d,"{\operatorname{sh}_\mathcal{G}}"]
\\ 

\mathcal{F}^\mathrm{sh}
	\arrow[r,"\psi",bend left=10]
	\arrow[r,"{\varphi^\mathrm{sh}}"',bend right=10]
& \mathcal{G}^\mathrm{sh}

\end{tikzcd} 

\end{document}
```
For any $U \in \mathcal{T}_{X}$ and any $(f_{p})_{p\in U}\in \mathscr{F}^{\mathrm{sh}}(U)$, there is a cover $\left\{ U_{i} \right\}_{i\in I}$ of $U$ and $\left\{ f^{i}\in \mathscr{F}(U_{i}) \right\}_{i\in I}$ such that the germ of $f^{i}$ is $f_{p}$ for all $p\in U_{i}$. Therefore restricting to each $U_{i}$ we see that $$  \psi_{U_{i}}(f_{p}) _{p\in U_{i}} = \psi_{U_{i}}(\operatorname{sh}_{\mathscr{F}U_{i}} (f^{i}) ) = \operatorname{sh}_{\mathscr{G}U_{i}} (\varphi_{U_{i}}(f^{i}) ) = ([\varphi_{U_{i}}(f^{i}),U_{i}] _{p}) _{p\in U_{i}} = (\varphi_{p}(f_{p}) ) _{p\in U_{i}}= \varphi^{\mathrm{sh}}_{U_{i}}(f_{p}) _{p\in U_{i}}.  $$
Since $\left\{ U_{i} \right\}_{i\in I}$ is a cover of $U$ we see that $\psi_{U}=\varphi^{\mathrm{sh}}_{U}$. Therefore $\psi=\varphi^{\mathrm{sh}}$ and the induced map is unique, hence $(\mathscr{F}^{\mathrm{sh}},\varphi^{\mathrm{sh}})$ satisfies the universal property of sheafification.

---

### Exercise 2.4.K

*Useful, not just for category-lovers*

Show that the sheafification functor is left-adjoint to the forgetful functor from sheaves on $X$ to presheaves on $X$.

##### Solution

Let $\mathscr{F}$ and $\mathscr{G}$ be a presheaf and a sheaf on $X$. We show that $\mathrm{Hom}_{\mathsf{Sh}_{X}}(\mathscr{F}^{\mathrm{sh}}, \mathscr{G})\cong \mathrm{Hom}_{\mathsf{PSh}_{X}}(\mathscr{F}, \mathscr{G})$ naturally in $\mathscr{F}$ and $\mathscr{G}$. We have a map $\operatorname{sh}_{\mathscr{F}}^{\ast}: \mathrm{Hom}_{\mathsf{Sh}_{X}}(\mathscr{F}^{\mathrm{sh}}, \mathscr{G})\to \mathrm{Hom}_{\mathsf{PSh}_{X}}(\mathscr{F}, \mathscr{G})$. By the universal property we know that any element in the codomain comes from a unique element in the domain, hence this map is a bijection.

To show naturality in $\mathscr{F}$, let $\mathscr{H}$ be a presheaf and $\varphi: \mathscr{F}\to \mathscr{H}$ and $f: \mathscr{H}^{\mathrm{sh}}\to \mathscr{G}$ be morphisms. We show that $f \operatorname{sh}_{\mathscr{H}}\varphi=f\varphi^{\mathrm{sh}}\operatorname{sh}_{\mathscr{F}}$. For any $U\in \mathcal{T}_{X}$ and $x\in \mathscr{F}(U)$, $$  f_{U} \varphi^{\mathrm{sh}}_{U}\operatorname{sh}_{\mathscr{F}U} (x) = f_{U} \varphi^{\mathrm{sh}}_{U}(x_{p}) _{p\in U} = f_{U}(\varphi_{p}(x_{p}) ) _{p\in U} = f_{U}\operatorname{sh}_{\mathscr{H}U} \varphi_{U}(x) .      $$
Therefore the bijection $\operatorname{sh}_{\mathscr{F}}^{\ast}$ is natural in $\mathscr{F}$.
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=6em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

{\mathrm{Hom}(\mathcal{H}^{\mathrm{sh}}, \mathcal{G})}
	\arrow[r,"{\operatorname{sh}_{\mathcal{F}}^{\ast}}"]
	\arrow[d,"\varphi^{\mathrm{sh}\ast}"']
& {\mathrm{Hom}(\mathcal{H}, \mathcal{G})}
	\arrow[d,"{\varphi^{\ast}}"]
\\ 

{\mathrm{Hom}(\mathcal{F}^{\mathrm{sh}}, \mathcal{G})}
	\arrow[r,"{\operatorname{sh}_{\mathcal{H}}^{\ast}}"']
& {\mathrm{Hom}(\mathcal{F}, \mathcal{G})}

\end{tikzcd} 

\end{document}
```
 

To show naturality in $\mathscr{G}$, let $\mathscr{H}$ be a sheaf and $\varphi: \mathscr{G}\to \mathscr{H}$ and $f: \mathscr{F}^{\mathrm{sh}}\to \mathscr{G}$ be morphisms. We clearly see that $\varphi_{\ast }(\operatorname{sh}_{\mathscr{F}} ^{\ast }(f) )=\varphi f\operatorname{sh}_{\mathscr{F}} = \operatorname{sh}_{\mathscr{F}} ^{\ast }(\varphi_{\ast }(f) )$, so the bijection $\operatorname{sh}_{\mathscr{F}}^{\ast}$ is natural in $\mathscr{G}$ too.
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=6em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

{\mathrm{Hom}(\mathcal{F}^{\mathrm{sh}}, \mathcal{G})}
	\arrow[r,"{\operatorname{sh}_{\mathcal{F}}^{\ast}}"]
	\arrow[d,"{\varphi_{\ast}}"']
& {\mathrm{Hom}(\mathcal{F}, \mathcal{G})}
	\arrow[d,"{\varphi_{\ast}}"]
\\ 

{\mathrm{Hom}(\mathcal{F}^{\mathrm{sh}}, \mathcal{H})}
	\arrow[r,"{\operatorname{sh}_{\mathcal{H}}^{\ast}}"']
& {\mathrm{Hom}(\mathcal{F}, \mathcal{H})}

\end{tikzcd} 

\end{document}
```

Therefore the sheafification functor $\mathsf{PSh}_{X}\to \mathsf{Sh}_{X}$ is left adjoint to the forgetful functor $\mathsf{Sh}_{X}\to \mathsf{PSh}_{X}$.

---

### Exercise 2.4.L

Show that $\mathrm{sh}: \mathscr{F}\to \mathscr{F}^{\text{sh}}$ induces an isomorphism on stalks.

##### Solution

We use the universal property of stalks to show that $\mathscr{F}_{p}=\mathscr{F}^{\mathrm{sh}}_{p}$ for all $p\in X$. Let $\mathcal{T}_{p}$ be the open sets containing $p$, and suppose we have a map $f^{U}: \mathscr{F}^{\mathrm{sh}}(U)\to X$ for all $U\in \mathcal{T}_{p}$ such that $f^{U}\vert_{U\cap V}=f^{V}\vert_{U\cap V}$. Define the stalk projections $\mathscr{F}^{\mathrm{sh}}(U)\to \mathscr{F}_{p}$ by $(x_{p})_{p\in U}\mapsto x_{p}$. Then we can define a map $f^{p}: \mathscr{F}_{p}\to X$ given by $f^{p}[x,U]\coloneqq f^{U}(x)$, which is well-defined and composes with the stalk projection to give $f^{U}$. If we have any other map $g: \mathscr{F}_{p}\to X$ that composes with stalk projections to give $f^{U}$, then we see that for any germ $x_{p}\in \mathscr{F}_{p}$ there is some $U\in \mathcal{T}_{p}$ and $x\in \mathscr{F}^{\mathrm{sh}}(U)$ such that $x_{p}$ is the germ of $x$. Then $g(x_{p})=f^{U}(x)=f^{p}[x,U]=f^{p}(x_{p})$. Therefore $g=f^{p}$. Therefore $$  \mathscr{F}_{p} = \varinjlim _{\mathcal{T}_{p}^{\mathrm{op}}} \mathscr{F}^{\mathrm{sh}}(U) . $$
Now we show that under this construction $\operatorname{sh}_{\mathscr{F}p}=\operatorname{id}_{\mathscr{F}_{p}}$. For any $x_{p}\in \mathscr{F}_{p}$, there is $U\in \mathcal{T}_{p}$ and $x\in \mathscr{F}(U)$ such that $x_{p}=[x,U]_{p}$. The following diagram commutes for all $U\in \mathcal{T}_{X}$.
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=6em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

\mathcal{F}(U)
	\arrow[r,"{\operatorname{sh}_{\mathcal{F}U}}"]
	\arrow[d]
& \mathcal{F}^\mathrm{sh}(U)
	\arrow[d]
\\ 

\mathcal{F}_p
	\arrow[r,"{\operatorname{sh}_{\mathcal{F}p}}"']
& \mathcal{F}_p

\end{tikzcd} 

\end{document}
```
Therefore $\operatorname{sh}_{\mathscr{F}p}(x_{p})$ is the germ of $([x,U]_{q})_{q\in U}$ at $p$, which is precisely $x_{p}$.

---

### Exercise 2.4.M

Suppose $\varphi: \mathscr{F}\to \mathscr{G}$ is a morphism of sheaves of sets on a topological space X. Show that the following are equivalent.
1. $\varphi$ is a monomorphism in the category of sheaves.
2. $\varphi$ is injective on the level of stalks: $\varphi_{p}: \mathscr{F}_{p}\to \mathscr{G}_{p}$ is injective for all $p\in X$.
3. $\varphi$ is injective on the level of open sets: $\varphi_{U}: \mathscr{F}(U)\to \mathscr{G}(U)$ is injective for all open $U\subseteq X$.

##### Solution

($1\Rightarrow 3$) Suppose $\varphi_{U}$ is not injective for some $U\in \mathcal{T}_{X}$, witnessed by $x,y\in \mathscr{F}(U)$. Let $\underline{1}$ be the terminal sheaf (with $1\coloneqq\left\{ 0 \right\}$) and consider two morphisms $\underline{x}, \underline{y}: \underline{1}\to \mathscr{F}$ such that $\underline{x}_{U}(0)=x$ and $\underline{y}_{U}(0)=y$. Then we see that $\underline{x}\ne \underline{y}$ by $\varphi  \underline{x}=\varphi  \underline{y}$, so $\varphi$ is not a monomorphism of sheaves.

($3\Rightarrow 2$) Suppose $\varphi_{U}$ is injective for all $U\in \mathcal{T}_{X}$, and suppose $\varphi_{p}(x_{p})=\varphi_{p}(y_{p})$. Then there is some $U\in \mathcal{T}_{p}$ with $x,y\in \mathscr{F}(U)$ such that $[\varphi_{U}(x),U]_{p}=[\varphi_{U}(x),U]_{p}$, which means that there is $V\in \mathcal{T}_{p}$ such that $$  \varphi_{U\cap  V}(x\vert_{U\cap V}) = \varphi_{U}(x) \vert_{U\cap V} = \varphi_{U}(y) \vert_{U\cap V} =\varphi_{U\cap V}(y\vert_{U\cap V} ),    $$
so $x\vert_{U\cap V}=y\vert_{U\cap V}$ where $U\cap V\in \mathcal{T}_{p}$. Therefore $x_{p}=y_{p}$.

($2\Rightarrow 1$) Suppose $\varphi_{p}$ is injective for all $p$ and there are maps $\alpha,\beta: \mathscr{H}\to \mathscr{F}$ such that $\varphi\alpha=\varphi \beta$. Then for all $p\in X$, we see that $\varphi_{p}\alpha_{p}=\varphi_{p}\beta_{p}$ since taking stalk is functorial. Since $\varphi_{p}$ is injective, hence a monomorphism, we see that $\alpha_{p}=\beta_{p}$ for all $p\in X$, [[#Exercise 2.4.C|hence]] $\alpha=\beta$.

---

### Exercise 2.4.N

Continuing the notation of the previous exercise, show that the following are equivalent.
1. $\varphi$ is an epimorphism in the category of sheaves.
2. $\varphi$ is surjective on the level of stalks: $\varphi_{p}: \mathscr{F}_{p}\to \mathscr{G}_{p}$ is surjective for all $p \in X$.

##### Solution

($\quad\Longrightarrow\quad$) Suppose $\varphi_{p}$ is not surjective. Let $2\coloneqq\left\{ 0,1 \right\}$ and consider the characteristic function $\chi_{\operatorname{im}(\varphi_{p})}: \mathscr{G}_{p}\to 2$ and the skyscraper $i_{p,\ast}2$, and the constant $1$ map $\underline{1}:\mathscr{G}_{p}\to 2$. Define $\alpha,\beta: \mathscr{G}\to i_{p,\ast}2$ by $$  \begin{cases}  \alpha_{U}: x \mapsto 1  & \text{if } p\in U\\ \beta_{U}: x\mapsto \chi_{\operatorname{im}(\varphi_{p})}[x,U] _{p}  & \text{if }p\in U   \end{cases}  $$
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=6em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

\mathcal{G}(U)
	\arrow[r,"\alpha_U"]
	\arrow[d]
& i_{p,\ast}2(U) 
	\arrow[d]
& \mathcal{G}(U)
	\arrow[r,"\beta_U"]
	\arrow[d]
& i_{p,\ast}2(U) 
	\arrow[d]
\\ 

\mathcal{G}(V)
	\arrow[r,"\alpha_V"']
& i_{p,\ast}2(V)
& \mathcal{G}(V)
	\arrow[r,"\beta_V"']
& i_{p,\ast}2(V)

\end{tikzcd} 

\end{document}
```
Let $V\hookrightarrow U$. The diagram on the left always commutes. If $p \not\in U$, then the right diagram trivially commutes. If $p\in U\not\in V$, then again the diagram trivially commutes. If $p\in V$ then $[x\vert_{V},V]_{p}=[x,U]_{p}$ then so the diagram again commutes. Therefore $\alpha,\beta$ are morphisms of sheaves and $\alpha\ne \beta$. But we see by the construction that $\alpha_{p}\varphi_{p}=\beta_{p}\varphi_{p}$ since both are constant $1$, and also $\alpha_{q}\varphi_{q}=\beta _q\varphi_{q}$ for all $q\ne p$. Therefore $(\alpha\varphi)_{q}=(\beta\varphi)_{q}$ for all $q\in X$. [[#Exercise 2.4.C|Therefore]] $\alpha\varphi=\beta\varphi$, so $\varphi$ is not epi.

($\quad\Longleftarrow\quad$) If $\varphi_{p}$ is surjective, hence epi for all $p$, and there are $\alpha,\beta: \mathscr{G}\to \mathscr{H}$ such that $\alpha\varphi=\beta\varphi$ then we see that $\alpha_{p}\varphi_{p}=\beta_{p}\varphi_{p}$, hence $\alpha_{p}=\beta_{p}$ for all $p\in X$, hence $\alpha=\beta$, so $\varphi$ is epi.

---

### Exercise 2.4.O

*Enlightening*

Show that $\operatorname{exp} :\mathcal{O}_{X}\to \mathcal{O}_{X}^{\ast}$ describes $\mathcal{O}_{X}^{\ast}$ as a quotient sheaf of $\mathcal{O}_{X}$. Find an open set on which this map is not surjective.

##### Solution

#d

---

## Section 2.5. Recovering sheaves from a "sheaf on a base"

### Exercise 2.5.A

*Important*

Make this precise. How can you recover a sheaf $\mathscr{F}$ from this partial informations?

*Given a sheaf $\mathscr{F}$ on $X$ and a basis $\mathcal{B}$ of $X$. How can you recover $\mathscr{F}$ from* $$  \left\{ \mathscr{F}(B)  \mid  B\in \mathcal{B} \right\}\quad \text{and}\quad \left\{ \operatorname{res}_{B_{i},B_{j}} : \mathscr{F}(B_{i}) \to \mathscr{F}(B_{j}) \mid B_{j}\hookrightarrow  B_{i}\in \mathcal{B} \right\} ? $$

##### Solution

Given a point $p\in X$ and base $\mathcal{B}\subseteq \mathcal{T}_{X}$, let $\mathcal{B}_{p}\coloneqq \mathcal{B}\cap \mathcal{T}_{p}$ be the basis elements containing $p$. We claim that $\varinjlim_{B\in \mathcal{B}_{p}}\mathscr{F}(B)\cong \varinjlim_{U\in \mathcal{T}_{X}}\mathscr{F}(U)=\mathscr{F}_{p}$. Let the colimit projections be $\alpha^{p}_{U}: \mathscr{F}(U)\to \mathscr{F}_{p}$ and $\beta^{p}_{B}: \mathscr{F}(B)\to \varinjlim_{\mathcal{B}_{p}}\mathscr{F}(B)$ (or simply $\alpha_{U}$ and $\beta_{U}$). We will define $\gamma_{U}: \mathscr{F}(U)\to \varinjlim \mathscr{F}(B)$ such that $\gamma_{U}=\varphi_{V}\circ \operatorname{res}_{U,V}$ for all $V\hookrightarrow U\in \mathcal{T}_{p}$, such that there is a unique map $\iota: \varinjlim \mathscr{F}(B)\to \mathscr{F}_{p}$ with $\alpha_{U}=\iota \circ\gamma_{U}$ for all $U\in \mathcal{T}_{p}$.

For $U\in \mathcal{T}_{p}$, defined $\gamma_{U}\coloneqq \beta_{B}\circ \operatorname{res}_{U,B}$ for some $U\supseteq B\in \mathcal{B}_{p}$. This is well-defined because if $U\supseteq B_{1},B_{2}\in \mathcal{B}_{p}$ then there is $B_{3}\subseteq B_{1}\cap B_{2}$ such that $\operatorname{res}_{B_{1},B_{3}}\circ \operatorname{res}_{U,B_{1}}=\operatorname{res}_{B_{2},B_{3}}\circ \operatorname{res}_{U,B_{2}}$. Then we see that $$\gamma_{U}= \beta_{B_{1}}\circ \operatorname{res}_{U,B_{1}}= \beta_{B_{3}}\circ\operatorname{res}_{B_{1},B_{3}}\circ\operatorname{res}_{U,B_{1}}=\beta_{B_{3}}\circ\operatorname{res}_{B_{2},B_{3}}\circ\operatorname{res}_{U,B_{2}}=\beta_{B_{1}}\circ\operatorname{res}_{U,B_{2}}.$$
Moreover for $V\hookrightarrow U\in \mathcal{T}_{p}$ we see that $$  \gamma_{U}= \beta_{B}\circ \operatorname{res}_{U,B} = \beta_{B}\circ \operatorname{res}_{V,B} \circ \operatorname{res}_{U,V} = \gamma_{V}\circ \operatorname{res}_{U,V} ,  $$
for some $B\in \mathcal{B}_{p}$ with $B\subseteq V$.

The maps $\alpha_{B}: \mathscr{F}(B)\to \mathscr{F}_{p}$ for all $B\in \mathcal{B}_{p}$ induce a unique map $\iota: \varinjlim \mathscr{F}(B)\to \mathscr{F}_{p}$ such that $\alpha_{B}=\iota \circ \beta_{B}$ for all $B\in \mathcal{B}_{p}$. Then for any $U\in \mathcal{T}_{p}$ and $U\supseteq B\in \mathcal{B}_{p}$ we see that $$  \alpha_{U}=\alpha_{B}\circ \operatorname{res}_{U,B} = \iota \circ \beta_{B}\circ \operatorname{res}_{U,B} =\iota \circ \gamma_{U}.  $$
Therefore $\varinjlim \mathscr{F}(B)$ also satisfies the property of $\varinjlim_{\mathcal{T}_{p}} \mathscr{F}(U)=\mathscr{F}_{p}$, hence $\varinjlim \mathscr{F}(B)\cong \mathscr{F}_{p}$. So we can recover $\prod_{p\in U} \mathscr{F}_{p}$ as $$\prod_{p\in U} \varinjlim_{B\in \mathcal{B}_{p}}\mathscr{F}(B).$$

Also, $(x_{p})_{p\in U}\in \prod_{p\in U}\varinjlim_{p\in B}\mathscr{F}(B)$ has compatible germs if and only if there is a cover $\left\{ U_{i} \right\}_{i\in I}$ and $\left\{ x^{i}\in \mathscr{F}(U_{i}) \right\}$ such that $\alpha^{p}_{U_{i}}(x^{i})=x_{p}$ for all $p\in U$. Then for each $i\in I$ there is a cover $\left\{ B_{j} \right\}_{j\in J_{i}}$ of $U_{i}$, so we obtain a cover $\bigcup_{i\in I}\left\{ B_{j} \right\}_{j\in J_{i}}$ and $\left\{ \operatorname{res}_{U_{i},B_{j}}(x^{i}) \in \mathscr{F}(B_{j}) \mid j\in J_{i}, i\in I \right\}$ such that $\beta^{p}_{B_{j}}(\operatorname{res}_{U_{i},B_{j}}(x^{i}))=x_{p}$ for all $p\in B_{j}$. Therefore $(x_{p})_{p\in U}$ has compatible germs if and only if there is a cover $\left\{ B_{j} \right\}_{j\in J}$ of $U$ and $\left\{ x^{j}\in \mathscr{F}(B_{j}) \right\}_{j\in J}$ such that $\beta^{p}_{B_{j}}(x^{j})=x_{p}$ for all $p\in U$.

---

### Exercise 2.5.B

Verify that $F(B)\to \mathscr{F}(B)$ is an isomorphism.

##### Solution

The proof is exactly analogous to [[#Exercise 2.4.A]] and [[#Exercise 2.4.B]].

Consider the map $\beta^{B}:F(B)\to \prod_{p\in B} F_{p}$. If $\beta^{B}(x)=\beta^{B}(y)$ then $\beta^{p}_{B}(x)=\beta^{p}_{B}(y)$ for all $p\in B$, which means that for all $p\in B$ there is $B_{p}\subseteq B$ with $p\in B_{p}$ such that $x\vert_{B_{p}}=y\vert_{B_{p}}$. Therefore by the identity criterion on bases, we see that $x=y$ so $\beta^{U}$ is injective for all $U\in \mathcal{T}_{X}$.

Let $(x_{p})_{p\in B}\in \mathscr{F}(B)$ have compatible germs. Then there is a cover $\left\{ B_{i} \right\}_{i\in I}$ of $B$ and $\left\{ x^{i}\in F(B_{i}) \right\}_{i\in I}$ such that $\beta^{p}_{B_{i}}(x^{i})=x_{p}$ if $p\in B_{i}$. Now suppose $B\subseteq B_{i}\cap B_{j}$. Then for any $p\in B$, we see that $\beta^{p}_{B}(x^{i}\vert_{B})=x_{p}=\beta^{p}_{B}(x^{j}\vert_{B})$, so $\beta^{B}(x^{i}\vert_{B})=\beta^{B}(x^{j}\vert_{B})$, and since $\beta^{B}$ have been shown to be injective, we conclude that $x^{i}\vert_{B}=x^{j}\vert_{B}$ for all $B\subseteq B_{i}\cap B_{j}$ and $i,j\in I$. Therefore by the gluing criterion we see that there is some $x\in F(B)$ such that $x^{i}=x\vert_{B_{i}}$ for all $i\in I$, and therefore $(x_{p})_{p\in B}=\beta^{B}(x)$, hence $\beta^{B}: F(B)\to \mathscr{F}(B)$ is surjective as well.

---

### Exercise 2.5.C

*Important: Morphisms of sheaves correspond to morphisms of sheaves on a base*

Suppose $\left\{ B_{i} \right\}_{i\in I}$ is a base for the topology of $X$. A morphism $F\to G$ of sheaves on the base is a collection of maps $F(B_{k})\to G(B_{k})$ such that the diagram
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\usepackage{amsfonts}
\begin{document}
  
\begin{tikzcd}[scale=1,transform shape,column sep=6em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]

F(B_i)
	\arrow[r,]
	\arrow[d,"{\operatorname{res}_{B_{i},B_{j}}}"']
& G(B_i)
	\arrow[d,"{\operatorname{res}_{B_{i},B_{j}}}"]
\\ 

F(B_j)
	\arrow[r]
& G(B_j)

\end{tikzcd} 

\end{document}
```
commutes for all $B_{j}\hookrightarrow B_{i}$.

1. Verify that a morphism of sheaves is determined by the induced morphism of sheaves on the base.
2. Show that a morphism of sheaves on the base gives a morphism of the induced sheaves.

##### Solution



---

### Exercise 2.5.D

*Unimportant*

Suppose a morphism $F\to G$ of sheaves on a base $\left\{ B_{i} \right\}_{i\in I}$ is surjective for all $B_{i}$. Then show that the corresponding morphism between the sheaves is an epimorphism.

##### Solution

---

### Exercise 2.5.E

*Important*

Suppose $\left\{ U_{i} \right\}_{i\in I}$ is a cover of $X$ with sheaves $\left\{ \mathscr{F}_{i}\in \mathsf{Sh}_{U_{i}} \right\}_{i\in I}$ with isomorphisms $$\varphi_{ij}: \mathscr{F}_{i}\vert_{U_{i}\cap U_{j}}\xrightarrow{\sim} \mathscr{F}_{j}\vert_{U_{i}\cap U_{j}}$$
which satisfy the cocycle condition, i.e. $\varphi_{jk}\circ\varphi_{ij}=\varphi_{ik}$ with all the maps restricted to $U_{i}\cap U_{j}\cap U_{k}$ for all $i,j,k\in I$. Then show that we can glue $\left\{ \mathscr{F}_{i} \right\}_{i\in I}$ into a sheaf $\mathscr{F}$ on $X$ (unique upto a unique isomorphism) with isomorphisms $\mathscr{F}\vert_{U_{i}}\xrightarrow{\sim} \mathscr{F}_{i}$ for all $i\in I$.

##### Solution



---

