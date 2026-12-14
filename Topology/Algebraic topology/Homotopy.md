---
tags:
  - topology
  - homotopy-theory
---
### Homotopy of maps

>[!definition]+ Homotopy
> A *homotopy* $F:X\times I\to Y$ is a continuous family of maps $f_{t}:X\to Y$, i.e. here $f_{t}(x):=F(x,t)$ for all $x\in X$ and $t\in I$. 
> 
> Two maps $f,g:X\to Y$ are said to be *homotopic*, $f\simeq g$, if there is some homotopy $F:X\times I\to Y$ such that $F(x,0)=f(x)$ and $F(x,1)=g(x)$ for all $x\in X$ (i.e. $f_{0}=f$ and $f_{1}=g$).

From this definition we see another aspect of a homotopy that it not only continuously deforms a space onto a subspace, but that it also gives a path for each point taking it through the different images, i.e. there is a continuous family of paths $\{p_{x}:I\to Y\mid x\in X \}$ as well, such that $p_{x}(0)=f(x)$ and $p_{x}(1)=g(x)$ for all $x\in X$.

>[!proposition]+ Homotopy is equivalence
> The homotopy relation $(\simeq)$ is an equivalence on $\mathrm{Hom}_{\mathsf{Top}}(X,Y)$.

>[!proof]-
> Any map is homotopic to itself by the constant homotopy.
> If $F:X\times I\to Y$ is a homotopy from $f$ to $g$ then $G:X\times I\to Y$ given by $G(x,t):=F(x,1-t)$ is a homotopy from $g$ to $f$.
> If $F,G$ are homotopies between $f,g$ and $g,h$ respectively, then $H:X\times I\to Y$ given by
> $$  H(x,t):= \begin{cases}
F(x,2t) & \text{if }t\in\left[ 0, \frac{1}{2} \right] \\
G(x,2t-1) & \text{if }t\in \left[ \frac{1}{2},1 \right]
\end{cases}  $$
> is a homotopy between $f$ and $h$.
> Therefore the homotopy relation is an equivalence on any $\mathrm{Hom}_{\mathsf{Top}}(X,Y)$. <p align="Right">$\blacksquare$</p>

For a homotopy $f_{t}$ if $f_{t}|_{A}$ is the same map for all $t\in I$ for some subspace $A\subseteq X$ then the homotopy is called a *homotopy relative to $A$*, or a **homotopy rel $A$**. ^3df448


>[!definition]+ Retraction
> A *retraction* $r:X\to X$ of $X$ to $A$ is a continuous idempotent map, i.e. $r^{2}=r$ such that $r[X]=A$.

