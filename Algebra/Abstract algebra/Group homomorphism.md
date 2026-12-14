---
context:
  - "[[Abstract algebra]]"
  - "[[Algebra/Abstract algebra/Group theory]]"
tags:
  - abstract-algebra
  - algebra
  - group-theory
---
>[!definition]+ Homomorphism
> A *group homomorphism* between two groups is a homomorphism between the underlying monoids, i.e. for groups $G$ and $H$, a *homomorphism* $\varphi:G\to H$ is a function $\varphi: G\to H$ such that for all $a,b\in G$, $\varphi(ab)= \varphi (a) \varphi(b)$ holds.

>[!definition]+ Endomorphism
> A homomorphism $\varphi: G\to G$ from a ggroup $G$ to itself is called an *endomorphism* of $G$.

>[!proposition]- Identity homomorphism
> For any group $G$, the identity map $\mathrm{id}_{G}:G\to G$ is a homomorphism.

>[!proof]-
> Note that for all $a,b\in G$, $$  \mathrm{id}_{G}(ab)=ab= \mathrm{id}_{G}(a)\mathrm{id}_{G}(b).  $$ <p align="Right">$\blacksquare$</p>

>[!proposition]- Composition
> For homomorphisms $\varphi: G\to H$ and $\psi:H\to K$, the compositon $\psi \circ\varphi:G\to K$ is a homomorphism as well.

>[!proof]-
> If $\varphi: G\to H$ and $\psi:H\to K$ are homomorphisms then we see that for all $a,b\in G$, $$  (\psi \circ \varphi)(ab) = \psi(\varphi(ab)) = \psi(\varphi(a)\varphi(b)) = \psi(\varphi(a))\psi(\varphi(b)) = (\psi \circ \varphi)(a)(\psi \circ \varphi)(b).  $$
> Therefore the composition $\psi \circ\varphi: G\to K$ is a homomorphism as well. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Mapping of identity and inverses
> For groups $G$ and $H$ and homomorphism $\varphi: G\to H$, 
>1. $\varphi(e_{G})=e_{H}$, and
>2. for all $g\in G$, $\varphi(g^{-1}) = \varphi(g)^{-1}$.

^7fd704

>[!proof]-
>1. Notice that $$  \varphi(e_{G})=\varphi(e_{G}e_{G})=\varphi(e_{G})\varphi(e_{G}), $$
>   so operating with $\varphi(e_{G})^{-1}$ we see that $\varphi(e_{G})=e_{H}$.
>2. Note that $$  \varphi(g)\varphi(g^{-1})=\varphi(gg^{-1})=\varphi(e_{G})=e_{H},  $$
>   so $\varphi(g^{-1}) = \varphi(g) ^{-1}$. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Zero object
> For any group $G$ there are unique homomorphisms $\epsilon: \left\{ e \right\}\to G$ and $\epsilon':G\to \left\{ e \right\}$ from and to the [[Group#^b045bf|trivial group]] $\left\{ e \right\}$.

>[!proof]-
>1. For any group $G$, we can construct a homomorphism $\epsilon : \left\{ e \right\}\to G$ defined by $\epsilon(e)\coloneqq e_{G}$. This is a homomorphism, since $\left\{ e \right\}$ is singleton and $$\epsilon(ee) = \epsilon(e) = e_{G} = e_{G} e_{G} = \epsilon(e) \epsilon(e).$$
>   This is a unique homomorphism, since $e$ is the identity in $\left\{ e \right\}$, so for any homomorphism $\varphi: \left\{ e \right\}\to G$, it is necessary that $\varphi(e)=e_{G}$ so $\varphi=\epsilon$.
>2. We know that there is only one function $\epsilon':G\to \left\{ e \right\}$, i.e. the constant function. We show that this is a homomorphism. For any $a,b\in G$, $$  \epsilon'(ab) = e = ee = \epsilon'(a)\epsilon'(b).  $$ <p align = "Right" > $\blacksquare$ </p>


## Mono, epi, and iso

