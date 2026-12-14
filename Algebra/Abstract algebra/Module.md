---
context:
  - "[[Abstract algebra]]"
tags:
  - abstract-algebra
  - algebra
---
## Definitions

>[!definition]+ Module
> Given a [[Ring#Unital rings|ring]] $R$, a *module over $R$* or an *$R$-module* $M$ is an [[Abelian group]] $M$ with an action of $R$, i.e. a ring homomorphism $R\to \mathrm{End}_{\mathsf{Ab}} (M)$ to the [[Ring#Endomorphism rings|endomorphism ring]]. In other words, we have an operation $R\times M\to M$ such that
> 1. for all $m\in M$, $1m=m$;
> 2. for all $r\in R$ and $m,n\in M$, $r(m+n)=rm+rn$; and
> 3. for all $r,s\in R$, and $m\in M$, $(r+s)m=rm+sm$.

>[!remark]+ Zero module
> The trivial (Abelian) group $\left\{ 0 \right\}$ is a module over every ring since $\mathrm{End}_{\mathsf{Ab}} \left\{ 0 \right\}=\left\{ 0 \right\}$, the zero ring, which is terminal in $\mathsf{Ring}$.

>[!definition]+ Linear maps
> Given a (unital) ring $R$ and $R$-modules $M$ and $N$, an *$R$-linear map* or *$R$-module homomorphism* $f: M\to N$ is a function such that for all $m,m'\in M$ and $r\in R$, we have $$  f(m+m') =f(m) +f(m') \quad \text{and}\quad f(rm)=rf(m) .   $$

>[!proposition]+ Basic results
> Let $R$ be a ring with $R$-modules $M,N,P$, and $R$-linear $f:M\to N$ and $g:N\to P$.
> 1. The identity $\mathrm{id}_{M}:M\to M$ is $R$-linear and $g\circ f:M\to P$ is $R$-linear.
> 2. The unique maps $0\to M$ and $M\to 0$ are $R$-linear.
> 3. The set of $R$-linear maps $\mathrm{Hom}_{R}(M, N)$ is an Abelian group.
> 4. If $R$ is commutative then $\mathrm{Hom}_{R}(M, N)$ is naturally an $R$-module.

>[!proof]-
> 1. For all $m,m'\in M$ and $r\in R$ we have $$  \mathrm{id}_{M}(m+m') =m+m'=\mathrm{id}_{M}(m) + \mathrm{id}_{M}(m') \quad \text{and}\quad \mathrm{id}_{M}(rm) = rm = r \mathrm{id}_{M}(m) ,   $$
>    so $\mathrm{id}_{M}$ is $R$-linear and moreover, $$  gf(m+m') =g(f(m) +f(m') ) = gf(m) +gf(m') \quad \text{and}\quad gf(rm)= g(rf(m) ) =rgf(m) ,    $$
>    so $gf=g\circ f$ is $R$-linear.
> 2. We see that $\mathbf{0}: 0\to M$ is $R$-linear because $\mathbf{0}(0+0)=0=\mathbf{0}(0)+\mathbf{0}(0)$ and $\mathbf{0}(r 0)=0=r\mathbf{0}(0)$. Also $\mathbf{0}:M\to0$ is $R$-linear because $\mathbf{0}(m+m')=0=\mathbf{0}(m)+\mathbf{0}(m')$ and $\mathbf{0}(r m)=0=r \mathbf{0}(m)$.
> 3. We define pointwise addition on $\mathrm{Hom}_{R}(M, N)$ as the operation of an Abelian group. For $f,g\in \mathrm{Hom}_{R}(M, N)$ we define $(f+g):m \mapsto f(m)+g(m)$, and notice that $\mathbf{0}+f=f+\mathbf{0}=f$ and $(-f): m\mapsto -f(m)$ satisfies $f+(-f)=\mathbf{ 0}$.
> 4. With the given Abelian operation, we define the pointwise action as follows: for all $f\in \mathrm{Hom}_{R}(M, N)$ and $r\in R$, define $(rf):m\mapsto rf(m)$. This is $R$-linear since for all $m,m'\in M$ and $s\in R$ we have $$  (rf) (m+sm') = rf(m+sm') = rf(m) +rs f(m') = (rf) (m) + s (rf) (m') .   $$
>    We notice that $1 f=f$, for all $f,g\in \mathrm{Hom}_{R}(M, N)$, we have $$  [r(f+g) ] (m) = r (f+g) (m) =r(f(m) +g(m) ) =rf(m) +rg(m) =(rf+rg) (m) ,    $$
>    and for all $r,s\in R$ we have $$  [(r+s) f] (m) =(r+s) f(m) =rf(m) +s f(m) = (rf+s f) (m) .   $$
>    Therefore $\mathrm{Hom}_{R}(M, N)$ is indeed an $R$-module under this action. <p align="Right">$\blacksquare$</p>

>[!definition]+ Monomorphism and epimorphism
> Given $R$-modules $M$ and $N$, an $R$-linear map $f:M\to N$ is a *monomorphism* if $f$ is left-cancellable, i.e. for any $R$-module $P$ and $g_{1},g_{2}: P\to M$, if $f\circ g_{1}=f\circ g_{2}$ then $g_{1}=g_{2}$.
> An $R$-linear map $f:M\to N$ is called an *epimorphism* if $f$ is right-cancellable, i.e. for any $R$-module $P$ and $g_{1},g_{2}: P\to M$, if $g_{1}\circ f=g_{2}\circ f$ then $g_{1}=g_{2}$.

>[!definition]+ Isomorphism
> Given $R$-modules $M$ and $N$, an $R$-linear map $f$ is an *isomorphism* if there is $R$-linear $g:N \to M$ such that $g\circ f=\mathrm{id}_{M}$ and $f\circ g=\mathrm{id}_{N}$.

### Submodules and quotients

>[!definition]+ Submodule
> Given a ring $R$ and an $R$-module $M$, a *submodule* $N\hookrightarrow M$ is an Abelian subgroup $N\subseteq M$ which is an $R$-module such that the inclusion $N\hookrightarrow M$ is $R$-linear.

>[!definition]+ Quotient module
> Given an $R$-module $M$ and submodule $N$, the *quotient module* $M /N$ is the quotient group with the following $R$-module structure: $$  \forall [m] \in M /N, \,r\in R,\quad r[m] \coloneqq [rm].   $$
> This is well-defined since if $[m]=[n]$ then $[rm]=[r n]$.

>[!definition]+ Kernel and image
> For $R$-modules $M,N$ and $R$-linear $f: M\to N$, the *kernel of $f$* is $$  \mathrm{ker}(f)\coloneqq f^{-1}\left\{ 0 \right\} = \left\{ m\in M\mid f(m) =0 \right\}, $$
> along with the inclusion map $\iota: \mathrm{ker}(f)\hookrightarrow M$. The *image of $f$* is $$  \mathrm{im}(f) =f(M) =\left\{ f(m) \mid m\in M \right\}.  $$

>[!definition]+ Cokernel and coimage
> For $R$-modules $M,N$ and $R$-linear $f:M\to N$, the *cokernel of $f$* is $$  \mathrm{coker}(f) \coloneqq N /\mathrm{im}(f),  $$
> along with the projection map $\pi:N\twoheadrightarrow\mathrm{coker}(f)$. The *coimage of $f$* is $$  \mathrm{coim}(f) \coloneqq M /\mathrm{ker}(f).  $$

>[!proposition]+ Monomorphism and epimorphism
> Let $M,N$ be $R$-modules with $f:M\to N$ $R$-linear. The following are equivalent:
> 1. $\mathrm{ker}(f)=0$;
> 2. $f$ is injective;
> 3. $f$ is a monomorphism.
> 
> The following also are equivalent:
> 1. $\mathrm{coker}(f)=0$;
> 2. $f$ is surjective;
> 3. $f$ is an epimorphism.

>[!proof]-
> ($1\iff 2$) If $m\ne n\in M$ and $f(m)=f(n)$, then $m-n\ne 0$ and $f(m-n)=0$ i.e. $m-n\in \mathrm{ker}(f)$, so $\mathrm{ker}(f)\ne 0$. If $\mathrm{ker}(f)\ne 0$ then there is $m\ne 0$ such that $f(m)=0=f(0)$, so $f$ is not injective.
> ($1\iff 3$) If $\mathrm{ker}(f)=0$ and $f\circ g_{1}=f\circ g_{2}$, i.e. $f\circ(g_{1}-g_{2})=\mathbf{0}$, then we see that $\mathrm{im}(g_{1}-g_{2})\subseteq \mathrm{ker}(f)$, so $g_{1}-g_{2}=\mathbf{0}$, hence $g_{1}=g_{2}$. If $\mathrm{ker}(f)\ne 0$ then we have two maps $\iota:\mathrm{ker}(f)\hookrightarrow M$ and $\mathbf{0}: \mathrm{ker}(f)\to M$ such that $f\circ\iota=f\circ \mathbf{0}$ and $\iota \ne\mathbf{0}$.
> 
> ($1\iff 2$) If $\mathrm{coker}(f)=0$ then $0\cong N /\mathrm{im}(f)$ so $f$ is surjective with $N=\mathrm{im}(f)$. If $f$ is surjective then $\mathrm{im}(f)=N$ so $\mathrm{coker}(f)=N /\mathrm{im}(f)=0$.
> ($1,2\iff 3$) If $\mathrm{coker}(f)=0$ and $g_{1}\circ f=g_{2}\circ f$ then $(g_{1}-g_{2})\circ f=\mathbf{0}$, so $N=\mathrm{im}(f)\subseteq \mathrm{ker}(g_{1}-g_{2})$, so $g_{1}-g_{2}=\mathbf{0}$, i.e. $g_{1}=g_{2}$. If $\mathrm{coker}(f)\ne 0$ then we have $\pi:N\twoheadrightarrow\mathrm{coker}(f)$ and $\mathbf{0}:N\to \mathrm{coker}(f)$ such that $\pi \circ g=\mathbf{0}\circ g= \mathbf{0}$ with $\pi\ne \mathbf{0}$. <p align="Right">$\blacksquare$</p>

