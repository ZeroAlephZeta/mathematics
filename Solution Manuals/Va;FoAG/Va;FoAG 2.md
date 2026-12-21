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

If $\psi: \mathscr{F}\to \mathscr{G}$ is a morphism of presheaves on $X$, and $p\in X$, describe an induced morphism of stalks $\phi_{p}: \mathscr{F}_{p}\to \mathscr{G}_{p}$.

##### Solution

Let $\mathcal{T}$ be the topology on $X$ and let $P\coloneqq{\left\{ p \right\}}^{\uparrow}$ be the open sets containing $p$. For this inclusion functor ${\left\{ p \right\}}^{\uparrow}=P\hookrightarrow\mathcal{T}$ there is a corresponding restriction functor $$\mathrm{Psh}(X)\twoheadrightarrow\mathrm{Psh}_{p}(X)\quad \text{and}\quad \mathrm{Sh}(X) \twoheadrightarrow \mathrm{Sh}_{p}(X) .$$
Note that $\mathrm{Psh}(X)$ could be $[\mathcal{T}^{\mathrm{op}},\mathcal{C}]$ for any appropriate category $\mathcal{C}$, and similarly, $\mathrm{Sh}(X)$ is just a full subcategory of $\mathrm{Psh}(X)$. Moreover, $\mathrm{Psh}_{p}(X)$ is just $[P^{\mathrm{op}},\mathcal{C}]$. The image of $\mathrm{Sh}(X)$ under the restriction functor is precisely $\mathrm{Sh}_{p}(X)$. Therefore the colimit functor $\mathrm{colim}_{P}: \mathrm{Psh}_{p}(X)\to \mathcal{C}$ also restricts to $\mathrm{colim}_{P}:\mathrm{Sh}_{p}(X)\to \mathcal{C}$.

If $\mathscr{F},\mathscr{G}\in \mathrm{Psh}(X)$, then $\mathscr{F}_{p}=\varinjlim \mathscr{F}|_{P}$ and $\mathscr{G}_{p}=\varinjlim\mathscr{G}|_{P}$. Any morphism $\phi: \mathscr{F}\to \mathscr{G}$ therefore gives a map $\phi_{p}: \mathscr{F}_{p}\to \mathscr{G}_{p}$. $$  [\mathcal{T}^{\mathrm{op}},\mathcal{C}] \stackrel{\mathrm{res}}{\longrightarrow} \mathrm{Psh}_{p}(X) \stackrel{\varinjlim }{\longrightarrow} \mathcal{C}.  $$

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

