---
context:
  - "[[Linear algebra]]"
tags:
  - algebra
  - linear-algebra
---
We have [[Linear maps#^f662d2|seen]] that $\mathcal{L}(\mathbb{F},V)\cong V$. The next fundamentally interesting thing to consider is $\mathcal{L}(V,\mathbb{F})$ and whether it is isomorphic to $V$ or not.

>[!definition]+ Dual space
> For a [[Vector space|vector space]] $V$ over [[Algebraic structures#Field|field]] $\mathbb{F}$, the *dual space* of $V$ is defined to be $V^{*}=\mathcal{L}(V,\mathbb{F})$, the space of all *linear functionals* on $V$.

>[!definition]+ Dual map
> For vector spaces $V,W$ over $\mathbb{F}$ and any linear map $T:V\to W$, the *dual map* of $T$ is defined as $$  T^{*}:W^{*}\to V^{*}\quad \text{by}\quad T^{*}(\varphi) \coloneqq  \varphi \circ  T,\; \forall \varphi\in W\to \mathbb{F}.  $$

>[!proposition]+ Contravariance and linearity
>1. For any vector space $V$, $I_{V}^{*}=I_{V^{*}}$.
>2. For vector spaces $U,V,W$ over the same field, and linear maps $S: U\to V$ and $T:V\to W$, $$  (TS)^{*} = S^{*}T^{*}.  $$
>3. For all $S,T\in \mathcal{L}(V,W)$, $(S+T)^{*}=S^{*}+T^{*}$.
>4. For all $T\in \mathcal{L}(V,W)$ and $\lambda\in \mathbb{F}$, $(\lambda T)^{*}=\lambda T^{*}$.

>[!proof]- 
> 1. For any $\varphi\in V^{*}$, note that $$  I^{*}_{V}(\varphi) = \varphi \circ I_{V} = \varphi.  $$
>    Therefore $I_{V}^{*}=I_{V^{*}}$.
> 2. For any $\varphi\in W^{*}$, $$  (TS)^{*}\varphi = \varphi \circ T\circ S = S^{*}(\varphi \circ T) = S^{*}T^{*}\varphi.  $$
>    Therefore $(TS)^{*}=S^{*}T^{*}$.
> 3. For any $\varphi\in W^{*}$, $$  (S+T)^{*}\varphi = \varphi \circ (S+T) = \varphi \circ S + \varphi \circ T = S^{*}(\varphi)+T^{*}(\varphi) = (S^{*}+T^{*})(\varphi).  $$
>    Therefore $(S+T)^{*}=S^{*}+T^{*}$.
> 4. For any $\varphi\in W^{*}$, $$  (\lambda T)^{*}\varphi = \varphi \circ (\lambda T) = \lambda \varphi \circ T= \lambda T^{*}(\varphi).  $$
>    Therefore $(\lambda T)^{*}=\lambda T^{*}$. <p align="Right">$\blacksquare$</p>



>[!proposition]+ Mono-epi duality
> For a linear map $T:V\to W$
> 1. $T$ is injective if and only if $T^{*}$ is surjective.
> 2. $T$ is surjective if and only if $T^{*}$ is injective.

>[!proof]- 
>1. ($\quad\Longrightarrow\quad$) Suppose $T:V\to W$ is injective. Then $T$ has a left-inverse $S:W\to V$. By contravariance, we see that $$  T^{*}S^{*} = (ST)^{*} = \mathrm{id}_{V}^{*} = \mathrm{id}_{V^{*}},  $$
>   so $T^{*}$ has a right-inverse $S^{*}$, and is surjective.
>   ($\quad\Longleftarrow\quad$) Suppose $T^{*}$ is surjective. Then for all $\psi\in V^{*}$ there is $\varphi\in W^{*}$ such that $\psi=\varphi \circ T$. Suppose for the sake of contradiction that $T$ is not injective and $0\ne v\in \mathrm{ker}(T)$. Choose $\psi\in V^{*}$ such that $\psi(v)=1$. Then $$  1 = \psi(v) = \varphi(T(v)) = 0,  $$ so $T$ is injective.
>
>2. ($\quad\Longrightarrow\quad$) Suppose $T:V\to W$ is surjective. Then $T$ has a right-inverse $S:W\to V$. By contravariance, we see that $$  S^{*}T^{*} = (TS)^{*} = \mathrm{id}_{V}^{*} = \mathrm{id}_{V^{*}},  $$
>   so $T^{*}$ has a left-inverse $S^{*}$, and is injective.
>   ($\quad\Longleftarrow\quad$) 

#### Subspaces of dual spaces

Given any linear map from $V$, there is a canonical way to get a linear map on $U$, by *restricting* the map, i.e. precomposing with the inclusion of $U$ into $V$. Similarly, there are ways to get "extend" a map from a subspace $U$ to a map from $V$, by first projecting $V$ onto $U$. Since any projection has to occur along a complement, say $U'$, we immediately see that if $f$ is the map from $U$ then $f'\coloneqq f\circ \pi_{U}^{U'}$ has $U'$ in the kernel. That is, extensions of maps require extending a complementary subspace into a kernel.

###### Annihilator

>[!definition]+ Annihilator
> Given space $V$ over $\mathbb{F}$ with subspace $U$, we define the *annihilator* of $U$ to be $$  U^{0}\coloneqq \left\{ \varphi\in V^{*}\mid U\subseteq \mathrm{ker}(\varphi) \right\}.  $$