>[!definition]+ Isomorphism
> A homomorphism $\varphi: G\to H$ is an *isomorphism* if there is a homomorphism $\psi:H\to G$ such that $\psi \circ\varphi=\mathrm{id}_{G}$ and $\varphi \circ\psi=\mathrm{id}_{H}$.

>[!definition]+ Automorphism
> An *automorphism* is an endomorphic isomorphism, i.e. it is an isomorphism $\varphi: G\to G$.

>[!definition]+ Monomorphism
> A homomorphism $\varphi: G\to H$ is *monic* or a *monomorphism* if it is *left-cancellable*, i.e. for all homomorphisms $\alpha_{1}, \alpha_{2} :Z\to G$ from a group $Z$, $$  \varphi \circ \alpha_{1} = \varphi \circ \alpha_{2} \quad \Rightarrow \quad   \alpha_{1}=\alpha_{2} . $$

^4d749a

>[!definition]+ Epimorphism
> A homomorphism $\varphi: G\to H$ is *epic* or a *epimorphism* if it is *right-cancellable*, i.e. for all homomorphisms $\alpha_{1}, \alpha_{2} :H\to Z$ to a group $Z$, $$   \alpha_{1}\circ \varphi =  \alpha_{2}\circ \varphi \quad \Rightarrow \quad   \alpha_{1}=\alpha_{2} . $$

^f9c7e4

>[!proposition]+ Monic and epic set maps
> A homomorphism $\varphi: G\to H$ is monic if and only if it is injective and is epic if and only if it is surjective.

>[!proof]-
> >[!proof]-
> > ($\quad\Longrightarrow\; \text{contrapositive}\quad$) Suppose $\varphi: G\to H$ is not injective, say $\varphi(a)=\varphi(b)$ for $a\ne b\in G$. We see that $\langle ab ^{-1} \rangle\leq \mathrm{ker}(\varphi)$. Consider $\alpha_{1},\alpha_{2}:\langle ab ^{-1} \rangle\to G$ given by $$  \alpha_{1}(x) = x\in G\quad \text{and}\quad \alpha_{2}(x)=e_{G}\in G, \quad \forall x\in \langle ab ^{-1} \rangle .  $$
> > Then clearly $\alpha_{1}\ne \alpha_{2}$, but for all $x\in \langle ab ^{-1} \rangle$, $(\varphi \circ\alpha_{1})(x)=e_{H}=(\varphi \circ\alpha_{2})(x)$, so $\varphi \circ\alpha_{1}=\varphi \circ\alpha_{2}$.
> > ($\quad\Longleftarrow\; \text{contrapositive}\quad$) Suppose $\varphi: G\to H$ is not monic, say there are $\alpha_{1},\alpha_{2}:Z\to G$ such that $\alpha_{1}\ne \alpha_{2}$ but $\varphi \circ \alpha_{1}=\varphi \circ \alpha _{2}$. Then there is $z\in Z$ such that $\alpha_{1}(z)\ne\alpha_{2}(z)\in G$ but $\varphi(\alpha_{1}(z)) = \varphi(\alpha_{2}(z))$. This shows that $\varphi$ is not injective. <p align="Right">$\blacksquare$</p>
> 
> This shows that a homomorphism is monic if and only if it is injective. 
> >[!proof]-
> > ($\quad\Longrightarrow\quad$) #d 
> > ($\quad\Longleftarrow\quad$) Suppose $\varphi: G\to H$ is surjective, and let $\alpha_{1},\alpha_{2}:H\to Z$ be homomorphisms such that $\alpha_{1}\ne \alpha_{2}$, i.e. there is $h\in H$ such that $\alpha_{1}(h)=\alpha_{2}(h)$. Since $\varphi$ is surjective, there is $g\in G$ such that $\varphi(g)=h$, so $\alpha_{1}(\varphi(g))\ne \alpha_{2}(\varphi(g))$, i.e. $\alpha_{1}\circ\varphi\ne \alpha_{2}\circ\varphi$. Therefore $\varphi$ is epic. <p align="Right">$\blacksquare$</p>
> 
> This shows that a homomorphism is epic if and only if it is surjective. <p align="Right">$\blacksquare$</p>

