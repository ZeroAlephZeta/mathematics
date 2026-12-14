---
aliases:
  - linear map
context:
  - "[[Linear algebra]]"
wiki:
  - "[Wikipedia](https://en.wikipedia.org/wiki/Linear_map)"
  - "[nLab](https://ncatlab.org/nlab/show/linear+map)"
tags:
  - algebra
  - linear-algebra
---
>[!definition]+ Linear maps
> Given two [[Vector space|vector spaces]] $V,W$ over the same field $\mathbb{F}$, a *linear map* is a scaling preserving group homomorphism, i.e. a function $T:V\to W$ such that
> - $T(u+v)=T(u)+T(v)$, and
> - $T(\lambda v)=\lambda T(v)$, for all $u,v\in V$.
> 
> The set of all linear maps from $V$ to $W$ is denoted $\mathcal{L}(V,W)$, and that for maps $V$ to $V$ is denoted $\mathcal{L}(V)$.

>[!definition]+ Operators
> An *operator* on a vector space $V$ is a linear map $T:V\to V$.

>[!proposition]+ Identity map
> For any vector space $V$ over $\mathbb{F}$, the identity map $\mathrm{id}_{V}:V\to V$, denoted $I_{V}$ is linear.

>[!proof]-
> For any $u,v\in V$ and $\lambda\in \mathbb{F}$, $$  I_{V}(u+v) = u+v = I_{V}(u)+I_{V}(v) \quad \text{and}\quad I_{V}(\lambda v)=\lambda v= \lambda I_{V}(v).  $$
> Therefore the identity map is linear. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Composition
> The composition $T\circ S: U\to W$ of linear maps $S:U\to V$ and $T:V\to W$ is linear.

^fe869f

