---
aliases:
  - Ideals
context:
  - "[[Abstract algebra]]"
  - "[[Ring theory]]"
tags:
  - algebra
  - abstract-algebra
  - ring-theory
---

## Definitions

>[!definition]+ Ideals
> Given a [[Ring#Unital rings|ring]] $R$, a *left-ideal* $I$ of $R$ is an additive subgroup $I\subseteq R$ such that for all $i\in I$ and $r\in R$, the *left-absorption* $ri\in I$ holds.
> Similarly, a *right-ideal* $J$ of $R$ is an additive subgroup such that for all $j\in J$ and $r\in R$, the *right-absorption* $rj\in J$ holds.
> We say that $I$ is a *both-sided ideal* (or just an *ideal*) of $R$ if and only if $I$ is both a left-ideal and a right-ideal of $R$.

>[!remark]- Notation and semantics
> Ideals are usually denoted $I,J$ or by lowercase fraktur e.g. $\mathfrak{a},\mathfrak{b},\mathfrak{m},\mathfrak{n},\mathfrak{p}$.
> Ideals are usually not subrings. There is also an analogous concept of an ideal of a non-unital ring for which ideals are subrings with absorption. Left-ideal, right-ideal, and both-sided ideal are the same entity for a commutative ring.

>[!definition]+ Prime ideals
> An ideal $\mathfrak{p}\subseteq R$ is *prime* if $R /\mathfrak{p}$ (the [[#Quotient rings|quotient]]) has no [[Ring#^333f9c|zerodivisors]]. When $R$ is a commutative ring, prime ideals are defined as ideals $\mathfrak{p}$ such that $R /\mathfrak{p}$ is an [[Ring#Integral domains|integral domain]].

>[!definition]+ Maximal ideals
> An ideal $\mathfrak{m}\subseteq R$ is maximal if and only if $R /\mathfrak{m}$ is a [[Algebraic structures#Division ring|division-ring]]. When $R$ is commutative, maximal ideals are defined as ideals $\mathfrak{m}$ such that $R /\mathfrak{m}$ is a [[Algebraic structures#Field|field]].

### The lattice of ideals

>[!definition]+ Set of ideals
> Given a unital ring $R$, the set $\mathcal{I}(R)$ denotes the lattice of all (both-sided) ideals of $R$.
> 

>[!proposition]+ Lattice of ideals
> The set $\mathcal{I}(R)$ of all ideals of a ring $R$ is poset under inclusion and is a complete modular lattice.

>[!proof]-
> Since $\mathcal{I}(R)\subseteq \mathcal{P}(R)$ is a subset, it is a poset under the same inclusion order.
> >[!claim]+
> > The poset $\mathcal{I}(R)$ is a complete lattice with join and meet given by sum and intersection respectively: $$  \bigvee_{\alpha\in\Lambda} I_{\alpha} = \sum_{\alpha\in\Lambda}I_{\alpha}\quad \text{and}\quad \bigwedge_{\alpha\in\Lambda} I_{\alpha}=\bigcap_{\alpha\in\Lambda} I_{\alpha}.   $$
> 
> >[!proof]-
> > Suppose $J_{1}\subseteq I_{\alpha}\subseteq J_{2}$ for all $\alpha\in\Lambda$. Then $\sum I_{\alpha}\subseteq J_{2}$ and $J_{1}\subseteq\bigcap I_{\alpha}$ as subgroups of $R$. Now we prove that these are also ideals of $R$.
> > If $i\in \bigcap I_{\alpha}$ and $r\in R$, then $i\in I_{\alpha}$ for all $\alpha\in\Lambda$ and hence $ir,ri\in I_{\alpha}$ for all $\alpha\in\Lambda$. Therefore $ir,ri\in \bigcap I_{\alpha}$. So $\bigcap I_{\alpha}$ is an ideal of $R$.
> > If $i\in \sum I_{\alpha}$ then there are finitely many $\alpha_{1},\dots,\alpha_{n}\in\Lambda$ with $i_{\alpha_{k}}\in I_{\alpha_{k}}$ for all $k$ such that $i=\sum i_{\alpha_{k}}$. If $r\in R$ then $$  ir=\sum i_{\alpha_{k}}r \in \sum I_{\alpha}\quad \text{and}\quad ri = \sum ri_{\alpha_{k}}\in \sum I_{\alpha}.  $$
> > Therefore $\sum I_{\alpha}$ is also an ideal. <p align="Right">$\blacksquare$</p>
> 
> >[!claim]+
> > This lattice $\mathcal{I}(R)$ is modular, i.e. if $I\subseteq J\in \mathcal{I}(R)$ then for all $M\in \mathcal{I}(R)$, $$  I+(M\cap J) = (I+M) \cap J.  $$
> 
> >[!proof]+
> 
> This shows that $\mathcal{I}(R)$ is a complete modular lattice for every unital ring $R$. <p align="Right">$\blacksquare$</p>

>[!definition]+ Spectra of a ring
> The set of all prime ideals of a ring $R$ is a 

## Quotient rings

>[!proposition]+ Quotient rings
> Let $R$ be a ring and let $I\subseteq R$ be a (both-sided) ideal. Then there is a ring structure on the quotient group $R /I$ such that the projection $R\twoheadrightarrow R /I$ is a ring homomorphism.

>[!proof]+
> Since $I\subseteq R$ is a subgroup, the projection is a group homomorphism. We show that the multiplication induced by it on $R/I$ is well-defined. The operation is given by $[a][b]\coloneqq[ab]$. We show that if $[a]=[a']$ and $[b]=[b']$ then $[ab]=[a'b']$. Indeed there are $i_{1},i_{2}\in I$ such that $a'=a+i_{1}$ and $b'=b+i_{2}$. Then $$  a'b'= (a+i_{1})(b+i_{2}) = ab+ai_{2}+bi_{1}+i_{1}i_{2}.  $$
> Here $ai_{2}+bi_{1}+i_{1}i_{2}\in I$ since $I$ is an ideal of $R$. Therefore $[a'b']=[ab]$.
> 
> This operation the clearly makes $\pi: R\twoheadrightarrow R /I$ a homomorphism since $\pi(e)$ is the identity in $R/I$ and $\pi(ab)=\pi(a)\pi(b)$ by the definition of the operation. Moreover, distribution and associativity come for free. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Kernels and ideals
> For every homomorphism $\varphi: R\to S$, the kernel $\mathrm{ker}(\varphi)\subseteq R$ is an ideal, and for every ideal $I\subseteq R$ there is a homomorphism $f$ with $\mathrm{dom}(f)=R$ such that $\mathrm{ker}(f)=I$.

>[!proof]-
> A ring homomorphism is also a homomorphism of Abelian groups, so $\mathrm{ker}(\varphi)$ is a subgroup of $R$, and for all $r\in R$ and $x\in \mathrm{ker}(\varphi)$, we see that $$  \varphi(ri) = \varphi(r) \varphi(x) = 0 = \varphi(x) \varphi(r) =\varphi(xr) ,  $$
> so $rx,xr\in \mathrm{ker}(\varphi)$. Therefore $\mathrm{ker}(\varphi)$ is an ideal of $R$.
> 
> For each ideal $I\subseteq R$ and the quotient $\pi: R\twoheadrightarrow R /I$, we have $I=\mathrm{ker}(\pi)$. <p align="Right">$\blacksquare$</p>

### Ideals as submodules

^c8c87a

>[!proposition]+ Ideals are submodules
> 1. Any unital ring $R$ is a left- and right-[[Module|module]] over itself.
> 2. Every left-ideal is a left-submodule of $R$, and every left-submodule of $R$ is a left-ideal of $R$.
> 3. Every right-ideal is a right-submodule of $R$, and every right-submodule of $R$ is a right-ideal of $R$.
> 4. If $I$ is an ideal (both-sided) of $R$ then $R /I$ is both a left and right $R$-module, and is precisely the quotient module of $R$ and $I$.
> 5. If $R$ is commutative then $R/I$ is an $R$-algebra.

>[!proof]-
> 1. Left and right multiplication by each element gives an Abelian endomorphism of $R$, since multiplication is distributive. This gives us homomorphisms $R\to \mathrm{End}_{\mathsf{Ab}} (R)$ and $R^{\mathrm{op}}\to \mathrm{End}_{\mathsf{Ab}} (R)$, making $R$ a left and right $R$-module.
> 2. Every left-ideal $I$ is a subgroup of $R$, and the absorption law gives us that $I$ is closed under the action (left-multiplication) of $R$. Therefore, $I$ is an $R$-module.
> 3. Similarly, a right-ideal $J$ is a subgroup of $R$ and is closed under the action (right-mutliplication) of $R$, making it a right $R$-module, i.e. $R^{\mathrm{op}}$-module.
> 4. If $I\subseteq R$ is an ideal then $R /I$ is a ring and hence we have the left and right multiplications $\frac{R}{I}\to \mathrm{End}_{\mathsf{Ab}} \left( \frac{R}{I} \right)$ and $\left( \frac{R}{I} \right)^{\mathrm{op}}\to \mathrm{End}_{\mathsf{Ab}} \left( \frac{R}{I} \right)$. Composing them with the projection $R\twoheadrightarrow R /I$ or $R^{\mathrm{op}}\twoheadrightarrow(R /I)^{\mathrm{op}}$ we obtain the required $R$-modules. These are indeed the quotient modules, since the action is given by $$  r\cdot [a] = [r\cdot a]\quad \text{and}\quad [a] \cdot r= [a\cdot r] .   $$
> 5. If $R$ is commutative then so is $R /I$, so $Z(R /I)=R /I$, and the image of the projection $R\twoheadrightarrow R /I$ is the centre $Z(R /I)$. This turns $R /I$ into an $R$-algebra, and the underlying $R$-module is the same quotient module $R /I$ because the action is the same (multiplication). <p align="Right">$\blacksquare$</p>

>[!theorem]+ Isomorphism theorems
> 1. For every ring homomorphism $\varphi: R\to S$, the image $\mathrm{im}(\varphi)\subseteq S$ is a subring and we have $$  R /\mathrm{ker}(\varphi)\cong \mathrm{im}(\varphi) .  $$
> 2. If $I\subseteq R$ is an ideal then there is an order isomorphisms between ideals of $R /I$ and ideals of $R$ containing $I$.

>[!proof]+
> 1. We explicitly construct a map $\tilde{\varphi}: R /\operatorname{ker}(\varphi)\to \operatorname{im}(\varphi)$ given by $[r]\mapsto \varphi(r)$. This map is well-defined since if $[r]=[s]$ then $\varphi(r-s)=0$ so $\varphi(r)=\varphi(s)$. Moreover this is injective since if $\varphi(r)=\varphi(s)$ then $[r]=[s]$. This is also surjective since for all $\varphi(r)\in \operatorname{im}(\varphi)$, we have $\tilde{\varphi}[r]=\varphi(r)$. Therefore $\tilde{\varphi}$ is an isomorphism.

---

>[!definition]+ Coprime ideals
> Two ideals $\mathfrak{a}$ and $\mathfrak{b}$ of a ring $R$ are *coprime* if $\mathfrak{a}+\mathfrak{b}=R$.

Evidently, $\mathfrak{a}$ and $\mathfrak{b}$ are coprime if there are $x\in \mathfrak{a}$ and $y\in \mathfrak{b}$ such that $x+y=1$.

>[!proposition]+ Product and intersection
> For a pairwise coprime set $\left\{ \mathfrak{a}_{i} \right\}_{i=1}^{n}$ of ideals of $R$, the product equals the intersection: $$  \prod_{i=1}^{n} \mathfrak{a}_{i} = \bigcap_{i=1}^{n} \mathfrak{a}_{i}.  $$

>[!proof]+
> If $\mathfrak{a}+\mathfrak{b}=R$, then there are $a\in \mathfrak{a}$ and $b\in \mathfrak{b}$ such that $a+b=1$. Let $x\in \mathfrak{a}\cap \mathfrak{b}$. Then $$  x = (a+b) x = ax+bx \in \mathfrak{a}\mathfrak{b}.  $$
> We now proceed by induction. If $\left\{ \mathfrak{a}_{i} \right\}$ are pairwise coprime, with $\bigcap_{i\ne j} \mathfrak{a}_{i}=\prod_{i\ne j} \mathfrak{a}_{i}$ for all $j\in \left\{ 1,\dots,n \right\}$. Let $x\in \mathfrak{a}_{1}\cap\dots \cap \mathfrak{a}_{n}$. Let $a\in \mathfrak{a}_{1}$ and $b\in \mathfrak{a}_{n}$ such that $a+b=1$. Then $x\in \mathfrak{a}_{2}\dots \mathfrak{a}_{n}$, so $ax\in \prod \mathfrak{a}_{i}$ and $x\in \mathfrak{a}_{1}\dots \mathfrak{a}_{n-1}$ so $bx\in \prod \mathfrak{a}_{i}$. Therefore $$  x = (a+b) x = ax+bx \in \prod_{i=1}^{n} \mathfrak{a}_{i}.  $$ <p align="Right">$\blacksquare$</p>

>[!corollary]+ For two ideals
> If $\mathfrak{a}$ and $\mathfrak{b}$ are ideals of $R$ and $\mathfrak{a}+\mathfrak{b}=R$ then $\mathfrak{a}\mathfrak{b}=\mathfrak{a}\cap \mathfrak{b}$.

>[!theorem]+ Chinese Remainder Theorem
> Let $\mathfrak{a}_{1},\dots,\mathfrak{a}_{n}$ be ideals of a commutative ring $A$. Let the map $$  \varphi: A \to \prod_{i=1}^{n} A /\mathfrak{a}_{i}   $$
> be the product of the quotient maps $A\twoheadrightarrow A /\mathfrak{a}_{i}$.
> 1. The map $\varphi$ is injective if and only if $\bigcap \mathfrak{a}_{i}=0$.
> 2. The map $\varphi$ is surjective if and only if the ideals $\left\{ \mathfrak{a}_{i} \right\}$ are pairwise coprime.

>[!proof]+
> 1. We know that $\operatorname{ker}(A\twoheadrightarrow A /\mathfrak{a}_{i})=\mathfrak{a}_{i}$. If $x\in \operatorname{ker}(\varphi)$ then $x\in \operatorname{ker}(\pi_{j}\circ\varphi)$ for all $j\in \left\{ 1,\dots,n \right\}$ where $\pi_{j}: \prod A /\mathfrak{a}_{i}\twoheadrightarrow A /\mathfrak{a}_{j}$ are the projections. Therefore we have $$  x\in \operatorname{ker}(\pi_{j}\circ \varphi)= \operatorname{ker}(A \twoheadrightarrow A /\mathfrak{a}_{j}) = \mathfrak{a}_{j},\quad \forall j\in \left\{ 1,\dots ,n \right\} , $$
>    so $x\in \operatorname{ker}(\varphi)$ if and only if $x\in \bigcap \mathfrak{a}_{i}$, hence $\operatorname{ker}(\varphi)=\bigcap \mathfrak{a}_{i}$, so $\varphi$ is injective if and only if $\bigcap \mathfrak{a}_{i}=0$.
> 2. ($\quad\Longrightarrow\quad$) Suppose $\varphi$ is surjective. For each $i$, there is $x_{i}\in A$ such that $\varphi(x_{i})=e_{i}$, so $1-x_{i}\in\mathfrak{a}_{i}$ and $x_i \in \mathfrak{a}_{j}$ for all $j\ne i$. Therefore $1=(1-x_{i})+x_{i}\in\mathfrak{a}_{i}+\mathfrak{a}_{j}$ for all $i\ne j$, so the ideals $\left\{ \mathfrak{a}_{i} \right\}$ are pairwise coprime.
>    ($\quad\Longleftarrow\quad$) Let $\left\{ \mathfrak{a}_{i} \right\}$ be pairwise coprime. We know that $\left\{ e_{i} \right\}_{i=1}^{n}$ generates $\prod A /\mathfrak{a}_{i}$ as an $A$-module. Let $j\in \left\{ 1,\dots,n \right\}$. For all $i\ne j$, there is $u_{ij}\in \mathfrak{a}_{i}$ and $v_{ij}\in \mathfrak{a}_{j}$ such that $u_{ij}+v_{ij}=1$. Let $x_{i}=\prod_{i\ne j}v_{ij}=\prod_{i\ne j}(1-u_{ij})$. We see that $x_{i}-1\in \mathfrak{a}_{i}$ and $x_{i}\in \mathfrak{a}_{j}$ for all $j\ne i$. Therefore $\varphi(x_{i})=e_{i}$. Then for any $(a_{1},\dots,a_{n})\in \prod A /\mathfrak{a}_{i}$, we see that $$  \varphi\left( \sum a_{i}x_{i} \right) = (a_{1},\dots ,a_{n}) ,  $$
>    so $\varphi$ is surjective. <div style="text-align: right;"> Q.E.D.  </div>

>[!corollary]+ Chinese Remainder Theorem
> If $\left\{ \mathfrak{a}_{1},\dots,\mathfrak{a}_{n} \right\}$ are pairwise coprime ideals in $R$, then $$  \frac{A}{\mathfrak{a}_{1}\cdots \mathfrak{a}_{n}} \cong_{\mathsf{Rng}} \frac{A}{\mathfrak{a}_{1}}\times \cdots \times \frac{A}{\mathfrak{a}_{n}}.  $$