>[!definition]+ Deformation retraction
> Given a topological space $(X,\mathcal{T})$ and a subspace $(A,\mathcal{T'})$, a *deformation retraction* of $X$ onto $A$ is a continuous family of maps $\{ f_{t}:X\to X\mid t\in I=[0,1] \}$ such that the first map is $f_{0}=\mathrm{id}_{X}$, the image of the last map $f_{1}$ is $A$, and every map fixes $A$.
> 
> In other words, a *deformation retraction* is a homotopy $F:X\times I\to X$ such that:
> 1. $F(x,0)=x$ for all $x\in X$,
> 2. $F(a,t)=a$ for all $a\in A$ and $t\in I$, and
> 3. $F[A\times \{ 1 \}]=A$.
> 
> Equivalently, one can say that a deformation retraction is a homotopy rel $A$ between $\mathrm{id}_{X}$ and a retraction $r$ onto $A$.
>    
> A subspace $A\subseteq X$ is called a *deformation retract* of $X$ if there is a deformation retraction of $X$ onto $A$.

But again we see that not all retractions arise from deformation retractions. As a trivial example, one can always retract a space to a point, and that retraction is of course a continuous map, but if the space is not path connected there cannot be a homotopy connecting the identity to that map.

>[!definition]+ Mapping cylinder
> Given a continuous map $f:X\to Y$, the *mapping cyllinder* of $f$ is given by $$  M_{f}:= (X\times I)\sqcup _{f}Y= (X\times I\,\sqcup\, Y) /\sim \text{ where only } (x,1)\sim f(x),\,\forall x\in X .  $$

The mapping cylinder deformation retracts to its subspace $Y$, by fixing points already on $Y$ and moving each point $(x,t)$ towards $(x,1)\sim f(x)$. Note that here distinct points $x,y\in X$ always move along separate segments $\{ x \}\times I$ and $\{ y \}\times I$.
A mapping cylinder gives a natural deformation retraction $X\to f(X)$, but not all deformation retractions can arise from mapping cylinders, namely those where there is some $t<1$ such that $f_{t}$ is not injective, since in the case of the deformation retractions of the mapping cylinder, we see that all of these paths are disjoint on $[0,1)$.

>[!remark]- Specialising homotopy
> The route of subsequent specialisation is $$  \text{Homotopy } \longrightarrow \text{ Homotopy rel }A\, \longrightarrow \text{ Deformation retraction onto }A   $$

Now notice that a retraction $r:X\to X$ can be broken as a surjection $\tilde{r}:X\twoheadrightarrow A$ and an inclusion $j:A\hookrightarrow X$. If $r$ arises from a deformation retraction then $r=j\circ \tilde{r}\simeq \mathrm{id}_{X}$, and since a retraction fixes the retract (image), we see that $\tilde{r}\circ j=\mathrm{id}_{A}$. This pair of relations $$  j\circ \tilde{r}\simeq \mathrm{id}_{X} \quad\text{and}\quad \tilde{r}\circ j=\mathrm{id}_{A}  $$
again motivates a parallel for general homotopies, namely that of a homotopy equivalence.

### Homotopy of spaces

>[!definition]+ Homotopy equivalence
> A map $f:X\to Y$ is called a *homotopy equivalence* if there is a map $g:Y\to X$ such that $$  g\circ f\simeq \mathrm{id}_{X} \quad\text{and}\quad f\circ g\simeq \mathrm{id}_{Y}.  $$
> If there is a homotopy equivalence between $X$ and $Y$, then the spaces are said to be *homotopy equivalent*, or *homotopic*, $X\simeq Y$, or of the *same homotopy type*.

>[!definition]+ Relative homotopy
> Given spaces $X$ and $Z$ with common subspace $Y$, $X$ and $Z$ are said to be *homotopic relative to* $Y$ or *homotopic rel $Y$*, i.e.
> $$  X\simeq Z\text{ rel }Y , $$ 
> if there are maps $\varphi:X\to Z$ and $\psi:Z\to X$ such that $\varphi|_{Y}=\psi|_{Y}=\mathrm{id}_{Y}$ and $\psi\circ\varphi \simeq \mathrm{id}_{X}$ and $\varphi \circ\psi \simeq \mathrm{id}_{Z}$ with both homotopies relative to $Y$, restricting to $\mathrm{id}_{Y}$ for all $t\in I$.

^1cfeb7

>[!definition]+ Contractibility
> A space that is homotopic to a point space is said to be *contractible*. A map homotopic to a constant map is said to be *nullhomotopic*. 
> A space is contractible if and only if its identity map is nullhomotopic.

>[!proposition]+ Homotopy is equivalence
> The homotopy relation $(\simeq)$ between spaces is an equivalence on $\mathrm{Obj}_{\mathsf{Top}}$.

>[!proof]-
>A space is homotopic to itself by the identity map.
> If there are maps $f,g$ such that $g\circ f\simeq \mathrm{id}$ and $f\circ g\simeq \mathrm{id}$, then there are maps $g$ and $f$ such that the same holds.
> If $f_{1}:X\to Y$, $f_{2}:Y\to Z$, $g_{1}:Y\to X$ and $g_{2}:Z\to Y$ such that $$  g_{1}\circ f_{1}\simeq \mathrm{id}_{X} \text{ and } g_{2}\circ f_{2} \simeq \mathrm{id}_{Y}=f_{1}\circ g_{1} \text{ and }f_{2}\circ g_{2}\simeq \mathrm{id}_{Z}, $$
> there there are $f_{2}\circ f_{1}:X\to Z$ and $g_{1}\circ g_{2}:Z\to X$ such that $$  \begin{align}
(f_{2}\circ f_{1})\circ (g_{1}\circ g_{2}) & = f_{2}\circ \mathrm{id}_{Y}\circ g_{2}= f_{2}\circ g_{2}\simeq \mathrm{id}_{Z}, \text{and} \\
 (g_{1}\circ g_{2})\circ (f_{2}\circ f_{1}) & = g_{1}\circ \mathrm{id}_{Y}\circ f_{1}= g_{1}\circ f_{1}\simeq \mathrm{id}_{X}.
\end{align}  $$
> Therefore homotopy is transitive as well, and therefore an equivalence on $\mathrm{Obj}_{\mathsf{Top}}$. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Homotopic spaces are retracts
> Two spaces $X$ and $Y$ are homotopic if and only if there is a space $Z$ of which both $X$ and $Y$ are deformation retracts.

^39ae06

We in fact can show that $Z$ can just be $M_{f}$ if $f:X\to Y$ is a homotopy equivalence. Since we already know that $M_{f}$ deformation retracts onto $Y$, we just need to show that if $f$ is a homotopy equivalence, then $M_{f}$ also deformation retracts onto the other end $X$. Also note that it is not necessary at all that these spaces be retracts of each other.

>[!proof]-

>[!example]- House with two rooms
> An absolute monstrosity homotopic to $\mathbb{D}^{3}$.

### Homotopy categories of topological spaces

#### Topological spaces with maps upto homotopy: $\mathsf{hTop}$

We define the category $\mathsf{hTop}$ by $\mathrm{Obj}_{\mathsf{hTop}}=\mathrm{Obj}_{\mathsf{Top}}$, and $$\mathrm{Hom}_{\mathsf{hTop}}(X,Y)=\mathrm{Hom}_{\mathsf{Top}}(X,Y)/\simeq$$ (alternatively $\mathrm{Mor}_{\mathsf{hTop}}=\mathrm{Mor}_{\mathsf{Top}}/\simeq$).