>[!proof]-
> Given linear maps $S: U\to V$ and $T:V\to W$, and $u,v\in U$, $\lambda\in \mathbb{F}$, note that $$  \begin{align}
(T\circ S)(u+v) = T(S(u+v)) = T(Su+Sv) & = TSu+TSv = (T\circ S)(u)+(T\circ S)(v), \\
(T\circ S)(\lambda v) = T(S(\lambda v)) = T(\lambda Sv)  & = \lambda TSv = \lambda (T\circ S)(v) .
\end{align} $$
> Therefore composition of linear maps is linear. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Category of vector spaces
> Given a field $K$, the class of vector spaces over $K$ and linear maps between them form a [[Linear algebra#The category of vector spaces|category]] $\mathsf{Vect}_{K}$.

>[!proposition]+ Zero maps to zero
> For a linear map $T:V\to W$, $T(0)=0$.

>[!proof]- 
> $$  T(0)= T(0+0) = T(0)+T(0) \Longrightarrow T(0)=0.  $$ <p align="Right">$\blacksquare$</p>

>[!proposition]- Finite linearity
> If $T:V\to W$ is linear then for any finite collection $\left\{ v_{1},\dots,v_{n} \right\}\subseteq V$ and $\left\{ \lambda_{1},\dots,\lambda_{n} \right\}\subseteq \mathbb{F}$, $$  T\left( \sum_{i=1}^{n} \lambda_i v_{i} \right) = \sum_{i=1}^{n} \lambda_{i}T(v_{i}).  $$

>[!proof]-
> We proceed by [[Principle of mathematical induction|strong induction]]. By the definition of a linear map we know that for any $v\in V$ and $\lambda\in \mathbb{F}$, $T(\lambda v)=\lambda T(v)$, and for any $v_{1},v_{2}\in V$ and $\lambda_{1},\lambda_{2}\in \mathbb{F}$, $$  T(\lambda_{1}v_{1}+\lambda_{2}v_{2}) = \lambda_{1}T(v_{1})+\lambda_{2}T(v_{2}).  $$
> Suppose the statement is true for all $k\in \mathbb{N}$ with $k<n$. Then for any $\left\{ v_{1},\dots,v_{n} \right\}\subseteq V$ and $\left\{ \lambda_{1},\dots,\lambda_{n} \right\}\subseteq \mathbb{F}$, since $\sum_{i=1}^{n-1}\lambda_{i}v_{i}\in V$, we have $$  T\left( \sum_{i=1}^{n} \lambda_{i}v_{I} \right)= T\left( \sum_{i=1}^{n-1} \lambda_{i}v_{i} + \lambda_{n}v_{n} \right) = \underset{ \text{by the case of }k=2 }{ T\left( \sum_{i=1}^{n} \lambda_{i}v_{i} \right) + \lambda_{n}T(v_{n}) } = \underset{ \text{by }k=n-1 }{ \sum_{i=1}^{n} \lambda_{i}T(v_{i}) } .  $$
> Therefore we conclude that the statement holds for all $n\in \mathbb{N}$. <p align="Right">$\blacksquare$</p>


#### Basis

>[!proposition]+ Basis map
> Given vector spaces $V$ and $W$ over $\mathbb{F}$, and basis $\mathcal{B}$ of $V$ and function $t:\mathcal{B}\to W$, there is a unique linear map $T:V\to W$ which agrees with $t:$ $T|_{\mathcal{B}}=t$.

^aa6072

>[!proof]- 
> Firstly we show that such a linear map exists by defining one and then show that this map is unique. Define $T:V\to W$ such that for all $v=\sum \alpha_{i}v_{i}\in V$, $Tv\coloneqq \sum \alpha_{i}w_{i}$, and indeed $T$ is linear and $Tv_{i}=w_{i}$ for all $i\in \left\{ 1,\dots,n \right\}$.
> 
> To prove uniqueness, we assume that there are two such linear maps $T,T':V\to W$ such that $Tv_{k}=T'v_{k}=w_{k}$ for all $k$. Now for any $v=\sum \alpha_{i}v_{i}\in V$, we see that $$  Tv = T\left( \sum_{i=1}^{n} \alpha_{i}v_{i} \right) = \sum_{i=1}^{n} \alpha_{i}Tv_{i} = \sum_{i=1}^{n} \alpha_{i}w_{i} = \sum_{i=1}^{n} \alpha_{i}T'v_{i} = T'\left( \sum_{i=1}^{n} \alpha_{i}v_{i} \right)= T'v.  $$
> Therefore $T=T'$, so this map is unique. <p align="Right">$\blacksquare$</p>

#### Monic, epic, and iso

>[!definition]+ Linear isomorphism
> $A$ linear map $T:V\to W$ is an *isomorphism* if there is a linear map $S:W\to V$ such that $$  S\circ T=I_{V} \quad \text{and}\quad T\circ S=I_{W}.  $$

^d3f026

>[!definition]+ Monomorphism
> A linear map $T:V\to W$ is *monic* or a *monomorphism* if for any linear map $S:M\to V$ from any vector space $M$, $$  T\circ S = 0 \Longrightarrow  S=0.  $$

^ef7a47

>[!corollary]- Categorical monomorphism
> The definition of monomorphism here is equivalent to that in $\mathsf{Vect}_{K}$, that $T$ is monic if $$  TS_{1}=TS_{2}\Longrightarrow S_{1}=S_{2} . $$

>[!definition]+ Epimorphism
> A linear map $T:V\to W$ is *epic* or an *epimorphism* if for any linear map $S:W\to M$, $$  S\circ T =0 \Longrightarrow S=0.  $$

^e0c742

>[!corollary]- Categorical monomorphism
> The definition of epimorphism here is equivalent to that in $\mathsf{Vect}_{K}$, that $T$ is epic if $$  S_{1}T=S_{2}T \Longrightarrow S_{1}=S_{2} . $$

>[!proposition]+ Invertibility of injective and surjective maps
> Injective linear maps have linear left-inverses and surjective linar maps have linear right-inverses.

^8bdd0f

>[!proof]- proof incomplete
>1. Suppose $T:V\to W$ is injective and let $\mathcal{B}$ 

>[!proposition]+ Monic and epic set maps
> A linear map $T:V\to W$ is monic if and only if it is an injective function and epic if and only if it is a surjective function.

^551b2b

>[!proof]- 
>1. ($\quad\Longrightarrow\text{ contrapositive}\quad$) Suppose $T$ is not injective. Then there is $v\ne 0\in V$ such that $Tv=0$. [[Linear maps#^008763|Therefore]] there is $0\ne\varphi:\mathbb{F}\to V$ such that $T\circ\varphi=0$, so $T$ is not monic.
>   ($\quad\Longleftarrow\text{ contrapositive}\quad$) Suppose $T$ is not monic. Then there is $f:M\to V$ such that $f\ne 0$ but $Tf=0$, so there is $m\in M$ such that $v=f(m)\ne 0$ but $Tv=Tf(m)=0$. So $T$ is not injective.
>2. ($\quad\Longrightarrow\quad$) Suppose for the sake of contradiction that $T$ is epic but not surjective, and $w\in W\setminus \mathrm{im}(T)$. Then [[Basis (linear algebra)#^a308d1|extend]] $\left\{ w \right\}$ to a basis $\mathcal{B}$ of $W$. Since $w\not\in \mathrm{im}(T)$, we see that $\mathrm{im}(T)\subseteq \mathrm{span}(\mathcal{B}\setminus \left\{ w \right\})$. Now consider the map $\omega :W\to \mathbb{F}$ [[Linear maps#^aa6072|defined by]] $\omega(w)=1$ and $\omega(b)=0$ for all $b\in \mathcal{B}\setminus \left\{ w \right\}$, so $\mathrm{ker}(\omega)=\mathrm{span}(\mathcal{B}\setminus\left\{ w \right\})$. Since $\omega \ne 0$ and $T$ is epic, necessarily $\omega T\ne 0$. But $\mathrm{im}(T)\subseteq \mathrm{ker}(\omega)$, so $\omega T=0$. ($\rightarrow\leftarrow$)
>   ($\quad\Longleftarrow\quad$) Suppose $T$ is surjective. And let $fT=0$ for some $f:W\to M$. Then for any $w\in W$, there is $v\in V$ such that $w=Tv$ and $f(w)=fT(v)=0$. So $f=0$ and $T$ is epic. <p align="Right">$\blacksquare$</p>

#### Spaces of maps: enrichment

>[!proposition]+ Linear maps form vector spaces
> The set $\mathcal{L}(V,W)$ is a vector space under the same addition and scalar multiplication as other functions.

^d74cfe

>[!proof]- 
> Firstly note that this is a subset of $W^V$, so we only need to satisfy the [[Subspaces#^4ff93e|subspace criterion]]. Note that if $S,T\in \mathcal{L}(V,W)$, then $S+T\in \mathcal{L}(V,W)$ given by $(S+T)(u+v)=S(u+v)+T(u+v)=(S+T)(u)+(S+T)(v)$, and that $(S+T)(\lambda v)=S(\lambda v)+T(\lambda v)=\lambda(S+T)(v)$. And also that $(\mu T)(u+v)=\mu \cdot T(u+v)=\mu T(u)+\mu T(v)=(\mu T)(u)+(\mu T)(v)$, and $\mu T(\lambda v)=\lambda(\mu T)(v)$. This guarantees that $\mathcal{L}(V,W)$ is a vector space. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Maps to and from fields
> For a vector space $V$ over $\mathbb{F}$, a map $T:\mathbb{F}\to V$ is either the zero map or is [[Linear maps#^ef7a47|monic]], and a map $S:V\to \mathbb{F}$ is either the zero map or is [[Linear maps#^e0c742|epic]].

>[!proof]- 
>1. ($\lnot Q\Rightarrow P$) Suppose $T:\mathbb{F}\to V$ is not monic, i.e. there is $f:M\to \mathbb{F}$ such that $f\ne 0$ but $Tf=0$. So there is $m\in M$ such that $f(m)\ne0$, and $T(f(m))=0$, so for any $\lambda\in \mathbb{F}$, $$  T(\lambda) = \frac{\lambda}{f(m)}T(f(m))=0 \Longrightarrow T=0.  $$
>   So $T$ is the zero map.
>2. ($\lnot P\Rightarrow Q$) Suppose $S:V\to \mathbb{F}$ is not the zero map, and let $f:\mathbb{F}\to M$ be a linear map such that $fS=0$. Then there is $v\in V$ such that $S(v)\ne 0$ but $f(S(v))=0$. Then for any $\lambda\in \mathbb{F}$, $$  f(\lambda) = \frac{\lambda}{S(v)}f(S(v))=0 \Longrightarrow f=0.  $$
>   So $S$ is epic. <p align="Right">$\blacksquare$</p>

>[!theorem]+ Representation of spaces
> For any vector space $V$ over $\mathbb{F}$, the following isomorphism holds: $$  \mathcal{L}(\mathbb{F},V)\cong V.  $$

^f662d2

>[!proof]- 
> Define $J:V\to \mathcal{L}(\mathbb{F},V)$ as follows: for all $v\in V$, define $(J_{v}:\lambda \mapsto\lambda v)\in \mathcal{L}(\mathbb{F},V)$, and define its inverse $J^{-1}:\mathcal{L}(\mathbb{F},V)$ by $J^{-1}(f)\coloneqq f(1)$ for all $f\in \mathcal{L}(\mathbb{F},V)$. We show that both are linear maps and are inverses of each other.
>- For $u,v\in V$ and $\lambda\in \mathbb{F}$ (using a rather cursed notation for maps), $$  J(u+\lambda v) = (\mu \mapsto \mu(u+\lambda v)) = (\mu \mapsto  u)+\lambda(\mu \mapsto  \mu v) = J(u)+\lambda J(v).  $$
>- For $f,g\in \mathcal{L}(\mathbb{F},V)$ and $\lambda\in \mathbb{F}$, $$  J^{-1}(f+\lambda g) = (f+\lambda g)(1) = f(1)+\lambda g(1) = J^{-1}(f)+\lambda J^{-1}(g).  $$
>- For $v\in V$, $$  J^{-1}J(v) = J^{-1}(\lambda \mapsto \lambda v) = (\lambda \mapsto \lambda v)(1) = v,  $$
>  and for $f\in \mathcal{L}(\mathbb{F},V)$, $$  JJ^{-1}(f) = J(f(1)) = (\lambda \mapsto \lambda f(1)=f(\lambda)) = f.  $$
>  
> Therefore $J$ and $J^{-1}$ are linear maps with $J^{-1}J=I_{V}$ and $JJ^{-1}=I_{\mathcal{L}(\mathbb{F},V)}$, so $V\cong\mathcal{L}(\mathbb{F},V)$. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Composition and evaluation
> For a linear map $T:V\to W$ over $\mathbb{F}$, if $\varphi \in \mathcal{L}(\mathbb{F},V)$ corresponds with $v\in V$, then $T\circ\varphi\in \mathcal{L}(\mathbb{F},W)$ corresponds with $Tv\in W$.

^008763

>[!corollary]+ Natural equivalence
> For any field $K$, the following [[Natural transformations#^707e34|natural isomorphism]] holds: $$  \mathrm{Hom}_{\mathsf{Vect}_{K}}(K,-) \cong \mathrm{id}_{\mathsf{Vect}_{K}}.  $$

>[!corollary]+ Span
> Image of a map from field in [[Span and independence#^ba3093|span]] of the corresponding vector, i.e. if $f\in \mathcal{L}(\mathbb{F},V)$ corresponds to $v\in V$, then $\mathrm{im}(f)=\mathrm{span}\left\{ v \right\}$.

>[!definition]+ Product of linear maps
>The *product* of two linear maps is defined as the composition of the two respective functions. So for any $T\in \mathcal{L}(V,W)$ and $S:W\to U$, we define $ST:V\to U$ by $(ST)(v)=S(T(v))$, for all $u\in V$.

^a5a3e8

>[!proposition]+ Properties
>1. **Associativity.** For maps $T_{1},T_{2},T_{3}$ between appropriate spaces, $(T_{1}T_{2})T_{3}=T_{1}(T_{2}T_{3}).$
>2. **Identity.** Given $T\in \mathcal{L}(V,W)$ and identities $I_{V}\in \mathcal{L}(V)$ and $I_{W}\in \mathcal{L}(W)$, $TI_{V}=I_{W}T=T.$
>3. **Distribution.** For $S,S_{1},S_{2}\in \mathcal{L}(U,V)$ and $T,T_{1},T_{2}\in \mathcal{L}(V,W)$, we have $T(S_{1}+S_{2})=(TS_{1})+(TS_{2})$ and $(T_{1}+T_{2})S=(T_{1}S)+(T_{2}S)$.

>[!proof]- 
> Trivial.<p align="Right">$\blacksquare$</p>

