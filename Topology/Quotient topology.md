---
tags:
  - topology
---
>[!definition]+ Quotient map
> Given topological spaces $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$, a surjective map $f:X\twoheadrightarrow Y$ is called a *quotient map* if for any subset $V\subseteq Y$, 
> $$  V\in \mathcal{T}_{Y}\iff f^{-1}(V)\in \mathcal{T}_{X}.  $$
> 

^df3b4b

>[!corollary]+ Stronger continuity
> A quotient map is always continuous. In fact the only thing preventing its being a homeomorphism is that it may be (and almost always is) non-injective.
> It is easy to show that a quotient map is a homeomorphism if and only if it is injective. 

>[!definition]+ Saturated set
> Given spaces $(X,\mathcal{T}_{X})$, $(Y,\mathcal{T}_{Y})$ and quotient map $f:X\to Y$, a subset $C\subseteq X$ is said to be *saturated with respect to* $f$ if $C$ contains every fibre $f^{-1}\{ y \}$ it intersects, i.e.
> $$  C\cap f^{-1}\{ y \}\ne \emptyset \Longrightarrow f^{-1}\{ y \}\subseteq C.  $$

^031c3f

This last definition is more for the usage of the word than for the introduction of some new concept.

>[!proposition]+ Unique quotient topology
> Given a topological space $(X,\mathcal{T}_{X})$, a set $Y$ and a surjective map $f:X\twoheadrightarrow Y$, there is a unique topology $\mathcal{T}_{Y}$ on $Y$ which makes $f$ a quotient map.

>[!definition]+ Quotient topology
>Given $(X,\mathcal{T}_{X})$ and surjection $f:X\twoheadrightarrow Y$, the unique topology $\mathcal{T}_{Y}$ with respect to which $f$ is a quotient map is called the *quotient topology* on $Y$ with respect to $f$.

>[!proof]-
> First we construct a topology that makes $f$ a quotient map. Define $$  \mathcal{T}_{Y}:= \{ V\subseteq Y: f^{-1}(V)\in \mathcal{T}_{X} \}.  $$
> Clearly this is indeed a topology, and satisfies the requirement. Now suppose another topology $\mathcal{T}'$ on $Y$ makes $f$ a quotient map. Then for any $V\in \mathcal{T}_{Y}$, we see $V\subseteq Y$ and $f^{-1}(V)\in \mathcal{T}_{X}$, so $V\in \mathcal{T}'$. This means $\mathcal{T}_{Y}\subseteq \mathcal{T'}$, and we can similarly show that $\mathcal{T'}\subseteq \mathcal{T}_{Y}$, and therefore the two topologies are necessarily equal and we have shown uniqueness. <p align="Right">$\blacksquare$</p>

