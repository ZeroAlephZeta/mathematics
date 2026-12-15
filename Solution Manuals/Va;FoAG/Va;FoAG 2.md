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

### Exercise 2.1.B. *For those with differential geometric background*

Show that $\mathfrak{m}_{p} /\mathfrak{m}_{p}^{2}$ is the cotangent space at $p$ of whatever manifold we are taking the sheaf on.

##### Solution

---

## Section 2.2. Definition of sheaf and presheaf

### Exercise 2.2.A. *For category-lovers*

Given any topological space $X$, we have a “category of open sets” (Example 1.1.9), where the objects are the open sets and the morphisms are inclusions. Verify that the data of a presheaf is precisely the data of a contravariant functor from the category of open sets of $X$ to the category of sets.

##### Solution

Let $\mathcal{T}$ be the category of open sets of the space $X$. We interpret the morphisms as the inclusion maps of open sets.

Let $\mathscr{F}$ be a presheaf on $X$. Then for each $U\in \mathcal{T}$, i.e. $U\subseteq X$ open we have a set $\mathscr{F}(U)$, and for each inclusion $U\hookrightarrow V$ in $\mathcal{T}$, we have $\mathrm{res}_{V,U}:\mathscr{F}(V)\to \mathscr{F}(U)$, the restriction map. The data of the properties these data have to satisfy tell us that the identity $\mathrm{id}_{U}:U\hookrightarrow U$ gives us the identity restriction, i.e. $\mathrm{res}_{U,U}=\mathrm{id}_{\mathscr{F}(U)}$, and that the composition of two inclusions is sent to the composition of the restrictions. So we obtain a (contravariant) functor $\mathscr{F}: \mathcal{T}^{\mathrm{op}}\to \mathsf{Set}$ such that $U$ is sent to $\mathscr{F}(U)$ and inclusions $U\hookrightarrow V$ are sent to restrictions $\mathrm{res}_{V,U}$.

Now given any functor $F:\mathcal{T}^{\mathrm{op}}\to \mathsf{Set}$, for each open set $U$ we obtain a set $F(U)$ and for each inclusion $U\hookrightarrow V$ we obtain a surjection $F_{V,U}:F(V)\to F(U)$, such that the identity inclusion gives the identity and composition of inclusions gives us the composition of the surjections. This gives us a presheaf on $X$ if we take the restriction maps $\mathrm{res}_{V,U}$ to be these surjections $F_{V,U}$.

---

### Exercise 2.2.B. *Unimportant*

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
2. 

---

### Exercise 2.2.E *Constant Sheaves*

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

2. A topological group $Y$ is a group object in $\mathsf{Top}$. Therefore $\mathrm{Hom}_{\mathsf{Top}}(-, Y)$ is a group-valued functor. Since it is contravariant and representable, it is a sheaf of groups.

---

### Exercise 2.2.H *Pushforward Sheaf*

Suppose $\pi: X\to Y$is a continuous map, and $\mathscr{F}$ is a presheaf on $X$. Then define a presheaf $\pi_{*}\mathscr{F}$ on $Y$ by $\pi_{*}\mathscr{F}(V)=\mathscr{F}(\pi ^{-1}(V))$, where $V$ is an open subset of $Y$. Show that $\pi_{*}\mathscr{F}$ is a presheaf on $Y$, and is a sheaf if $\mathscr{F}$ is.

##### Solution

If $\pi:X\to Y$ is continuous and $\mathcal{T}_{X}$ and $\mathcal{T}_{Y}$ are the topologies (as categories), then the preimage map $\pi ^{-1}$ gives a functor $\pi ^{-1}:\mathcal{T}_{Y}\to \mathcal{T}_{X}$. Moreover, by the properties of preimages, this functor preserves limits and colimits, i.e. intersections and unions in topologies. Therefore the functor $\pi_{*}\mathscr{F}$, which is just the composed functor $\mathscr{F}\circ \pi ^{-1}$ is not just a presheaf but also a sheaf (since it preserves the same kind of colimits that $\mathscr{F}$ preserves).

---

### Exercise 2.2.I *Pushforward induces maps of stalks*

Suppose $\pi: X\to Y$ is a continuous map, and $\mathscr{F}$ is a sheaf of sets (or rings or $A$-modules) on $X$. If $\pi(p)=q$, describe the natural morphism of stalks $(\pi_{*}\mathscr{F})_{q}\to \mathscr{F}_{p}$.

##### Solution

