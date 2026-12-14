---
tags:
  - topology
---
### Set-theoretic definitions 

>[!definition]+ Topology
> Given a set $X$, a *topology* on $X$ is a collection $\mathcal{T}\subseteq \mathcal{P}(X)$ such that:
> 1. $\emptyset,X\in \mathcal{T}$,
> 2. For any $\mathcal{S}\subseteq \mathcal{T}$, $\bigcup \mathcal{S}\in \mathcal{T}$,
> 3. For any **finite** $\mathcal{R}\subseteq \mathcal{T}$, $\bigcap \mathcal{R}\in \mathcal{T}$.

>[!definition]+ Topological space
>A *topological space* is a pair $(X,\mathcal{T})$ of a set $X$ and a topology $\mathcal{T}$ defined on it.

>[!definition]+ Open and closed set
>Given a topological space $(X,\mathcal{T})$, a subset $U\subseteq X$ is called *open* if $U\in \mathcal{T}$, and is called *closed* if $X\setminus U\in \mathcal{T}$.

>[!proposition]+ Closed sets
>In a topological space $(X,\mathcal{T})$,
>1. $\emptyset$ and $X$ are closed,
>2. Arbitrary intersection of closed sets is closed,
>3. Finite unions of closed sets are closed.

>[!proof]- 
>These are rather straightforward applications of the definitions.
>1. This is because $\emptyset=X\setminus X$, and $X=X\setminus \emptyset$.
>2. For any collection $\mathcal{S}$ of closed sets, the collection $\mathcal{S'}:=\{ X\setminus U\ |\ U\in \mathcal{S} \}$ is a collection of open sets, so $\bigcap \mathcal{S'}=\bigcap_{U\in \mathcal{S}}(X\setminus U)=X\setminus\left( \bigcup_{U\in \mathcal{S}}U \right)=X\setminus \bigcup \mathcal{S}$ is closed.
>3. With the same construction as above, finite union of closed sets is closed. <p align="Right">$\blacksquare$</p>

>[!remark]+ Defining properties
> A topology need not be defined in terms of open sets only. Any topology can be equally well defined by specifying the closed sets along with the finite union and arbitrary intersection axioms. 

It can be observed that by the definition of topology, $\emptyset,X\in \mathcal{T}$ are both closed and open. Sets which are both open and closed in a topology are called *clopen* sets.

### The poset of topologies

>[!definition]+ Discrete and indiscrete topology
> For any set $X$, there are always two topologies on $X$, namely $\left\{ \emptyset,X \right\}$, called the *indiscrete* or *trivial topology* and $\mathcal{P}(X)$, the power set, called the *discrete topology*.

>[!definition]+ Fineness
> Given two topologies $\mathcal{T},\mathcal{T'}$ on $X$, if $\mathcal{T}\subseteq \mathcal{T'}$, then $\mathcal{T}$ is said to be *coarser than* $\mathcal{T'}$ and $\mathcal{T'}$ is said to be *finer than* $\mathcal{T}$. 

^71bce1

