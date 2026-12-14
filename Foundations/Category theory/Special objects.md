---
tags:
  - foundations
  - category-theory
---

## Special morphisms

#### Invertible morphisms

>[!definition]+ Isomorphism
> In a category $\mathsf{C}$, a morphism $(f:A\to B)\in \mathrm{Mor}_{\mathsf{C}}$ is an *isomorphism* if there is $(g:B\to A)\in \mathrm{Mor}_{\mathsf{C}}$ such that $$  gf=\mathrm{id}_{A} \quad \text{and}\quad fg=\mathrm{id}_{B}.  $$
> 
> If there is an isomorphism between $A,B\in \mathsf{C}$, then we say that $A$ and $B$ are *isomorphic*, denoted $A\cong_{\mathsf{C}} B$.

>[!proposition]+ Equivalence
> The isomorphism relation $(\cong_{\mathsf{C}})$ is an equivalence on $\mathrm{Obj}_{\mathsf{C}}$.

>[!proof]-
>- Notice that $\mathrm{id}_{X}:X\to X$ is an isomorphism for any $X\in \mathsf{C}$. Therefore $X\cong_{\mathsf{C}}X$.
>- If there is isomorphism $f:A\to B$ then there is isomorphism $g:B\to A$, hence if $A\cong_{\mathsf{C}}B$ then $B\cong_{\mathsf{C}}A$.
>- If there are isomorphisms $f:A\to B$ and $g:B\to C$ with inverses $f':B\to A$ and $g':C\to B$, then $gf:A\to C$ is an isomorphism with inverse $f'g':C\to A$. So if $A\cong_{\mathsf{C}}B\cong_{\mathsf{C}}C$ then $A\cong_{\mathsf{C}}C$.
>
>Therefore for any category $\mathsf{C}$, the isomorphism relation $(\cong_{\mathsf{C}})$ is an equivalence. <p align="Right">$\blacksquare$</p>

>[!definition]+ Left and right invertibility
> A morphism $f:A\to  B$ is *left-invertible* if there is $f':B\to A$ such that $f'f=\mathrm{id}_{A}$, and a morphism $g:A\to B$ is *right-invertible* if there is $g':B\to A$ such that $gg'=\mathrm{id}_{B}$.

>[!proposition]+ Uniqueness
> Inverses are unique, i.e.
>- If $f_{1},f_{2}:B\to A$ are inverses of isomorphism $f:A\to B$ then $f_{1}=f_{2}$.
>- If $g_{1}:B\to A$ is a left-inverse and $g_{2}:B\to A$ is a right-inverse of $g:A\to B$ then $g_{1}=g_{2}$, and $g$ is an isomorphism.

>[!proof]-
>- Notice that $$  f_{1}=f_{1}\mathrm{id}_{B}=f_{1}ff_{2}=\mathrm{id}_{A}f_{2}=f_{2}. $$
>- Again notice that $$  g_{1}=g_{1}\mathrm{id}_{B}=g_{1}gg_{2}=\mathrm{id}_{A}g_{2}=g_{2}.  $$
>So let $g_{1}=g_{2}=g^{-1}$, and observe that $gg^{-1}=\mathrm{id}_{B}$ and $g^{-1}g=\mathrm{id}_{A}$, so $g$ is an isomorphism. <p align="Right">$\blacksquare$</p>

>[!remark]- Notation
> Therefore we use the notation $f^{-1}$ for the inverse of an isomorphism $f$.

>[!remark]- Non-unique inverses
> In general, only left-invertible and only right-invertible morphisms do not have unique left and right inverses.

#### Monics and epics

>[!definition]+ Monomorphism
> In a category $\mathsf{C}$, a morphism $f\in \mathrm{Mor}_{\mathsf{C}}$ is *monic* if for any composable $\alpha_{1},\alpha_{2}\in \mathrm{Mor}_{\mathsf{C}}$, $$  f\alpha_{1}=f\alpha_{2}\Longrightarrow \alpha_{1}=\alpha_{2}.  $$

>[!definition]+ Epimorphism
> In a category $\mathsf{C}$, a morphism $g\in \mathrm{Mor}_{\mathsf{C}}$ is *epic* if for any composable $\beta_{1},\beta_{2}\in \mathrm{Mor}_{\mathsf{C}}$, $$  \beta_{1}g=\beta_{2}g\Longrightarrow \beta_{1}=\beta_{2}.  $$

>[!proposition]+ Invertibles
> A left-invertible morphism is monic, and a right-invertible morphism is epic.

>[!proof]-
> Suppose $f:A\to B$ has left-inverse $f':B\to A$. Then for composable $\alpha_{1},\alpha_{2}$, if $f\alpha_{1}=f\alpha_{2}$, then $$  \alpha_{1}=\mathrm{id}_{A}\alpha_{1}= f'f\alpha_{1}=f'f\alpha_{2}=\mathrm{id}_{A}\alpha_{2}=\alpha_{2} . $$
> So $f$ is monic.
> 
> Suppose $g:A\to B$ has right-inverse $g':B\to A$. Then for composable $\beta_{1},\beta_{2}$, if $\beta_{1}g=\beta_{2}g$, then $$  \beta_{1}=\beta_{1}\mathrm{id}_{B}=\beta_{1} gg'=\beta_{2}gg'=\beta_{2}\mathrm{id}_{B}=\beta_{2}.  $$
> So $g$ is epic. <p align="Right">$\blacksquare$</p>