We consider the following mapping: for each equivalence class $[s,V]\in (\pi_{*}\mathscr{F})_{q}$, we have $s\in \mathscr{F}(\pi ^{-1}(V))$. So we map $[s,V]$ to $[s,\pi ^{-1}(V)]$. This is independent of the choice of representative because if $(s_{1},V_{1})\sim(s_{2},V_{2})$, then there is $V$ such that $s_{1}|_{V}=s_{2}|_{V}$. This means $s_{1}|_{\pi ^{-1}(V)}=s_{2}|_{\pi ^{-1}(V)}$ as well, so $(s_{1},\pi ^{-1}(V_{1}))\sim(s_{2},\pi ^{-1}(V_{2}))$.

---

### Exercise 2.2.J

If $(X,\mathscr{O}_{X})$ is a ringed space and $\mathscr{F}$ is an $\mathscr{O}_{X}$-module, describe how for each $p\in X$, $\mathscr{F}_{p}$ is an $\mathscr{O}_{X,p}$-module.

##### Solution

---

## Section 2.3. Morphisms of presheaves and sheaves

### Exercise 2.3.A *Morphisms of Sheaves Induce Morhpisms of Stalks*

If $\psi: \mathscr{F}\to \mathscr{G}$ is a morphism of presheaves on $X$, and $p\in X$, describe an induced morphism of stalks $\phi_{p}: \mathscr{F}_{p}\to \mathscr{G}_{p}$.

##### Solution

Let $\mathcal{T}$ be the topology on $X$ and let $P\coloneqq{\left\{ p \right\}}^{\downarrow}$ be the open sets containing $p$. For this inclusion functor ${\left\{ p \right\}}^{\downarrow}\hookrightarrow\mathcal{T}$ there is a corresponding restriction functor $$\mathrm{Psh}(X)\twoheadrightarrow\mathrm{Psh}_{p}(X)\quad \text{and}\quad \mathrm{Sh}(X) \twoheadrightarrow \mathrm{Sh}_{p}(X) .$$
Note that $\mathrm{Psh}(X)$ could be $[\mathcal{T}^{\mathrm{op}},\mathcal{C}]$ for any appropriate category $\mathcal{C}$, and similarly, $\mathrm{Sh}(X)$ is just a full subcategory of $\mathrm{Psh}(X)$. Moreover, $\mathrm{Psh}_{p}(X)$ is just $[P^{\mathrm{op}},\mathcal{C}]$. The image of $\mathrm{Sh}(X)$ under the restriction functor is precisely $\mathrm{Sh}_{p}(X)$. Therefore the colimit functor $\mathrm{colim}_{P}: \mathrm{Psh}_{p}(X)\to \mathcal{C}$ also restricts to $\mathrm{colim}_{P}:\mathrm{Sh}_{p}(X)\to \mathcal{C}$.

If $\mathscr{F},\mathscr{G}\in \mathrm{Psh}(X)$, then $\mathscr{F}_{p}=\varinjlim \mathscr{F}|_{P}$ and $\mathscr{G}_{p}=\varinjlim\mathscr{G}|_{P}$. Any morphism $\phi: \mathscr{F}\to \mathscr{G}$ therefore gives a map $\phi_{p}: \mathscr{F}_{p}\to \mathscr{G}_{p}$. $$  [\mathcal{T}^{\mathrm{op}},\mathcal{C}] \stackrel{\mathrm{res}}{\longrightarrow} \mathrm{Psh}_{p}(X) \stackrel{\varinjlim }{\longrightarrow} \mathcal{C}.  $$

---

### Exercise 2.3.B

Suppose $\pi: X\to Y$ is a continuous map of topological spaces. Show that pushforward gives a functor $\pi_{*}: \mathsf{Set}_{X}\to \mathsf{Set}_{Y}$. Here $\mathsf{Set}$ can be replaced by other categories.

##### Solution

