---
tags:
  - topology
---
#### Definitions
>[!definition]+ Continuous function
> A function $f:X\to Y$ in topologies $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$ is *continuous* if for any open set in $Y$ has an open pre-image in $X$. $$  V\in \mathcal{T}_{Y}\Rightarrow f^{-1}(V)\in \mathcal{T}_{X}.  $$

^0d9d07

>[!definition]+ Open and closed maps
> A function $f:X\to Y$ is said to be *open* if it maps open sets to open sets, i.e. $$  U\in \mathcal{T}_{X}\Longrightarrow f(U)\in \mathcal{T}_{Y},  $$
> and *closed* if it maps closed sets to closed sets, i.e. $$X\setminus F\in \mathcal{T}_{X}\Longrightarrow Y\setminus f(F)\in \mathcal{T}_{Y}.$$


>[!definition]+ Pointwise continuity
> A function $f:X\to Y$ in topologies $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$ is *continuous at* $x$ if any neighbourhood of $f(x)$ contains the image of some neighbourhood of $x$. $$  f(x)\in V\in \mathcal{T}_{Y}\Longrightarrow  \exists U\in \mathcal{T}_{X}: x\in U\text{ and } f(U)\subseteq V.  $$

#### Checking continuity

The issue with this is that in most contexts showing that any general open set has an open pre-image is inconvenient, if not difficult. Therefore we try to minimise the amount of "checking" required, by the following two propositions: 

>[!proposition]+ Open pre-image for basis
> In $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$, where $\mathcal{B}$ is a basis of $\mathcal{T}_{Y}$ a function $f:X\to Y$ is continuous if and only if each basis element has an open pre-image. $$  f^{-1}(B)\in \mathcal{T}_{X},\,\forall B\in \mathcal{B}.  $$