## Special objects

#### Terminal objects

>[!definition]+ Terminal object
> In a category $\mathsf{C}$,
>- an *initial object* is some $I\in \mathsf{C}$ such that for any $X\in \mathsf{C}$, there is a unique $i_{X}:I\to X$,
>- a *final object* is some $F\in \mathsf{C}$ such that for any $X\in \mathsf{C}$, there is a unique $f_{X}:X\to F$,
>- a *terminal object* is either an initial or a final object,
>- a *zero object* is an object which is both initial and final.

>[!proposition]+ Terminal objects are isomorphic
> All initial objects in a category are canonically isomorphic (i.e. with unique isomorphisms) and all final objects are canonically isomorphic.

>[!proof]-
> Let $I,J\in \mathsf{C}$ be both initial objects. Then there are unique maps $f:I\to J$, $g:J\to I$, $\mathrm{id}_{I}:I\to I$ and $\mathrm{id}_{J}:J\to J$. But $gf:I\to I$ and $fg:J\to J$. Therefore necessarily $gf=\mathrm{id}_{I}$ and $fg=\mathrm{id}_{J}$, and these isomorphisms $f$ and $g$ are unique.
> Similarly we can show that any two final objects are canonically isomorphic as well. <p align="Right">$\blacksquare$</p>


## Special functors

#### Full and faithful functors

>[!definition]+ Full and faithful functors
> A functor $F:\mathsf{C}\to \mathsf{D}$ is said to be *full* if it is surjective on morphisms, i.e. for any $(g:FX\to FY)\in \mathrm{Mor}_{\mathsf{D}}$ there is $(f:X\to Y)\in \mathrm{Mor}_{\mathsf{C}}$ such that $g=F(f)$.
> 
> A functor $F:\mathsf{C}\to \mathsf{D}$ is said to be *faithful* if it is injective on morphisms, i.e. if $F(f)=F(g)\in \mathrm{Mor}_{\mathsf{D}}$ then $f=g\in \mathrm{Mor}_{\mathsf{C}}$.

>[!definition]+ Embedding
> A functor $F:\mathsf{C}\to \mathsf{D}$ is said to be an *embedding* if $F$ is full, faithful, and injective on objects, i.e. if $FX=FY\in \mathsf{D}$, then $X=Y\in \mathsf{C}$.

#### Representable functors

>[!definition]+ Representable functors
> For any locally small category $\mathsf{C}$ and $A\in \mathsf{C}$, there is a functor $\mathrm{Hom}_{\mathsf{C}}(A,-):\mathsf{C}\to \mathsf{Set}$, called a *representable functor*, given by $$  \mathrm{Hom}_{\mathsf{C}}(A,X):= \{ f\in \mathrm{Mor}_{\mathsf{C}}\mid f:A\to X \},\, \forall X\in \mathsf{C},  $$
> and $$  \mathrm{Hom}_{\mathsf{C}}(A,\varphi): (f:A\to X)\mapsto (\varphi\circ f:A\to Y),\, \forall (\varphi:X\to Y)\in \mathrm{Mor}_{\mathsf{C}}.  $$
> 
> Similarly, there is a contravariant $\mathrm{Hom}_{\mathsf{C}}(-,A):\mathsf{C}^{\mathrm{op}}\to \mathsf{Set}$ functor, also called *representable*, defined analogously:
> $$  \mathrm{Hom}_{\mathsf{C}}(X,A):= \{ f\in \mathrm{Mor}_{\mathsf{C}}\mid f:X\to A \},\, \forall X\in \mathsf{C}.  $$
> $$  \mathrm{Hom}_{\mathsf{C}}(\varphi,A): (f\in \mathrm{Hom}(Y,A)) \mapsto (f\circ \varphi \in \mathrm{Hom}(X,A)),\, \forall (\varphi: X\to Y) \in \mathrm{Mor}_{\mathsf{C}}.  $$

>[!remark]- Terminology
> Conventionally, these functors are just called $\mathrm{Hom}$-functors. The $\mathrm{Hom}_{\mathsf{C}}(A,-)$ functors is covariant, and is called the *covariant $\mathrm{Hom}$-functor* and the contravariant $\mathrm{Hom}_{\mathsf{C}}(-,A)$ functor is called the *contravariant $\mathrm{Hom}$-functor*.

There are some useful [[Natural transformations|natural transformations]] between these representable functors, defined as follows:
Given functors $\mathrm{Hom}(A,-)$ and $\mathrm{Hom}(B,-)$ and morphism $\varphi:B\to A$, we define the natural transformation $\alpha:\mathrm{Hom}(A,-)\Rightarrow \mathrm{Hom}(B,-)$ by $$  \alpha_{X}:(f\in \mathrm {Hom} (A,X)) \mapsto (f\circ \varphi\in \mathrm{Hom}(B,X)) ,\, \forall X\in \mathsf{C}. $$
From the definition above we clearly see that this is exactly the contravariant $\mathrm{Hom}$-functor.