Follows from [[#Exercise 2.2.H *Pushforward Sheaf*|this solution]].

---

### Exercise 2.3.C *Important: Sheaf $\mathcal{Hom}$*

Suppose $\mathscr{F}$ and $\mathscr{G}$ are two sheaves of sets on $X$. (In fact, it will suffice that $\mathscr{F}$ is a presheaf.) Let $\mathcal{Hom}(\mathscr{F},\mathscr{G})$ be the collection of data $$  \mathcal{Hom}(\mathscr{F},\mathscr{G}) (U) \coloneqq \mathrm{Hom}_{\mathrm{Sh}(U) }(\mathscr{F}|_{U}, \mathscr{G}|_{U}) .  $$
Show that this is a sheaf of sets on $X$. This sheaf is called "sheaf $\mathcal{Hom}$". It will be clear from your construction that, like $\mathrm{Hom}$, $\mathcal{Hom}$ is a contravariant functor in its first argument and a covariant functor in its second argument.

$$  -\otimes \mathscr{F} \dashv \mathcal{Hom}(\mathscr{F},-)   $$

##### Solution

Note that for $W\subseteq U$ and $\mathscr{F}$ on $X$, we have $\mathscr{F}|_{U}(W)=\mathscr{F}(W)$. For $V\subseteq U$, define the restriction $\mathrm{Hom}(\mathscr{F}|_{U}, \mathscr{G}|_{U})\to\mathrm{Hom}(\mathscr{F}|_{V}, \mathscr{G}|_{V})$ by $$  \phi \mapsto \phi^{V}\coloneqq \left\{ \phi_{W} \mid W\subseteq V \right\}.  $$
This essentially chooses a subfamily from the family $\phi=\left\{ \phi_{W}\mid W\subseteq U \right\}$. This shows that the restrictions commute appropriately, making $\mathcal{Hom}(\mathscr{F},\mathscr{G})$ a presheaf on $X$. Now given any cover $\left\{ U_{i} \right\}_{i\in I}$ of $U$, we want to establish a bijection (of sets) $$  \mathrm{Hom}(\mathscr{F}|_{U}, \mathscr{G}|_{U})\cong \varprojlim \mathrm{Hom}(\mathscr{F}|_{U_{i}}, \mathscr{G}|_{U_{i}}) = \left\{ (\varphi_{i})_{i\in I} \mid \varphi_{i}^{U_{i}\cap U_{j}}=\varphi_{j}^{U_{i}\cap U_{j}},\; \forall i,j\in I  \right\} .  $$
Let this bijection send $(\varphi_{i})_{i\in I}$ to $\varphi=\left\{ \varphi_{V} \mid V\subseteq U \right\}$, with $\varphi_{V}$ defined as follows.
From the given conditions, we have $(\varphi_{i,U_{i}\cap V})_{i\in I}$ such that the restrictions to the intersection coincide, i.e. $$  \varphi_{i,U_{i}\cap U_{j}\cap V}^{U_{i}\cap U_{j}}=\varphi_{j,U_{i}\cap U_{j}\cap V}^{U_{i}\cap U_{j}},\quad \forall i,j\in I,  $$
gluing how? #d

---

### Exercise 2.3.D *Unimportant: Reality Check*

1. If $\mathscr{F}$ is a sheaf of sets on $X$, then show that $\mathcal{Hom}(\underline{1},\mathscr{F})\cong\mathscr{F}$, where $\underline{1}$ is the constant sheaf with values in the one-element set $1$.
2. If $\mathscr{F}$ is a sheaf of Abelian groups on $X$, then show that $\mathcal{Hom}_{\mathsf{Ab}_{X}}(\underline{\mathbb{Z}}, \mathscr{F})\cong\mathscr{F}$.
3. If $\mathscr{F}$ is an $\mathscr{O}_{X}$-module, then show that $\mathcal{Hom}_{\mathscr{O}_{X}}(\mathscr{O}_{X}, \mathscr{F})\cong\mathscr{F}$.

##### Solution

1. We want to show that $\mathrm{Hom}_{}(\underline{1}|_{U}, \mathscr{F}|_{U})\cong\mathscr{F}(U)$, naturally in $U$. Natural transformations from $\underline{1}|_{U}$ boil down to families of maps $1\to \mathscr{F}(W)$ for each $W\subseteq U$. Paired with the naturality condition, we see that a map $1\to \mathscr{F}(W)$ is determined by a map $1\to \mathscr{F}(U)$ and the restriction $\mathscr{F}(U)\to \mathscr{F}(W)$. Therefore these natural transformations directly correspond to elements of $\mathscr{F}(U)$. Explicitly, this bijection is given by $\alpha \mapsto \alpha_{U}(\ast)$ where $1=\left\{ \ast \right\}$.
   We obtain naturality by noticing that one side of the equation is $\mathrm{res}_{U,V}(\alpha_{U}(\ast))$ while the other side is $\alpha_{V}^{V}(\ast)$. These are in fact equal: $$  \alpha_{V}^{V}(\ast) = \alpha_{V}(\ast) = \mathrm{res}_{U,V}(\alpha_{U}(\ast) ) .   $$
2. Again, natural transformations from $\underline{\mathbb{Z}}$ are uniquely determined by maps $\mathbb{Z}\to \mathscr{F}(W)$ for each $W\subseteq U$, and these maps are also determined by the maps $\mathbb{Z}\to \mathscr{F}(U)$ and the corresponding restrictions. And $\mathrm{Hom}_{\mathsf{Ab}}(\mathbb{Z}, G)\cong G$. Again, the isomorphism is given by $\alpha \mapsto\alpha_{U}(1)$.
   We obtain naturality by noticing that $$  \alpha_{V}^{V}(1) =\alpha_{V}(1) =\mathrm{res}_{U,V}(\alpha_{U}(1) ) .  $$
3. #d 

---