[[Basis (topology)#^7e681e|This]] shows why finer topologies have "finer" bases.

>[!corollary]- Fineness order
> The fineness relation is of course a partial order, since it is just the subset inclusion. If $\mathcal{T}_{1}$ is finer than $\mathcal{T}_{2}$ and $\mathcal{T}_2$ is finer than $\mathcal{T}_{3}$ then necessarily $\mathcal{T}_{1}$ is finer than $\mathcal{T}_{3}$.

>[!definition]+ Poset of topologies
> Given a set $X$, the set $\mathrm{Top}(X)$ of all topologies on $X$ is partially ordered by the *fineness* (inclusion) relation. Moreover, the indiscrete topology $\mathcal{I}(X)$ is the coarsest and the discrete topology $\mathcal{D}(X)$ is the finest topology on $X$.

>[!definition]+ Finite complement topology
>Given a set $X$, if we define $$\mathcal{T_{f}}:=\{ U\subseteq X\ |\ U=\emptyset\ \text{or } X\setminus U \text{ is finite} \}.$$ This is called the *finite complement topology* (show that it really is a topology).

>[!proof]- 
> 1. Clearly $\emptyset\in \mathcal{T}_{f}$ and $X\in \mathcal{T}_{f}$, since $X\setminus X=\emptyset$ is finite.
> 2. If $\{ U_{i}\ |\ i\in I \}=: \mathcal{S}\subseteq \mathcal{T}_{f}$. If for each $U_{i}$, $X\setminus U_{i}$ is finite then $X\setminus \bigcup \mathcal{S}=\bigcap_{i\in I}(X\setminus U_{i})$ is an intersection of finite sets, therefore finite, so $\bigcup \mathcal{S}\in \mathcal{T}_{f}$.
> 3. By similar argument as before, since finite union of finite sets is finite, for a finite sub-collection $\mathcal{R}\subseteq \mathcal{T}_{f}$, $\bigcap \mathcal{R}\in \mathcal{T}_{f}$.
> This shows that $\mathcal{T}_{f}$ is also a topology. <p align="Right">$\blacksquare$</p>

### The category of topological spaces

>[!definition]+ The category $\mathsf{Top}$
> The [[Category|category]] $\mathsf{Top}$ has topological spaces as objects and morphisms are [[Continuous maps|continuous maps]] between spaces.

#### Terminal topologies in $\mathsf{Top}$

>[!definition]+ Terminal topologies
> Given a topological space $(X,\mathcal{T})$, sets $Z$ and $Y$, families of maps $\mathcal{F:=}\{ f_{\lambda}:X\to Y \}$ and $\mathcal{G}:=\{ g_{\alpha}:Z\to X \}$,
>- the *initial topology* $\mathcal{T}_{\mathcal{G}}$ on $Z$ with respect to the map-family $\mathcal{G}$ is the coarsest topology such that all maps in $\mathcal{G}$ are continuous, and
>- the *final topology* $\mathcal{T}_{\mathcal{F}}$ on $Y$ with respect to the map-family $\mathcal{F}$ is the finest topology such that all maps in $\mathcal{F}$ are continuous.

The *initial topological space* $(Y,\mathcal{T_{G}})$ and the *final topological space* $(Z,\mathcal{T}_{\mathcal{F}})$ are the initial and final objects in the categories $\mathsf{Top}_{Y,\mathcal{G}}^{X}$ and $\mathsf{Top}_{X}^{Z,\mathcal{F}}$, derived from $\mathsf{Top}$ naturally.

#### Operations on spaces

From given topological spaces, we can form new spaces by various operations, such as products, quotients, disjoint unions, gluings, etc.

##### Subspaces

>[!definition]+ Subspace
> Given topological space $X,\mathcal{T}$ and subset $A\subseteq X$, the *subspace* $(A,\mathcal{T'})$ is a subobject in $\mathsf{Top}$, with $\mathcal{T'}$ being the initial (coarsest) topology on $A$ making the *canonical inclusion* $j:A\hookrightarrow X$ continuous.

##### Product spaces

>[!definition]+ Product space
> Given topological spaces $\{ (X_{\alpha},\mathcal{T}_{\alpha}):\alpha\in\Lambda \}$, their *product space* $\left( \prod_{\alpha}X_{\alpha},\mathcal{T} \right)$ is their product in the category $\mathsf{Top}$, i.e. $\mathcal{T}$ being the initial topology on the cartesian product making the *canonical projections* $\left\{  \pi_{\lambda}:\prod_{\alpha}X_{\alpha}\twoheadrightarrow X_{\lambda}\mid \lambda\in\Lambda  \right\}$ continuous.

##### Quotient spaces

>[!definition]+ Quotient space
> Given topological space $(X,\mathcal{T})$ with equivalence $(\sim)$ on it, the *quotient space* $(X/\!\sim\,,\mathcal{T}_{\sim})$ has the final topology $\mathcal{T}_{\sim}$ on $X/\sim$ which makes the *canonical quotient map* $q:X\twoheadrightarrow X/\sim$ continuous.

##### Disjoint unions

>[!definition]+ Disjoint union
> Given topological spaces $(X_{\alpha},\mathcal{T}_{\alpha})$, their *disjoint union space* $(\coprod_{\alpha}X_{\alpha},\mathcal{T})$ is their coproduct in $\mathsf{Top}$, i.e. $\mathcal{T}$ being the final topology on the disjoint union $\coprod_{\alpha}X_{\alpha}$ making the *canonical inclusions* $\{ j_{\alpha}: X_{\alpha}\hookrightarrow\coprod_{\lambda}X_{\lambda}\mid \alpha\in\Lambda \}$ continuous.

##### Gluing

>[!definition]+ Gluing spaces
> Given topological spaces $(X_{0},\mathcal{T}_{0})$ and $(X_{1},\mathcal{T}_{1})$, subspace $(A,\mathcal{T'})$ of $(X_{0},\mathcal{T}_{0})$, and a *gluing map* $f:A\to X_{1}$, the *glued space* is given by 
> $$  X_{0}\sqcup _{f} X_{1}:= (X_{0}\sqcup X_{1})/\sim \quad\text{where}\quad \forall x\in A,\,x\sim f(x).  $$
> (And all other points are assumed to be reflexed only.)

