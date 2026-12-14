---
tags:
  - order-theory
---
With every new mathematical object comes a notion of maps between various instances of such objects. For [[Order#^7d6dea|ordered sets]], we consider monotone maps, etc. between them.

>[!definition]+ Order map
> Given [[Order#^7d6dea|preordered sets]] $(X,\leq)$ and $(Y,\trianglelefteq)$, a *monotone map* or *order map* $f:(X,\leq)\to(Y,\trianglelefteq)$ is a [[Function|set-function]] such that $$  \forall x,y\in X, \quad x\leq y\implies  f(x)\trianglelefteq  f(y).  $$

>[!remark]- Identity map
> Identity functions are also ordered maps from any ordered set to itself.

>[!definition]+ Order isomorphism
> Given two preordered sets $(X,\leq)$ and $(Y,\trianglelefteq)$, an *order isomorphism* between them is an order map $f:X\to Y$ such that there is order map $g:Y\to X$ such that $$  g\circ f=\mathrm{id}_{X}\quad \text{and}\quad f\circ g=\mathrm{id}_{Y}.  $$
> If there exists some order isomorphism between $X$ and $Y$ then the ordered sets are called *order isomorphic* or *of the same order type*.

>[!proposition]+ Characterisation of isomorphism
> An order map $f:(X,\leq)\to(Y,\trianglelefteq)$ is an order isomorphism if and only if $f:X\to Y$ is a [[Function#^756c85|bijection]] and $$  \forall x,y\in X,\quad x\leq y\iff f(x)\trianglelefteq f(y).  $$

^404add

>[!proof]- 
> ($\quad\Longrightarrow\quad$) Let $f$ be an order isomorphism with inverse $f^{-1}$. Since $f$ and $f^{-1}$ are both set-functions inverse to each other, we can conclude that $f$ and $f^{-1}$ are both bijective. By the definition of order map, if $x\leq y$ then $f(x)\trianglelefteq f(y)$. Also, if $f(x)\trianglelefteq f(y)$ then $$  x = f^{-1}(f(x)) \leq f^{-1}(f(y)) = y.  $$
> 
> ($\quad\Longleftarrow\quad$) Let $f$ be a bijective map with inverese $f^{-1}$ such that for all $x,y\in X$, $x\leq y$ if and only if $f(x)\trianglelefteq f(y)$. Then we claim that $f^{-1}$ is also an order map. Suppose $w\trianglelefteq z$ in $Y$, then there are $x,y\in X$ such that $w=f(x)$ and $z=f(y)$, so $f(x)\leq f(y)$. Then $$  f^{-1}(w) = f^{-1}(f(x)) = x\leq y= f^{-1}(f(y)) = f^{-1}(z).  $$
> Therefore $f:X\to Y$ and $f^{-1}:Y\to X$ are order maps such that $f^{-1}\circ f=\mathrm{id}_{X}$ and $f\circ f^{-1}=\mathrm{id}_{Y}$, so $f$ is an order isomorphism. <p align="Right">$\blacksquare$</p>

>[!definition]+ Order embedding
> Given preorders $X$ and $Y$, an order embedding $j: X\hookrightarrow Y$ is an order map such that the mapping with image $\tilde{j}: X\to \mathrm{im}(j)$ is an order isomorphism, where $\mathrm{im}(j)\subseteq Y$ has the induced suborder.

^171585

>[!proposition]+ Characterisation of embedding
> An order map $f:X\to Y$ is an embedding if and only if $f$ is [[Function#^91e8f7|injective]], and for all $x,x'\in X$, $x\leq x'$ if and only if $f(x)\leq f(x')$.

^f0d57a

>[!proof]-
> ($\quad\Longrightarrow\quad$) Suppose $f$ is an embedding. Since it induces an isomorphism hence a bijection with its image, it is injective. Now, for $x\leq x'\in X$, being an order map, $f(x)\leq f(x')$. And, if $f(x)\leq f(x')\in Y$, [[#^404add|then]] $x\leq x'\in X$ as well, since $f$ induces an isomorphism with its image.
> 
> ($\quad\Longleftarrow\quad$) Suppose $f$ is injective and for all $x,x'\in X$, we have $x\leq x'$ if and only if $f(x)\leq f(x')$. Since $f$ is injective, we have an induced bijection $\tilde{f}:X\to \mathrm{im}(f)$ with the image, such that $\tilde{f}(x)=f(x)$ for all $x\in X$. This $\tilde{f}$ is an order isomorphism since it is bijectivee and for all $x,x'\in X$, we have $$  x\leq x' \iff f(x) \leq f(x') \iff  \tilde{f}(x) \leq \tilde{f}(x') .  $$
> Therefore $f$ induces an order isomorphism $\tilde{f}$ with its image and is an embedding. <p align="Right">$\blacksquare$</p>

### Enrichment

^70c5a2

>[!proposition]+ Set of monotone maps
> Let $X$ and $Y$ be ordered sets and $\mathrm{Hom}_{\leq}(X,Y)$ be the set of ordered maps $X\to Y$.
> - If $X$ and $Y$ are preorders, so is $\mathrm{Hom}_{\leq}(X,Y)$.
> - If $X$ and $Y$ are posets, so is $\mathrm{Hom}_{\leq}(X,Y)$.

>[!proof]-
> We define the following preorder on $\mathrm{Hom}_{\leq}(X,Y)$, given by $f\leq g$ if and only if $f(x)\leq g(x)$ for all $x\in X$. 
> If $X$ and $Y$ are preorders, then this gives us a preorder on $\mathrm{Hom}_{\leq}(X,Y)$:
> 1. Since $f(x)\leq f(x)$ for all $x\in X$ for all $f\in \mathrm{Hom}_{\leq}(X,Y)$, so $f\leq f$.
> 2. If $f\leq g$ and $g\leq h$, then for all $x\in X$, we have $f(x)\leq g(x)\leq h(x)$, so $f\leq h$ as well.    
> If $X$ and $Y$ are posets, then this gives us a partial order on $\mathrm{Hom}_{\leq}(X,Y)$:
> 3. If $f\leq g$ and $g\leq f$ then for all $x\in X$, $f(x)\leq g(x)$ and $g(x)\leq f(x)$, so $f(x)=g(x)$, hence $f=g$. <p align="Right">$\blacksquare$</p>

