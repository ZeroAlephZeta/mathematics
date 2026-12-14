---
tags:
  - order-theory
---

##### Definitions

>[!definition]+ Preorder
> A *preorder* $(\epsilon)$ on a set $X$ is a reflexive and transitive [[relation]]. That is,
>- for all $x\in X$, $x\;\epsilon\; x$, and
>- if $x\;\epsilon\; y$ and $y\;\epsilon\; z$ then $x\;\epsilon\; z$.

>[!definition]+ Partial order
> A *partial order* $(\leq)$ on a set $X$ is a reflexive, anti-symmetric, transitive relation on $X$, i.e.
>- for all $x\in X$, $x\leq x$,
>- for all $x,y\in X$, $x\leq y$ and $y\leq x$ if and only if $x=y$, and
>- for all $x,y,z\in X$, if $x\leq y$ and $y\leq z$, then $x\leq z$.

^e5d9dc

In a preorder, there are two extreme ways to incorporate symmetry. One is (complete) symmetry, giving us an equivalence relation, and the other is antisymmetry, giving us a partial order. These heuristics connect in a rather nice way, as follows. Preorders are not very common, in fact most results in order theory only concern posets.

>[!proposition]+ Partial order from preorder
> Given a set $X$ with a preorder $(\epsilon)$ on it, the relation $(\sim)$ on $X$ define by $x\sim y$ if and only if $x\;\epsilon\;y$ and $y\;\epsilon\;x$ is an [[equivalence]] and $(\epsilon)$ induces a partial order on the [[Equivalence#^678b54|quotient]] $X/\sim$.

>[!proof]-
> First we show that $(\sim)$ given by $x\sim y$ if and only if $x\;\epsilon\;y$ and $y\;\epsilon\;x$ is an equivalence.
> >[!proof]-
> > Since $\epsilon$ is a preorder, $x\;\epsilon\;x$ for all $x\in X$, so $x\sim x$.
> > If $x\sim y$ then $x\;\epsilon\;y$ and $y\;\epsilon\;x$, so $y\;\epsilon\;x$ and $x\;\epsilon\;y$, which means $y\sim x$.
> > If $x\sim y$ and $y\sim z$ then $$  x\;\epsilon\;y \land y\;\epsilon\;x\land y\;\epsilon\; z \land z\;\epsilon\;y \Longrightarrow (x\;\epsilon\;y \land y\;\epsilon\; z)\land (y\;\epsilon\;x\land z\;\epsilon\;y) \Longrightarrow x\;\epsilon\;z \land z\;\epsilon\; x,  $$
> > which means $x\sim z$.
> > Therefore $(\sim)$ is reflexive, symmetric, and transitive on $X$, hence an equivalence. <p align="Right">$\blacksquare$</p>
> 
> Now on $X/\sim$ induce a relation $(\leq)$ from $(\epsilon)$ given by $\alpha\leq \beta$ if and only if $x\;\epsilon\;y$ for all $x\in \alpha$ and $y\in \beta$. We show that this is a well-defined partial order on $X/\sim$.
> >[!claim]+ 
> > The relation $(\leq)$ on $X/\sim$ defined above is a partial order, and moreover, if there are $x\in \alpha$ and $y\in \beta$ such that $x\;\epsilon\;y$ then for all $x\in \alpha$ and $y\in \beta$, $x\;\epsilon\;y$ holds.
>
> >[!proof]-
> > Consider $\alpha,\beta\in X/\sim$. If there are $x_{0}\in\alpha$ and $y_{0}\in\beta$ such that $x_{0}\;\epsilon\; y_{0}$, then for any $x\in\alpha$ and $y\in \beta$, by the definition of $(\sim)$ and transitivity of $(\epsilon)$, we have $$  (x \;\epsilon\; x_{0}) \land(x_{0}\;\epsilon\;y_{0})\land(y_{0}\;\epsilon\;y) \Longrightarrow x\;\epsilon\;y . $$
> > Therefore if $x\;\epsilon\;y$ holds for any $x\in \alpha,y\in \beta$, then it holds for all such.
> > 
> > For any $\alpha\in X/\sim$, since $\alpha\ne \emptyset$, there is $x\in \alpha$ with $x\;\epsilon\;x$, hence $\alpha\leq \alpha$, so $(\leq)$ is reflexive.
> > Suppose $\alpha\leq \beta$ and $\beta\leq \alpha$ for $\alpha,\beta\in X/\sim$. Then for all $x\in\alpha$ and $y\in \beta$, $x\;\epsilon\;y$ and $y\;\epsilon\;x$ hold simultaneously, hence $x\sim y$. Hence if $x\in \alpha$ and $y\in \beta$ then $x\in \beta$ and $y\in \alpha$, hence $\alpha \subseteq \beta$ and $\beta \subseteq \alpha$, i.e. $\alpha=\beta$. Therefore $(\leq)$ is antisymmetric.
> > Suppose $\alpha\leq \beta$ and $\beta\leq \gamma$ for $\alpha,\beta,\gamma\in X/\sim$. Then for any $x\in \alpha$, $y\in \beta$ and $z\in \gamma$, we have $$  (x\;\epsilon\;y) \land (y\;\epsilon\; z) \Longrightarrow x\;\epsilon\; z, $$
> > which means $\alpha\leq\gamma$, so $(\leq)$ is transitive. <p align="Right">$\blacksquare$</p>
> 
> This shows that $(\leq)$ as defined is a partial order on $X/\sim$ induced by $(\epsilon)$. <p align="Right">$\blacksquare$</p>

Moreover, in a preorder there are extreme ways to incorporate connectivity as well. A preorder could be totally *connected*, whence any pair of elements are comparable, i.e. for all $x,y\in X$, $x\leq y$ or $y\leq x$. Or it could be totally *disconnected*, i.e. no two distinct elements are connected. The interaction between symmetry and connectivity is given by the following table:

| preorder      | connected              | disconnected         |
| ------------- | ---------------------- | -------------------- |
| symmetric     | indiscrete equivalence | discrete equivalence |
| antisymmetric | total order, or chain  | antichain            |


>[!definition]+ Total order
> A *total* or *linear order* on a set $X$ is a partial order $(\leq)$ such that for all $x,y\in X$, $x\leq y$ or $y\leq x$. This is the same as saying that **trichotomy** holds: $$  \forall x,y\in X, \quad x<y\quad \text{or}\quad x=y\quad \text{or}\quad y<x.  $$

^fe124d

>[!definition]+ Posets, chains, and antichains
> An *ordered set* $(X,\epsilon)$ is just a set $X$ with some order relation $(\epsilon)$ on it.
>- A *partially ordered set* or *poset* $(X,\leq)$ is a set $X$ with a [[Order#^e5d9dc|partial order]] $(\leq)$ on it.
>- A *totally ordered set* or *liearly ordered set* or *chain* is a set with a [[Order#^fe124d|total order]] on it.
>- An *antichain* is an ordered set where no two elements are comparable, i.e. $x\leq y$ if and only if $x=y$.

^7d6dea

>[!remark]+ Chains and antichains
> The term *chain* is also used to mean a totally ordered subset of a poset. Similar convention holds for antichains.

>[!remark]+ Notation
> We often use $y\geq x$ in place of $x\leq y$. The *strict order* $x<y$ means $x\leq y$ and $x\ne y$. Similarly, we often use $y>x$ to mean $x<y$.
> Also, we say things like "let $X$ be  a poset" when the order is understood implicitly.

### Special elements and subsets

>[!definition]+ Suborder
> A preorder $(Y,\leq)$ is a *suborder* of $(X,\trianglelefteq)$ if $Y\subseteq X$ and for all $y_{1},y_{2}\in Y$, $y_{1}\leq y_{2}$ if and only if $y_{1}\trianglelefteq y_{2}$.

>[!proposition]+ Characterisation of suborders
> Given preorders $(X, \trianglelefteq)$ and $(Y,\leq)$ with $Y\subseteq X$ as sets, and order relations $R_{\trianglelefteq}\subseteq X\times X$ and $R_{\leq}\subseteq Y\times Y$, $Y$ is a suborder of $X$ if and only if $R_{\leq } = R_{\trianglelefteq }\cap (Y\times Y)$.

>[!proof]-
> ($\quad\Longrightarrow\quad$) Suppose $Y$ is a suborder of $X$. Then for $(y_{1},y_{2})\in Y\times Y$, if $(y_{1},y_{2})\in R_{\leq}$ then $(y_{1},y_{2})\in R_\trianglelefteq$. So $R_{\leq}\subseteq R_{\trianglelefteq}$, hence $R_{\leq}\subseteq R_{\trianglelefteq}\cap(Y\times Y)$. Also, if $(y_{1},y_{2})\in R_{\trianglelefteq}$ and $(y_{1},y_{2})\in Y\times Y$ then $(y_{1},y_{2})\in R_{\leq}$, so $R_{\trianglelefteq}\cap(Y\times Y)\subseteq R_{\leq}$. Therefore we have $R_{\leq}=R_{\trianglelefteq}\cap(Y\times Y)$.
> ($\quad\Longleftarrow\quad$) Suppose we have $R_{\leq}=R_{\trianglelefteq}\cap(Y\times Y)$. Then we see that for all $y_{1},y_{2}\in Y$, $y_{1}\leq y_{2}$ if and only if $y_{1}\trianglelefteq y_{2}$. So $Y$ is a suborder of $X$. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Induced suborder
> Given a preorder $(X,\leq)$ and subset $Y\subseteq X$, we have the *induced suborder* $(Y,\trianglelefteq)$ with the order relation given by $R_{\trianglelefteq}\coloneqq R_{\leq}\cap(Y\times Y)$.

^a979d3

>[!definition]+ Maximal and minimal elements
> An element $x$ of a preorder $(X,\leq)$ is *maximal* if $x\leq y$ implies $x=y$ for all $y\in X$, and is *minimal* if $y\leq x$ implies $x=y$ for all $y\in X$.

>[!definition]+ Maximum and minimum elements
> An element $x$ of a preorder $(X,\leq)$ is *maximum* if $y\leq x$ for all $y\in X$, and is *minimum* if $x\leq y$ for all $y\in X$.

Despite the fact that we can define these concepts for preorders, their true importance lies in the study of posets.

### Order categories

^798db3

Reflexivity and transitivity are exactly enough to give enough structure to a preorder as to turn it into a category. A preorder thereby can be seen as a *sparse* category, in which between any two objects (elements of the preorder) there is at most one morphism, corresponding to whether the objects are comparable or not.
In other words, given a preorder $X$, we have a category $(X,\leq)$ with $\mathrm{obj}(X)=X$ and for all $x,y\in X$, $\mathrm{Hom}_{X}(x,y)=\left\{ (x,y) \right\}\cap R_{\leq}$, i.e. singleton if $x\leq y$ and empty otherwise.
However, due to sparse use, order categories are almost exclusively based on posets.

The category of all posets with order maps between them is $\mathsf{Pos}$. It is a full subcategory of $\mathsf{Cat}$, the category of small categories, since each poset in itself is a small category, and the order maps are precisely the functors between such categories. This category $\mathsf{Pos}$ has a final object, the singleton, and can be taken to have the empty set as an initial object.

## Examples

#### Small chains and antichains

For $n\in \mathbb{N}$ there is the chain $\mathbf{n}$ and the antichain $\bar{\mathbf{n}}$ given with $\mathbf{n}$ carrying the usual order as an ordinal. The chains $\mathbf{1}$, $\mathbf{2}$, $\mathbf{3}$ are displayed as follows:
```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\begin{document}
\begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

0 \arrow[loop above] &
0 \arrow[loop above] \arrow[r] &
1 \arrow[loop above] &
0 \arrow[loop above] \arrow[r] &
1 \arrow[loop above] \arrow[r] &
2 \arrow[loop above]

\end{tikzcd}
\end{document}
```
There are the chains $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$ as well, and their corresponding antichains $\bar{\mathbb{N}}$, $\bar{\mathbb{Z}}$, and $\bar{\mathbb{Q}}$.

#### Subobject posets

For any set $X$, the power set $\mathcal{P}(X)$ is an imporant example of a poset. Similarly, for any category $\mathsf{C}$ of structured sets, or any category with a notion of subobjects, for any object $X\in \mathsf{C}$, there is a poset $\mathrm{Sub}_{\mathsf{C}}(X)$ of $\mathsf{C}$-subobjects of $X$. 

Often these posets carry a significant amount of structure on the poset, and more often than not they are lattices (with even more structure). For example, for any set $X$, the power set $\mathcal{P}(X)$ is a complete atomic Boolean algebra. For a vector space $V$, the poset $\mathrm{Sub}(V)$ of its subspaces is a modular lattice.

#### Functions into ordered sets

Given any set $S$ and ordered set $X$, the set $X^{S}$ of functions is an ordered set as well (respectively preorder or partial order). This also gives us the [[Order maps#Enrichment|enrickment]] of $\mathsf{Pos}$ over itself.