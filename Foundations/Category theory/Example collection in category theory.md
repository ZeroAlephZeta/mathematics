---
tags:
  - examples
  - category-theory
---

# [[Category|Categories]]

### Essential examples

#### 
##### Finite categories

There is an empty category $\emptyset$, which is, well, ***empty***.

There is a category of one object, $\mathsf{1}$ with only one object and just the identity morphism. 

```tikz
  \usepackage{tikz-cd}
\usepackage{amsmath}
\begin{document}
\begin{tikzpicture}[scale=1] % scale entire picture 2×
\node (A) at (0,0) {\Huge $*$};
\draw[->, line width=0.4mm] 
    (A) .. controls +(1,1) and +(1,-1) .. (A) 
    node[pos=0.55, right, font=\Large] {$\mathrm{id}$};
\end{tikzpicture}
\end{document}
```
There are also categories $\mathsf{2},\mathsf{3}$, etc. which have that number of objects and only the smallest commutative diagrams among them.

```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\begin{document}
\begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]
A \arrow[d] \\ B
\end{tikzcd}
\quad\quad
\begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]
A \arrow[r]\arrow[dr] & B \arrow[d] \\
 & C 
\end{tikzcd}
\end{document}
```


##### Discrete categories

A *discrete category* has only identity morphisms. It is equivalent to the class of objects, as it contains no other information other than that of the objects and their identity maps.

##### Order category

Given any ordered set $\Omega$ with order (reflexive and transitive relation) $\leq$ on it, (which might be anything from a pre-order to strict or total order) we define $\mathsf{Ord}_{\Omega}$ as a category, with objects being $\mathrm{Obj}_{\mathsf{Ord}_{\Omega}}:= \Omega$, and for any $\alpha,\beta\in \Omega$, we define the morphisms to be $$  \mathrm{Hom}(\alpha,\beta):= \begin{cases}
\{ (\alpha,\beta) \} & \text{if }\alpha\leq \beta \\
\emptyset  & \text{otherwise}
\end{cases}  $$

###### Category of ordinals

This is an order category $\mathsf{Ord}$ whose objects are ordinals and increasing maps between them. The object themselves are well-ordered sets, hence order categories.

##### Category of sets and set functions

The category $\mathsf{Set}$ has $\mathrm{Obj}_{\mathsf{Set}}$ being the class of all *sets* as in [[Zermelo–Fränkel set theory|ZFC]]. For any two objects (sets) $A,B$, $\mathrm{Hom}(A,B)$ is the set of all set-functions $f:A\to B$.

###### Category of finite sets

The category $\mathsf{fSet}$ is the category of all finite sets, a full subcategory of $\mathsf{Set}$. 

###### Category of finite ordinals

Finite ordinals make a category $\mathsf{finOrd}$ whose objects are finite ordinals $\left\{ 0,1,2,\dots \right\}$ and maps between them are maps.

#### Algebraic categories

##### Monoids: single object categories

Categories with a single objects are called *monoids*. The morphisms are the only things of importance there. In fact, the morphisms form a set with an associative binary operation (composition) with identity.
If we consider the subcategory with only automorphisms (isomorphisms) instead of all maps. we get a *group*, where each morphism (group element) has an inverse as well.

##### Category of groups

The category $\mathsf{Grp}$ has groups as objects and homomorphisms as morphisms.

##### Category of unital rings

The category $\mathsf{Ring}$ has unital rings as objects and ring homomorphisms as morphisms.

###### Category of non-unital rings

The category $\mathsf{Rng}$ contains general rings which do not necessarily have multiplicative identity. If $R$ has a multiplicative identity $1$, then for any homomorphism $f:R\to S$, we only require that $f(1)$ be an idempotent in $S$.

##### Category of vector spaces over given field

The category $\mathsf{Vect}_{K}$ has [[Linear algebra|vector spaces]] over the field $K$ as objects and linear maps as morphisms.
**Zero object.** The trivial space $\{ 0 \}$ is both the initial and the final object in $\mathsf{Vect}_{K}$.
**Forgetful functors.** The most natural forgetful functors from $\mathsf{Vect}_{K}$ are to $\mathsf{Ab}$, $\mathsf{Grp}$, and to $\mathsf{Set}$.

This category bears some peculiarities since $\mathcal{L}(V,W)\in \mathsf{Vect}_{K}$ for all $V,W\in \mathsf{Vect}_{K}$, where the underlying set of $\mathcal{L}(V,W)$ is $\mathrm{Hom}(V,W)$.

#### Geometric categories
##### Category of topological spaces

The category $\mathsf{Top}$ has topological spaces as objects and continuous maps as morphisms.

###### Category of pointed spaces

The category $\mathsf{Top}_{*}$ has pointed topological spaces $(X,x_{0})$ as objects and base-point preserving continuous maps as morphisms. That is, if $f:(X,x_{0})\to(Y,y_{0})$ then $f(x_{0})=y_{0}$.

###### Category of spaces under homotopy

The category $\mathsf{Toph}$ is has topological spaces and objects, and equivalence classes of continuous maps upto homotopy as morphisms.

We can go on constructing topological categories for Hausdorff, compact, etc. spaces endlessly. So we should stop somewhere.