>[!proof]-
> ($\Longrightarrow$) Trivial since every basis element is open as well.
> ($\Longleftarrow$) If for any $B\in \mathcal{B}$, $f^{-1}(B)$ is open in $X$, then we can take $V:=\bigcup_{\alpha}B_{\alpha}$ and by [[Function#^ba8b97|these results]] we conclude that $$  f^{-1}(V)=\bigcup_{\alpha}f^{-1}(B_{\alpha})\in \mathcal{T}_{X},  $$ being an arbitrary union of open sets. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Open pre-image for subbasis
> In $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$, where $\mathcal{S}$ is a subbasis of $\mathcal{T}_{Y}$ a function $f:X\to Y$ is continuous if and only if each subbasis element has an open pre-image. $$  f^{-1}(S)\in \mathcal{T}_{X},\,\forall S\in \mathcal{S}.  $$

^e7f94e

>[!proof]-
> By similar argument as the previous proposition we see that taking finite intersections of the pre-images of the basis elements generates sets open in $X$, and therefore makes the function continuous. <p align="Right">$\blacksquare$</p>

##### Some properties of continuous functions

>[!proposition]+ Characterisation of continuous funtions
>For $f:X\to Y$ in $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$, the following are equivalent:
>1. The function $f$ is continuous.
>2. For any $F$ closed in $Y$, $f^{-1}(F)$ is closed in $X$.
>3. For any $A\subseteq X$, $f(\overline{A})\subseteq  \overline{f(A)}$.
>4. For all $x\in X$, any neighbourhood of $f(x)$ contains the image of some neighbourhood of $x$. $$  f(x)\in V\in \mathcal{T}_{Y}\Longrightarrow  \exists U\in \mathcal{T}_{X}: x\in U\text{ and } f(U)\subseteq V.  $$
>	This last statement just says $f$ is continuous at every $x\in X$.

^ec3664

>[!proof]-
>- ($1\iff 2$) We use the fact that $f^{-1}(A^\mathrm{c})=(f^{-1}(A))^\mathrm{c}$. 
> From that we see that for any closed $F\subseteq Y$ and open $G:=F^\mathrm{c}\subseteq Y$, $f^{-1}(F)=X\setminus f^{-1}(G)$, which is a complement of an open set and hence closed. And similarly, assuming the complement of a closed set is closed, we see that $f^{-1}(G)=X\setminus f^{-1}(F)$ is open. 
> 
>- ($1\Rightarrow 3$) Assuming $f$ is continuous, we proceed to show that $f(\overline{A})\subseteq  \overline{(f(A))}$. Suppose $y\in f(\overline{A})$, then there is some $x\in  \overline{A}$ such that $y=f(x)$. Now consider any neighbourhood of $y$, i.e. $y\in V\in \mathcal{T}_{Y}$. Then $U:=f^{-1}(V)\in \mathcal{T}_{X}$, and since $x\in U$, i.e. $U$ is a neighbourhood of $x$ in $\overline{A}$, there is $x'\in U\cap A\ne \emptyset$, and therefore $f(x')\in f(U\cap A)\subseteq V\cap f(A)\ne \emptyset$ and $y\in V$, hence $y\in \overline{f(A)}$. This shows $f(\overline{A})\subseteq  \overline{f(A)}$. 
> **For a shorter proof**, note that $\overline{f(A)}$ is closed in $Y$, hence $f^{-1}(\overline{f(A)})$ is closed in $X$, and since $A\subseteq f^{-1}(f(A))\subseteq f^{-1}(\overline{f(A)})$, we conclude that $\overline{A}\subseteq f^{-1}(\overline{f(A)})$, since the closure is contained in every containing closed set. Therefore $f(\overline{A})\subseteq  \overline{f(A)}$. 
> 
>- ($3\Rightarrow 2$) Suppose $F\subseteq Y$ is closed. Then define $A:=f^{-1}(F)$ (which might be empty). To show that $A=\overline{A}$, consider $f(\overline{A})\subseteq  \overline{f(A)}\subseteq  \overline{F}=F$, which means $\overline{A}\subseteq f^{-1}(F)=A$, and therefore $A=\overline{A}$ and $A=f^{-1}(F)$ is closed.
> 
>- ($1\Rightarrow 4$) Since any open set in $Y$, namely any neighbourhood of $f(x)$ has open pre-image in $X$, that pre-image [[Closure and interior#^4ca0d7|contains a neighbourhood]] of $x$, which therefore is mapped into $V$. $$  f(x)\in V\in \mathcal{T}_{Y}\Longrightarrow \exists U\in \mathcal{T}_{X}:x\in U\subseteq f^{-1}(V)\Longrightarrow f(U)\subseteq V.  $$
> 
>- ($4\Rightarrow 1$) Let $U_{x}$ be the neighbourhood of $x$ in hypothesis whose image is contained in $V.$ We claim that $$  f^{-1}(V)=\bigcup_{x\in f^{-1}(V)}U_{x}.  $$ 
>This is because for any $x\in f^{-1}(V)$, we know $x\in U_{x}$, so the union contains the pre-image, and for any $x\in f^{-1}(V)$, since $f(U_{x})\subseteq V$, we conclude that $U_{x}\subseteq f^{-1}(V)$, and so the union is also contained in the pre-image, hence the claim holds.
> Directly from this, since every $U_{x}$ is open, $f^{-1}(V)$, being their union, is also open, and therefore the function is continuous. <p align="Right">$\blacksquare$</p>

Homeomorphism has been moved to a [[Continuous maps#^3165ba|separate section]].

#### Formation of new continuous functions

>[!proposition]+ Formation of continuous maps
> Following are some ways of forming continuous maps between spaces:
>1. Constant functions $x\overset{ f }{\mapsto} y_{0}$ are continuous.
>2. The canonical inclusion $j:A\to X$ with $A\subseteq X$ and $j(a)=a$ is continuous.
>3. If $f:X\to Y$ and $g:Y\to Z$ are continuous then $g\circ f:X\to Z$ is continuous.
>4. If $f:X\to Y$ is continuous and $A\subseteq X$, then the restriction $f|_{A}:A\to Y$ is continuous in the subspace topology of $A$.
>5. If $f:X_{1}\to Y_{1}$ and $g:X_{2}\to Y_{2}$ are both continuous then the [[Function#^cb1f6f|product map]] $(f\times g):X_{1}\times X_{2}\to Y_{1}\times Y_{2}$ is continuous as well.
>6. If $f:X\to Y$ is continuous and either $f(X)\subseteq Z\subseteq Y$ or $Y\subseteq Z$, then the function with the altered codomain $f:X\to Z$ is continuous. In the former case $Z$ has the subspace topology from $Y$, and in the latter $Y$ has the subspace topology from $Z$.
>7. The function $f:X\to Y$ is continuous if for open sets $U_{\alpha}$ with $\bigcup_{\alpha}U_{\alpha}=X$, each restriction $f|_{U_{\alpha}}:U_{\alpha}\to Y$ is continuous and $f=\bigcup_{\alpha}f|_{U_{\alpha}}$.

^e64aae

>[!proof]-
>1. If $y_{0}\in V\in \mathcal{T}_{Y}$ then $f^{-1}(V)=X\in \mathcal{T}_{X}$, and if $y_{0}\not\in V\in \mathcal{T}_{Y}$ then $f^{-1}(V)=\emptyset\in \mathcal{T}_{X}$. So $f$ is continuous.
>2. For $U\in \mathcal{T}_{X}$, $$j^{-1}(U)=j^{-1}(U\cap A)=j^{-1}(U)\cap j^{-1}(A)=j^{-1}(U)\cap A\in \mathcal{T}_{(A\subseteq X)}.$$ Therefore $j$ is continuous.
>3. For any $V\in \mathcal{T}_{Z}$, $$  (g\circ f)^{-1}(V)=f^{-1}(g^{-1}(V)) \in \mathcal{T}_{X}  $$ since $g^{-1}(V)\in \mathcal{T}_{Y}$. Therefore $g\circ f$ is continuous.
>4. For $V\in \mathcal{T}_{Y}$, $$  f|_{A}^{-1}(V)=A\cap f^{-1}(V)\in \mathcal{T}_{A\subseteq X},  $$ since $f^{-1}(V)\in \mathcal{T}_{X}$. So the restriction $f|_{A}$ is continuous given $f$ is.
>5. 
>6. In the former case, for any $V\in \mathcal{T}_{Z\subseteq Y}$, $$  f^{-1}(V)=f^{-1}(V'\cap Z)=f^{-1}(V')\in \mathcal{T}_{X}.  $$ In the latter case for any $V\in \mathcal{T}_{Z}$, $$  f^{-1}(V)=f^{-1}(V\cap Y)\in \mathcal{T}_{X}.  $$ 
>7. For any $V\in \mathcal{T}_{Y}$, $f^{-1}(V)=\bigcup_{\alpha}(U_{\alpha}\cap f^{-1}(V))=\bigcup_{\alpha}f|_{U_{\alpha}}^{-1}(V)$. Since each $f|_{U_{\alpha}}^{-1}(V)$ is open in $U_{\alpha}$ hence in $X$, this arbitrary union is also open in $X$.  
 #d where did we use the fact that $f=\bigcup_{\alpha}f|_{U_{\alpha}}$? <p align="Right">$\blacksquare$</p>

>[!lemma]+ Pasting lemma
> If $X=A\cup B$ with both $A,B$ closed or both $A,B$ open, and $f:A\to Y$ and $g:B\to Y$ are continuous (both in the subspace topologies) and $f(x)=g(x)$ for all $x\in A\cap B$, then $h:X\to Y$ defined by $$  h(x)=\begin{cases}
f(x) & \text{if }x\in A\\ g(x) & \text{if }x\in B
\end{cases}  $$ is continuous.

^c52a1c

>[!proof]-
> If both $A,B$ are open in $X$, then for any $G\in \mathcal{T}_{Y}$, $$  h^{-1}(G)=(h^{-1}(G)\cap A)\cup (h^{-1}(G)\cap B) = f^{-1}(G)\cup g^{-1}(G)\in \mathcal{T}_{X},  $$ since $f^{-1}(G)\in \mathcal{T}_{(A\subseteq X)}$ and $g^{-1}(G)\in \mathcal{T}_{(B\subseteq X)}$, so they are open in $X$ as well.
> If both $A,B$ are closed, then for any $F$ closed in $Y$, $$  h^{-1}(F)=\dots =f^{-1}(F)\cup g^{-1}(F),  $$ which is closed in $X$ since both sets in the intersection are closed in $X$. <p align="Right">$\blacksquare$</p>

#### Continuous functions in various different topologies

>[!proposition]+ Maps into products
> A function $f:Z\to X\times Y$ in $(Z,\mathcal{T}_{Z})$ and the product topology $(X\times Y,\mathcal{T}_{X\times Y})$ is continuous if and only if the functions $(\pi_{1}\circ f):Z\to X$ and $(\pi_{2}\circ f):Z\to Y$ are both continuous in $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$ respectively.

>[!proof]-
> ($\Longrightarrow$) Trivial since both projections are continuous.
> ($\Longleftarrow$) Consider any basis element in the product topology, $U\times V$. Then $$  f^{-1}(U\times V)=f^{-1}\left( (U\times V)\cap (X\times Y) \right)  =f^{-1}\left( (U\times Y)\cap (X\times V) \right) $$    $$ = f^{-1}(U\times Y)\cap f^{-1}(X\times V) =f^{-1}(\pi_{1}^{-1}(U))\cap f^{-1}(\pi_{2}^{-1}(V)) $$    $$ =(\pi_{1}\circ f)^{-1}(U)\cap (\pi_{2}\circ f)^{-1}(V)\in \mathcal{T}_{Z}.   $$  The last step is possible since by the continuity of the "coordinate" functions those pre-images are open in $Z$. And by a previous proposition we conclude that $f$ is continuous as well. <p align="Right">$\blacksquare$</p>

We can prove a similar result for [[Product topology#^f69f0a|general products]].  

>[!remark]- Similar but false
> No such general proposition can be made about a function $f:X\times Y\to Z$. Being continuous "in each variable" does not cut it.

>[!proposition]+ Open projection map
> For any arbitrary product space $\prod_{\alpha}X_{\alpha}$ in the [[Product topology]], for any $\lambda\in\Lambda$, the projection $\pi_{\lambda}:\prod_{\alpha} X_{\alpha}\to X_{\lambda}$ is an open map.

^35e3e5

>[!proof]-
> Any basis set in $\prod_{\alpha}X_{\alpha}$ is of the form $\prod_{\alpha}U_{\alpha}$ where for each $\alpha\in\Lambda$, $U_{\alpha}\in \mathcal{T}_{\alpha}$. Then clearly, $$  \pi_{\lambda}\left( \prod_{\alpha\in\Lambda}U_{\alpha}  \right)= U_{\lambda}\in \mathcal{T}_{\lambda},  $$
> and [[Continuous maps#^249e1a|therefore]] $\pi_{\lambda}$ is an open map. <p align="Right">$\blacksquare$</p>

#### Types of continuous functions

^3165ba


>[!definition]+ Homeomorphism
> A bijection $f:X\to Y$ in $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$ is a *homeomorphism* if both $f$ and $f^{-1}$ are continuous. $$  U\in \mathcal{T}_{Y} \iff f^{-1}(U)\in \mathcal{T}_{X}. $$
> If there is a homeomorphism between $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$, then the two spaces $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$ are called *homeomorphic*.
> In other words, $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$ are *homeomorphic* if there are continuous maps $f:X\to Y$ and $g:Y\to X$ such that $g\circ f=\mathrm{id}_{X}$ and $f\circ g=\mathrm{id}_{Y}$.

^965b6f

>[!proposition]+ Homeomorphic equivalence
> The relation of being homeomorphic defined on the class of topological spaces is an equivalence, i.e. it is reflexive, symmetric and transitive.

>[!proof]-
> Reflexivity is trivial, since the identity map between a space and itself is always a homeomorphism. Symmetry is also trivial since the inverse map of a homeomorphism is continuous and has a continuous inverse.
> To show that being homeomorphic is transitive, suppose there is a homeomorphism $f:(X,\mathcal{T}_{X})\to(Y,\mathcal{T}_{Y})$, and a homeomorphism $g:(Y,\mathcal{T}_{Y})\to(Z,\mathcal{T}_{Z})$. We intend to show that $(g\circ f):(X,\mathcal{T}_{X})\to(Z,\mathcal{T}_{Z})$ is also a homeomorphism.
> Clearly, $g\circ f$ is bijective, and continuous as well. So we only need to show that $(g\circ f)^{-1}$ is also continuous. This is true because for any $U\in \mathcal{T}_{X}$, $(f^{-1})^{-1}(U)=f(U)\in \mathcal{T}_{Y}$ and therefore $$(g^{-1})^{-1}(f(U))=g(f(U))=(g\circ f)(U)=((g\circ f)^{-1})^{-1}(U)\in \mathcal{T}_{Z},$$
> and therefore $(g\circ f)$ is a homeomorphism and we have shown that the relation is an equivalence. <p align="Right">$\blacksquare$</p> 

>[!remark]- Isomorphism
> Isomorphisms are bijections that preserve algebraic structure. Homeomorphisms are bijections that preserve topological structure.

>[!definition]+ Embedding
> Given $f:(X,\mathcal{T})\to(Y,\mathcal{T'})$, if the map with the codomain restricted to the range is a homeomorphism, i.e. if $$  f:(X,\mathcal{T})\to(f(X),\mathcal{T}_{(f(X)\subseteq Y)})  $$
> is a homeomorphism, then the function $f$ is called an *embedding*.

^624294

embeddings are the main topological analogues of injections. And [[Quotient topology#^df3b4b|quotient maps]] are the topological analogues of canonical quotient surjections.

>[!definition]+ Open and closed maps
> A function $f:X\to Y$ is called an *open* (*closed*) map if the image of every open (closed) set is open (closed).

>[!proposition]+ Open map condition
> A map $f:X\to Y$ is open if and only if the image of any basis element is open.

^249e1a

>[!proof]-
> ($\quad\Longrightarrow\quad$) Trivial.
> ($\quad\Longleftarrow\quad$) Consider any open $U\in \mathcal{T}_{X}$. Then $$  U=\bigcup_{\alpha\in\Lambda}B_{\alpha} \Longrightarrow f[U] = f\left[ \bigcup_{\alpha\in\Lambda}B_{\alpha} \right] \bigcup_{\alpha\in\Lambda}f[B_{\alpha}] \in \mathcal{T}_{Y}. $$
> Therefore $f$ is open. <p align="Right">$\blacksquare$</p>