>[!definition]+ Quotient space
> Given space $(X,\mathcal{T}_{X})$, and any partition $\mathcal{P}$ of $X$, the space $(\mathcal{P},\mathcal{T}_{\sim})$ is called a *quotient space* of $X$ under the equivalence $(\sim)$ [[Equivalence#^1b357a|of the partition]] $\mathcal{P}$. This topology $\mathcal{T}_{\sim}$ is the quotient topology on $\mathcal{P}$ with respect to the [[Canonical decomposition#^5c5ba9|canonical surjection]] of $X$ onto the partition.

^73b6ff

We draw more inspiration from [[Canonical decomposition]]. Any surjective map can be broken down into the composition of the canonical surjection with the canonical bijection. We see that given the appropriate topologies to the respective sets, both the given surjection and the canonical surjection are quotient maps. The natural expectation is that the canonical bijection would be a homeomorphism.


```tikz
\usepackage{tikz-cd}
\begin {document}
\begin{tikzcd}[
    scale=1.5, transform shape,
    column sep=6em,
    every cell/.style={nodes={scale=1.5}}
    every arrow/.append style={thick, line width=1pt, >=Stealth}
    ]

X \arrow[rr,bend left,"f"]
\arrow[r,"\pi"] & X/\sim\arrow[r,"\phi","\cong"'] & Y
 
\end{tikzcd}
\end{document}
```

>[!proposition]+ Homeomorphism with quotient space
> Given topological space $(X,\mathcal{T}_{X})$, $(X/\sim,\mathcal{T}_{\sim})$, $(Y,\mathcal{T}_{Y})$, with quotient map $f:X\twoheadrightarrow Y$, partition of $X$ given by $X/\sim\,:=\{ f^{-1}\{ y \}:y\in Y \}$, the canonical projection $\pi:X\to X/\sim$, and the canonical bijection $\varphi:X/\sim\,\to Y$, if the topologies are given by
> $$  \begin{align}
\mathcal{T}_{\sim} :=  &  \left\{  \mathcal{S}\subseteq X/\sim\, : \bigcup S\in \mathcal{T}_{X}  \right\}\quad\text{and} \\
\mathcal{T}_{Y} :=  & \{ V\subseteq Y: f^{-1}(V)\in \mathcal{T}_{X} \},
\end{align}  $$
> then the map $\varphi$ is a homeomorphism.

>[!proof]-
> Since $\varphi$ is already a bijection, we call its inverse $\psi$ for notational clarity and show that both $\varphi$ and $\psi$ are continuous.
> Consider any $\mathcal{S}\in \mathcal{T}_{\sim}$. Then $\bigcup \mathcal{S}\in \mathcal{T}_{X}$ and suppose $\mathcal{S}=\{ f^{-1}\{ y \}: y\in V\subseteq Y \}$, *which we can assume since the fibres $f^{-1}\{ y \}$ are indexed by $Y$*. So $\bigcup \mathcal{S}= f^{-1}(V)\in \mathcal{T}_{X}$. Therefore it must be that $V\in \mathcal{T}_{Y}$, *since that is how $\mathcal{T}_{Y}$ was defined*. Now notice that
> $$  \psi ^{-1}(\mathcal{S}) = \{ y\in Y:\psi(y)=f^{-1}\{ y \}\in \mathcal{S} \} = V, $$
> as $\mathcal{S}$ is indexed by $V$. Therefore $V=\psi ^{-1}(\mathcal{S})\in \mathcal{T}_{Y}$, and $\psi$ is continuous.
> 
> Conversely, consider any $V\in \mathcal{T}_{Y}$. Then $f^{-1}(V)\in \mathcal{T}_{X}$. And
> $$  \varphi ^{-1}(V)= \bigcup_{y\in V}\varphi ^{-1}\{ y \} = \bigcup_{y\in V} \{ f^{-1}\{ y \} \} = \{ f^{-1}\{ y \}:y\in V \}=:\mathcal{S}\subseteq X/\sim.  $$
> Then we see that $$  \bigcup \mathcal{S} = \bigcup_{y\in V}f^{-1}\{ y \} = f^{-1}(V)\in \mathcal{T}_{X},  $$
> and hence $\mathcal{S}=\varphi ^{-1}(V)\in \mathcal{T}_{\sim}$, so $\varphi$ is also continuous, and therefore a homeomorphism. <p align="Right">$\blacksquare$</p>

Now we see how quotient maps behave with subspaces. To put it short, they are very picky.

>[!proposition]+ Quotient map on subspace
> Given quotient map $f:X\to Y$, and [[Quotient topology#^031c3f|saturated]] subspace $A$ of $X$, let $g:A\to f[A]$ be the restriction of $f$ to $A$ (so the involved spaces are $(X,\mathcal{T}_{X})$, $(Y,\mathcal{T}_{Y})$, $(A,\mathcal{T}_{A})$, and $(f(A),\mathcal{T}_{f[A]})$). Then
> 1. If $A$ is either open or closed, then $g$ is a quotient map.
> 2. If $f$ is either an open map or a closed map, then $g$ is a quotient map.

>[!proof]-
> **Case 1a.** Let $A$ be open in $X$, i.e. $A\in \mathcal{T}_{X}$. We show that for $G\subseteq f(A)$, $$  G\in \mathcal{T}_{f(A)} \iff g^{-1}(G)\in \mathcal{T}_{A}. $$
> If $G\in \mathcal{T}_{f(A)}$, then there is some $V\in \mathcal{T}_{Y}$ such that $G=V\cap f(A)$. So $g^{-1}(G)=g^{-1}(V\cap f(A))=g^{-1}(V)$ (*since the range of $g$ itself is $f(A)$*). Since $g$ is a restriction of $f$ to $A$, we can say that $g^{-1}(V)=f^{-1}(V)\cap A$. Since $f$ is quotient and $V\in \mathcal{T}_{Y}$, we have $f^{-1}(V)\in \mathcal{T}_{X}$, hence $g^{-1}(V)=g^{-1}(G)\in \mathcal{T}_{A}$. 
> Conversely if $G\subseteq f(A)$ and $g^{-1}(G)\in \mathcal{T}_{A}$, then there is some $U\in \mathcal{T}_{X}$ such that $g^{-1}(G)=A\cap U$, and since $A\in \mathcal{T}_{X}$, we conclude that $g^{-1}(G)\in \mathcal{T}_{X}$. We use the fact that $G\subseteq f(A)$ and $A$ is saturated to conclude that $g^{-1}(G)=f^{-1}(G)$, which is open in $X$, and therefore $G$ is open in $Y$ since $f$ is quotient. Therefore $g$ is quotient.
> 
> **Case 1b.** We reiterate the same argument with dual changes if $A$ is closed.
> If $F$ is closed in $f(A)$ then there is some $H$ closed in $Y$ such that $F=H\cap f(A)$. So $g^{-1}(F)=g^{-1}(H\cap f(A))=g^{-1}(H)=f^{-1}(H)\cap A$. Since $f$ is quotient we see that $f^{-1}(H)$ is closed in $X$ and so is $A$, hence $g^{-1}(F)$ is closed in $A$.
> If $F\subseteq f(A)$ and $g^{-1}(F)$ is closed in $A$, then there is some $C$ closed in $X$ such that $g^{-1}(F)=A\cap C$, which is therefore closed in $X$. Again since $F\subseteq f(A)$, and $A$ is saturated, we see that $g^{-1}(F)=f^{-1}(F)$, closed in $X$, hence $F$ is closed in $Y$. And since $F\cap f(A)=F$, we conclude that $F$ is closed in $f(A)$, and $g$ is quotient. 
> 
> **Case 2a.** If $f$ is an open map, and if $G$ is open in $f(A)$, then there is some $V$ open in $Y$ such that $G=f(A)\cap V$, so $$  A\cap f^{-1}(V) = f^{-1}(V\cap f(A)) = f^{-1}(G)=g^{-1}(G),  $$
> (*since $A$ is saturated*), and since $f^{-1}(V)$ is open in $X$, we see that $g^{-1}(G)$ is open in $A$.
> If $G\subseteq f(A)$ and $g^{-1}(G)$ is open in $A$, then there is $U$ open in $X$ such that $g^{-1}(G)=U\cap A$. Again by saturation, $f^{-1}(G)=g^{-1}(G)=U\cap A$. Now we use the assumption that $f$ is open to say that 
> $$  G = f(f^{-1}(G)) = f(U\cap A)=f(U)\cap f(A),  $$
> where $f(U)$ is open in $Y$, so $G$ is open in $f(A)$.
> 
> **Case 2b.** If $f$ is a closed map, we again reiterate the same argument dually. 
> If $F$ is closed in $f(A)$, then there is some $H$ closed in $Y$ such that $F=f(A)\cap H$, and $$  A\cap f^{-1}(H)= f^{-1}(H\cap f(A)) = f^{-1}(F) = g^{-1}(F),  $$
> which is closed in $A$ since $f^{-1}(H)$ is closed in $X$.
> And if $F\subseteq f(A)$ with $g^{-1}(F)$ closed in $A$, then there is $C$ closed in $X$ such that $g^{-1}(F)=f^{-1}(F)=A\cap C$, so now $F=f(A\cap C)= f(A)\cap f(C)$. This $f(C)$ is now closed in $Y$ since $f$ is closed, and therefore $F$ is closed in $f(A)$. <p align="Right">$\blacksquare$</p>

>[!remark]- Proof summary
> Proving a map quotient has two parts: showing continuity, and showing the reverse direction of that continuity condition. The restriction of a continuous function is continuous: the techniques used to prove this are applied with appropriation to this one direction, and there it does not require any special properties of $A$ or $f$. But to show the converse we need to arrangement of the open sets in the space to be well-behaved enough so that we can use them to show the converse criterion. 

To see how quotient maps behave under various circumstances is interesting.
The *composition* of two quotient maps is also a quotient map, which is easy to see. But then its is not necessary that a [[Function#^cb1f6f|product]] of two quotient maps is a quotient map as well. Also the quotient space of a Hausdorff space need not be Hausdorff as well. Even satisfying the $\mathbf{T_{1}}$ axiom requires special conditions on the quotient.

For quotient topologies, we can find a criterion similar to [[Product topology#^f69f0a|component-wise continuity]] for product topologies. But this involves maps *out of* quotient spaces, in contrast to maps *into* product spaces on the other hand.

>[!proposition]+ Continuity from quotient spaces
> Given a quotient map $p:X\to Y$, and another map $g:X\to Z$ to a space $Z$ such that $g$ is constant on each fibre $p ^{-1}\{ y \}$ for all $y\in Y$, $g$ *induces* a map $f:Y\to Z$ such that $g=f\circ p$. Then we can say that 
> - $f$ is continuous if and only if $g$ is continuous, and
> - $f$ is a quotient map if and only if $g$ is a quotient map.

>[!proof]-
> Firstly we define the map $f$. Since $g$ is constant on each fibre $p ^{-1}\{ y \}$, for all $y\in Y$, the image $g(p ^{-1}\{ y \})$ is a singleton in $Z$, and therefore we can uniquely define $f:Y\to Z$ such that for all $y\in Y$, $f(y)\in g(p ^{-1}\{ y \})$. Also, $f\circ p=g$, since if $x\in X$ then $g(p ^{-1}\{ p(x) \})=\{ g(x) \}$.
> Now, since $p$ is quotient and continuous, we can say that if $f$ is continuous, or quotient, then the composition $g$ is also continuous or quotient respectively. 
> For the converses, suppose $g$ is continuous. Then for any $W\in \mathcal{T}_{Z}$, we have $p ^{-1}(f^{-1}(W))=g^{-1}(W)\in \mathcal{T}_{X}$. Since $f^{-1}(W)\subseteq Y$ and $p$ is quotient, we can say that $f^{-1}(W)\in \mathcal{T}_{Y}$, and therefore $f$ is continuous.
> If $g$ is quotient, then $g$ is surjective, and for any $W\subseteq Z$, if $g^{-1}(W)\in \mathcal{T}_{X}$ then $W\in \mathcal{T}_{Z}$. Now for any $z\in Z$, there is $y\in Y$ such that $g(p ^{-1}\{ y \})=\{ z \}$, hence $f(y)=z$, so $f$ is surjective. And if $f^{-1}(W)\in \mathcal{T}_{Y}$, then since $p$ is continuous, we can say that $p ^{-1}(f^{-1}(W))=g^{-1}(W)\in \mathcal{T}_{X}$, and therefore $W\in \mathcal{T}_{Z}$, making $f$ a quotient map. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Decomposition
> Given surjective and continuous $g:X\to Z$, and the quotient space on $X/g:=\{ g^{-1}\{ z \}:z\in Z \}$, $g$ induces a bijective continuous map $f:X/g\to Z$ which is a homeomorphism if and only if $g$ is a quotient map. 
> Moreover if $Z$ is Hausdorff then so is $X/g$.
> 

>[!proof]-
> We can apply [[Canonical decomposition#^5c5ba9|canonical decomposition]] on $g$, and since it is surjective, the decomposition is of the form $g=f\circ p$ where $p$ is the canonical surjection, which is a quotient map, and $f$ is a bijection "induced" by $g$. To show that $f$ is continuous, consider any open $W\in \mathcal{T}_{Z}$, and since $g^{-1}=p ^{-1}(f^{-1}(W))$ is open in $X$, and $p$ being a quotient map, $f^{-1}(W)$ is open in $X/g$, making $f$ continuous. 
> 
> To show that $f$ is homeomorphic if and only if $g$ is a quotient map, note that for any $W\subseteq Z$, $$  g^{-1}(W)=p ^{-1}(f^{-1}(W)).  $$
> So if $g$ is quotient and $g^{-1}(W)$ is open in $X$, then $W$ is open in $Z$ and $p$ being quotient, $f^{-1}(W)$ is open in $X/g$ and $W$ is open in $Z$, so $f$ is quotient as well, hence homeomorphic.
> Conversely, if $f$ is homeomorphic, then it is quotient, and $g=f\circ p$ is a composition of quotient map, hence a quotient map itself.
> 
> Suppose $Z$ is Hausdorff and consider any two points $C_{1}\ne C_{2}\in X/g$. Then $f$ being bijective, $f(C_{1})\ne f(C_{2})\in Z$, hence there are $W_{1},W_{2}\in \mathcal{T}_{Z}$ such that $W_{1}\cap W_{2}=\emptyset$ and $f(C_{1})\in W_{1}$ and $f(C_{2})\in W_{2}$. Therefore $$  C_{1}\in f^{-1}(W_{1})\quad\text{and}\quad C_{2}\in f^{-1}(W_{2})\quad\text{and}\quad f^{-1}(W_{1})\cap f^{-1}(W_{2})=\emptyset,  $$
> which shows that $X/g$ is Hausdorff as well. <p align="Right">$\blacksquare$</p>

