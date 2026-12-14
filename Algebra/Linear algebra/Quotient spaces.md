---
context:
  - "[[Linear algebra]]"
tags:
  - algebra
  - linear-algebra
---
Every vector space is an Abelian group, and therefore we can form the quotient group modulo any subgroup of it. Reintroducing the scalar multiplication, we can show that this quotient is a vector space if and only if the quotienting subgroup is also a subspace.

>[!definition]+ Quotient space
> Given a vector space $V$ over $\mathbb{F}$ and a [[Subspaces|subspace]] $U$ of it, the *quotient space* $V/U$ is defined as the quotient group along with the operations:
> $$  [x]+[y] \coloneqq [x+y] \quad \text{and}\quad \lambda [x]\coloneqq [\lambda x],\quad \forall x,y\in V, \lambda\in \mathbb{F},  $$
> along with the canonical quotient map $\pi_{U}:V\twoheadrightarrow V/U$ with $\pi_{U}:x\mapsto[x]$.

>[!proposition]+ Existence and universality of quotient
> For a vector space $V$ over $\mathbb{F}$, and a subspace $U$, the quotient space $V/U$ as defined above is a vector space over $\mathbb{F}$ and $\pi_{U}$ is an epimorphism.
> Moreover, for any linear map $T:V\to W$ such that $U\subseteq \mathrm{ker}(T)$, there is a unique map $\tilde{T}:V/U\to W$ such that $T=\tilde{T}\circ\pi_{U}$.

>[!proof]-
> First we show that the operations are well-defined and $V/U$ is a vector space under them.
> >[!proof]-
> > Suppose $[x]=[w]$ and $[y]=[z]$. Then $x-w\in U$ and $y-z\in U$, so $$  (x-w)+(y-z) = (x+y)-(w+z)\in U,  $$
> > i.e. $[x+y]=[w+z]$, hence addition with $[x]+[y]\coloneqq[x+y]$ is well-defined.
> > Also $$  [x]=[y] \Rightarrow x-y\in U\Rightarrow \lambda x-\lambda y\in U\Rightarrow [\lambda x]=[\lambda y],  $$
> > So the scalar multiplication $\lambda[x]\coloneqq[\lambda x]$ is also well defined.
> > Commutativity, associativity follow directly from $V /U$ being an abelian quotient group. It is easy to show that scalar multiplication also behaves the same in quotient space. (Defining $\lambda[x]=[\lambda x]$ makes it visually obvious.) The additive identity is $[0]$, and for any $v\in V$, $-[v]=[-v]$. <p align="Right">$\blacksquare$</p>
> 
> For any $\mathbf{v}\in V /U$, there is $v\in V$ such that $\mathbf{v}=[v]$, i.e. $\pi_{U}(v)=\mathbf{v}$. So $\pi_{U}$ is surjective, i.e. epic. 
> >[!claim]+
> > For any linear map $T:V\to W$ with $U\subseteq \mathrm{ker}(T)$, there is a unique $\tilde{T}:V /U\to W$ such that $T=\tilde{T}\circ \pi_{U}$.
> 
> >[!proof]-
> > We construct such a map. Consider $\tilde{ T}:V /U\to W$ such that $\tilde{T}[v]\coloneqq Tv$. This is well-defined since if $[u]=[v]$ then $u-v\in U$, i.e. $Tu=Tv$, so $\tilde{T}[u]=\tilde{T}[v]$. This is linear as well since $$\tilde{T}([u]+\lambda[v])=\tilde{T}[u+\lambda v]=T(u+\lambda v)=Tu+\lambda Tv=\tilde{T}[u]+\lambda  \tilde{T}[v].$$
> > This map is unique, for if there are $\tilde{T},\tilde{S}:V /U\to W$ such that $\tilde{T}\circ\pi_{U}= \tilde{S}\circ\pi_{U}$, let $\varphi:V /U\to V$ be a [[Linear maps#^8bdd0f|right-inverse]] of $\pi_{U}$. Then we see that $$  \tilde{T} = \tilde{T}\circ \pi_{U}\circ \varphi = \tilde{S}\circ \pi_{U}\circ \varphi = \tilde{S}.  $$
> > So this map is unique as well. <p align="Right">$\blacksquare$</p>
> 
> This show that the universal mapping property of quotients holds for quotient spaces as well. <p align="Right">$\blacksquare$</p>

>[!theorem]+ First isomorphism theorem
> For a linear map $T:V\to W$, $$  V/\mathrm{ker}(T) \cong \mathrm{im}(T).  $$

>[!proof]+
> This is [[canonical decomposition]] for vector spaces. The quotient map 







### Finite dimensional vector spaces

>[!proposition]+ Dimension of quotient
> For finite dimensional $V$ and subspace $U$, $$  \mathrm{dim}(V/U) = \mathrm{dim}(V)-\mathrm{dim}(U).  $$

