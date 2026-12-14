---
tags:
  - category-theory
  - topology
---

We define a category $\mathsf{Top}$, whose objects are called topological spaces and morphisms between any two objects are known as continuous maps. 

#### The defining functors to $\mathsf{Set}$

From the category $\mathsf{Top}$, we have two key forgetful functors to $\mathsf{Set}$: $\mathfrak{S}$ and $\mathfrak{T}$. For any $X\in \mathrm{Obj}_{\mathsf{Top}}$, $\mathfrak{S}(X)$ just denotes the *underlying set* of the topological space $X$, and $\mathfrak{T}(X)$ denotes the *topology* of the space $X$, given on the set $\mathfrak{S}(X)$. We further say that if for $X,Y\in \mathrm{Obj}_{\mathsf{Top}}$, we have $\mathfrak{S}(X)=\mathfrak{S}(Y)$ and $\mathfrak{T}(X)=\mathfrak{T}(Y)$, then necessarily $X=Y$.

Regarding how these functors transform the morphisms, $\mathfrak{S}$ is covariant and send the "continuous map" $f:\mathcal{X}\to \mathcal{Y}$ to the corresponding set-function $\mathfrak{S}(f):\mathfrak{S}(\mathcal{X})\to \mathfrak{S}(\mathcal{Y})$.
We say that two morphisms $f,g:\mathcal{X}\to \mathcal{Y}$ are equal, $f=g$, if and only if $\mathfrak{S}(f)=\mathfrak{S}(g)$.
On the other hand, $\mathfrak{T}$ is contravariant. In particular, if $\mathfrak{Pre}:\mathsf{Set}\to \mathsf{Set}$ be the functor sending $X\mapsto \mathcal{P}(X)$ and $(f:X\to Y)\mapsto(f^{-1}:\mathcal{P}(Y)\to \mathcal{P}(X))$, i.e. if $\mathfrak{Pre}$ extracts the pre-image function from any set function, then $$  \mathfrak{T}(f) = \varphi \iff \varphi(V)= (\mathfrak{Pre}\,\mathfrak{S}f) \,(V) ,\, \forall V\in \mathfrak{T}(\mathcal{Y}). $$
This automatically gives use the restriction on the definition of continuous functions that we see, saying $f$ *is continuous if and only if preimage of every open set is open*.

#### Spaces built on the same set

Further on, from $\mathsf{Set}$ there is a functor to a certain collection of subcategories of $\mathsf{Top}$, namely, for any set $X\in \mathrm{Obj}_{\mathsf{Set}}$, there is a subcategory $\mathsf{Top}(X)$ of $\mathsf{Top}$ such that for all $\mathcal{X}\in \mathrm{Obj}_{\mathsf{Top}(X)}$, $\mathfrak{S}(\mathcal{X})=X$. In other words, $\mathsf{Top}(X)$ is the category of topological spaces built on the set $X$.
Similarly, for any set-function $f:X\to Y$, we have the category $\mathsf{Top}(f)$ as a subcategory of $\mathsf{Top}$ such that for any objects $\mathcal{X},\mathcal{Y}\in \mathrm{Obj}_{\mathsf{Top}(f)}$ and morphism $\varphi\in \mathrm{Hom}(\mathcal{X},\mathcal{Y})$, exactly of the following is true: 
$$  \begin{align}
1. & \mathfrak{S}(\mathcal{X})=X,\mathfrak{S(\mathcal{Y})}=Y, & \text{and } & \mathfrak{S}(\varphi) =f. \\
2. & \mathfrak{S}(\mathcal{X})=\mathfrak{S(\mathcal{Y})}=X, & \text{and } &  \forall \mathcal{Z}\in \mathrm{Obj}_{\mathsf{Top}(f)}: \mathfrak{S}(\mathcal{Z})=Y,\text{ and} \\
 &  &  & \forall \chi\in \mathrm{Hom}(\mathcal{X},\mathcal{Z}), \psi\in \mathrm{Hom}(\mathcal{Y},\mathcal{Z}), \\
 &  &  &  \quad \quad \quad \quad \quad \chi = \psi\circ \varphi. \\
3. & \mathfrak{S}(\mathcal{X})=\mathfrak{S(\mathcal{Y})}=Y, & \text{and } &  \forall \mathcal{Z}\in \mathrm{Obj}_{\mathsf{Top}(f)}: \mathfrak{S}(\mathcal{Z})=X,\text{ and} \\
 &  &  & \forall \chi\in \mathrm{Hom}(\mathcal{Z},\mathcal{X}), \psi\in \mathrm{Hom}(\mathcal{Z},\mathcal{Y}), \\
 &  &  &  \quad \quad \quad \quad \quad \psi = \varphi \circ \chi.
\end{align}  $$
The set-theoretic interpretation of this would be that we are considering a space of all possible topologies on $X$ and $Y$ that make $f$ continuous, and feature all other endomorphisms such that all diagrams commute.

##### Comparison of topologies on the same set

We wish to categorise the concept of fineness of different topologies on the same space.

>[!definition]+ Finer and coarser topologies
>Given a set $X$, we form the following category: $\mathsf{Top}(X,\mathrm{id})$. Objects are all topological spaces on $X$, i.e. if $\mathcal{X}\in \mathrm{Obj}_{\mathsf{Top}(X,\mathrm{id})}$ then $\mathfrak{S}(\mathcal{X})=X$, and all morphisms are continuous functions on the identity map $\mathrm{id}$ of $X$, i.e. if $f\in \mathrm{Hom}(\mathcal{X},\mathcal{Y})$ then $\mathfrak{S}(f)=\mathrm{id}$.
>We say that a topology $\mathcal{T'}$ is *finer* than $\mathcal{T}$, and $\mathcal{T}$ is *coarser* than $\mathcal{T'}$ if there are $\mathcal{X'},\mathcal{X}\in \mathrm{Obj}_{\mathsf{Top}(X,\mathrm{id})}$ such that $\mathrm{Hom}(\mathcal{X'},\mathcal{X})\ne \emptyset$ and $\mathfrak{T}(\mathcal{X'})=\mathcal{T'}$ and $\mathfrak{T}(\mathcal{X})=\mathcal{T}$.
>
>Consequently, $\mathcal{X'}$ is said to *have a finer topology than* $\mathcal{X}$, and $\mathcal{X}$ is said to *have a coarser topology than* $\mathcal{X'}$.

