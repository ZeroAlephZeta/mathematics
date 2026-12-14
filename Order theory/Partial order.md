---
tags:
  - order-theory
aliases:
  - poset
  - posets
  - partial orders
  - partial ordering
---
>[!definition]+ Partial order
> A *partial order* $(\leq)$ on a set $X$ is a reflexive, anti-symmetric, transitive [[Relation|relation]] on $X$, i.e.
>- for all $x\in X$, $x\leq x$,
>- for all $x,y\in X$, $x\leq y$ and $y\leq x$ if and only if $x=y$, and
>- for all $x,y,z\in X$, if $x\leq y$ and $y\leq z$, then $x\leq z$.

### Special subsets and elements

#### Ideals and filters

>[!definition]+ Up and down sets
> Given a poset $X$, an *up set* or *order filter* is a suborder $U\subseteq X$ such that for all $u\in U$ and $x\in X$, if $u\leq x$ then $x\in U$.
> Correspondingly, a *down set* or *order ideal* is a subset $I\subseteq X$ such that for all $i\in I$ and $x\in X$, if $x\leq i$ then $x\in I$.

>[!proposition]+ Complementation
> Given a poset $X$ and suborder $U\subseteq X$, $U$ is an up set if and only if $U^\mathrm{c}$ is a down set.

>[!proof]-
> ($\quad\Longrightarrow\quad$) Suppose $U$ is an up set. Let $v\in U^\mathrm{c}$ and let $x\in X$ with $x\leq v$. If $x\not\in U^\mathrm{c}$, i.e. $v\in U$, then $U$ being an up set we have $v\in U$, which is not possible. ($\rightarrow\leftarrow$)
> So $x\in U^\mathrm{c}$ and $U^\mathrm{c}$ is a down set.
> 
> ($\quad\Longleftarrow\quad$) It suffices to show that the complement of a down set is an up set, which is completely similar to the previous part, where if $I$ is a down set and $u\in I^\mathrm{c}$, $x\in X$ with $u\leq x$, then $$  x\in I\implies u\in I,\quad \text{so}\quad x\in I^\mathrm{c}.   $$ <p align="Right">$\blacksquare$</p>

>[!proof]- Alternative proof
> For any order map $f\in \mathrm{Hom}_{\mathsf{Pos}}(X,\mathbf{2})$, note that $f^{-1}\left\{ 0 \right\}$ is a down set and $f^{-1}\left\{ 1 \right\}$ is an up set, since if $f(i)=0$ and $x\leq i$ then $f(x)=0$ as well, and if $f(u)=1$ and $u\leq x$ then $f(x)=1$.
> Now, given a down set $U$ form the map $\pi_{U}\in \mathrm{Hom}_{\mathsf{Pos}}(X, \mathbf{2})$, such that $\pi_{U}^{-1}\left\{ 0 \right\}=U$, and $\pi_{U}^{-1}\left\{ 1 \right\}=U^\mathrm{c}$. This is an order map because if $x\leq y\in X$, then either $x,y\in U$ so both values are $0$, or $x,y\in U^\mathrm{c}$, so both values are $1$, or $x\in U$ and $y\in U^\mathrm{c}$, whence $f(x)\leq f(y)$ holds as well. It is not possible that $x\in U^\mathrm{c}$ and $y\in U$ since $U$ is a down set, so $y\in U$ and $x\leq y$ gives $x\in U$. Therefore $U^\mathrm{c}=\pi_{U}^{-1}\left\{ 1 \right\}$ is an up set.
> Similarly, given an up set $U$ we can form a map $\chi_{U}$ showing that $U^\mathrm{c}=\chi_{U}^{-1}\left\{ 0 \right\}$ is a down set. <p align="Right">$\blacksquare$</p>

^294937

>[!definition]+ Initial and final segments
> Given a poset $X$ and suborder $S\subseteq X$, the *initial segment of $S$ in $X$* and the *final segment of $S$ in $X$* are suborders of $X$ respectively given by $$  S^{\downarrow} \coloneqq \left\{ y\in X\mid \exists s\in S: y\leq s \right\} \quad \text{and}\quad S^{\uparrow} \coloneqq \left\{ y\in X\mid \exists s\in S: s\leq y \right\}, $$
> with [[Order#^a979d3|induced suborders]].
> 
> Ideals and filters of the form $\left\{ x \right\}^{\uparrow}$ and $\left\{ y \right\}^{\downarrow}$ are called *principal filters* and *principal ideals respectively.*

From definitions we see that for all $x\in X$, ${\left\{ x \right\}}^{\downarrow}\cap{\left\{ x \right\}}^{\uparrow}=\left\{ x \right\}$.

>[!proposition]+ Subsets of ideals and filters
> Given a poset $X$, suppse $U$ is a filter, $I$ is an ideal, and we have subsets $S\subseteq U$ and $T\subseteq I$. Then ${S}^{\uparrow}\subseteq U$ and ${T}^{\downarrow}\subseteq I$.

^76d716

>[!proof]-
> Suppose $u\in {S}^{\uparrow}$. Then there is $s\in S\subseteq U$ such that $s\leq u$. Since $U$ is an up set, we see that $u\in U$, so ${S}^{\uparrow}\subseteq U$.
> Dually, suppose $i\in {T}^{\downarrow}$. Then there is $t\in T\subseteq I$ such that $i\leq t$. Since $I$ is a down set, we see that $i\in I$, so ${T}^{\downarrow}\subseteq I$. <p align="Right">$\blacksquare$</p>

#### Minimal, maximal, top, and bottom

>[!definition]+ Maximal and minimal elements
> Given a poset $X$, $m\in X$ is *maximal* if $$  \forall x\in X,\quad m\leq x\implies m=x.  $$
> Correspondingly, $m\in X$ is *minimal* if $$  \forall x\in X,\quad x\leq m\implies m=x.  $$
> The sets of maximal and minimal elements of $X$ are respectively denoted $\max(X)$ and $\min(X)$.

>[!corollary]+ Antichains
> Both suborders $\max(X)$ and $\min(X)$ of a poset $X$ are [[Order#^7d6dea|antichains]].

>[!definition]+ Top and bottom elements
> Given a poset $X$, $\top_{X} \in X$ is the *top* or *maximum* or *greatest* if $x\leq \top_{X}$ for all $x \in X$ and $\bot_{X}\in X$ is the *bottom* or *minimum* or *least* if $\bot_{X}\leq x$ for all $x\in X$.
> A poset $X$ is *bounded* if both $\top_{X}$ and $\bot_{X}$ exist.

>[!corollary]+ Characterisation of elements
> For a poset $X$ and $x\in X$, the following hold:
> 1. $x$ is maximal if and only if ${x}^{\uparrow}=\left\{ x \right\}$;
> 2. $x$ is minimal if and only if ${x}^{\downarrow} = \left\{ x \right\}$;
> 3. $x$ is top if and only if ${x}^{\downarrow}=X$;
> 4. $x$ is bottom if and only if ${x}^{\uparrow}=X$.
> 5. A maximum element, if exists, is unique, and is the unique maximal element.
> 6. A minimum element, if exists, is unique, and is the unique minimal element.

>[!proposition]+ Initial and final segments
> Given poset $X$ and $x\in X$, ${x}^{\downarrow}$ and ${x}^{\uparrow}$ are down and up sets largest with $x$ as bottom and top element, and smallest containing $x$. More precisely,
> 1. ${x}^{\uparrow}$ is an up set and ${x}^{\downarrow}$ is a down set;
> 2. $\top_{{x}^{\downarrow}}=\bot_{{x}^{\uparrow}}=x$;
> 3. If a suborder $Y\subseteq X$ has $\top_{Y}=x$ then $Y\subseteq {x}^{\downarrow}$;
> 4. If a suborder $Y\subseteq X$ has $\bot_{Y}=x$ then $Y\subseteq {x}^{\uparrow}$;
> 5. If an up set $U$ contains $x$, then ${x}^{\uparrow}\subseteq U$;
> 6. If a down set $I$ contains $x$, then ${x}^{\downarrow}\subseteq I$.

>[!proof]-
> 7. Suppose $u\in {x}^{\uparrow}$ and $u\leq v$. Then $x\leq u$, so $x\leq v$, hence $v\in {x}^{\uparrow}$. Now suppose $i\in {x}^{\downarrow}$ and $j\leq i$. Then $i\leq x$, so $j\leq x$, hence $j\in {x}^{\downarrow}$.
> 8. By definition, for all $u\in {x}^{\uparrow}$ and $i\in {x}^{\downarrow}$, $i\leq x$ and $x\leq u$, so $\top_{{x}^{\downarrow}}=x$ and $\bot_{{x}^{\uparrow}}=x$.
> 9. Given suborder $Y\subseteq X$, if $\top_{Y}=x$ then for all $y\in Y$, we have $y\leq x$, i.e. $y\in {x}^{\downarrow}$, hence $Y\subseteq {x}^{\downarrow}$.
> 10. Given suborder $Y\subseteq X$, if $\bot_{Y}=x$ then for al $y\in Y$, we have $x\leq y$, i.e. $y\in {x}^{\uparrow}$, hence $Y\subseteq {x}^{\uparrow}$.
> 11. Suppose $U$ is an up set and $x\in U$. Then if $y\in {x}^{\uparrow}$, i.e. $x\leq y$ then $y\in U$ as well, hence ${x}^{\uparrow}\subseteq U$.
> 12. Suppose $I$ is a down set and $x\in I$. Then if $y\in {x}^{\downarrow}$, i.e. $y\leq x$, then $y\in I$ as well, hence ${x}^{\downarrow}\subseteq I$. <p align="Right">$\blacksquare$</p>

#### Upper and lower bounds

>[!definition]+ Upper and lower bounds
> Given a poset $X$ and a subset $S\subseteq X$, $u\in X$ is an *upper bound* of $S$ if $s\leq u$ for all $s\in S$. The suborder of all upper bounds of $S$ is denoted $S^{u}_{X}$.
> Also, $l\in X$ is a *lower bound* of $S$ if $l\leq s$ for all $s\in S$. The suborder of all lower bounds of $S$ is $S^{\ell}_{X}$.
> $$  S_{X}^{u}\coloneqq \left\{ u\in X \mid \forall s\in S, s\leq u \right\} \quad \text{and}\quad S_{X}^{\ell}\coloneqq \left\{ l\in X\mid \forall s\in S, l\leq s \right\}. $$

^b44666

>[!corollary]+ Up and down sets
> For a poset $X$ and a subset $S\subseteq X$, $S_{X}^{u}$ is a filter and $S_{X}^{\ell}$ is an ideal. Moreover, we can see that $$  \begin{align} {S}^{\uparrow} &  = \bigcup_{s\in S} {\left\{ s \right\}}^{\uparrow},  & {S}^{\downarrow} &  = \bigcup_{s\in S} {\left\{ s \right\}}^{\downarrow};  \\ S_{X}^{u} &  = \bigcap_{s\in S} \left\{ s \right\}_{X}^{u}, & S_{X}^{\ell} & =\bigcap_{s\in S}\left\{ s \right\}_{X}^{\ell}. \end{align}  $$
> So evidently, $$  S_{X}^{u}\subseteq {S}^{\uparrow} \quad \text{and}\quad S_{X}^{\ell}\subseteq {S}^{\downarrow} .  $$

>[!definition]+ Supremum and infimum
> Given a poset $X$ and a subset $S\subseteq X$, the *supremum* $\bigvee_{X}S$ or $\sup_{X}(S)$ of $S$ (if exists) is the minimum element of $S^{u}_{X}$, i.e. the least upper bound of $S$.
> Similarly, the *infimum* $\bigwedge_{X}S$ or $\inf_{X}(S)$ of $S$ (if exists) is the maximum element of $S^{\ell}_{X}$, i.e. the greatest lower bound of $S$.
> $$  \begin{align} \bigvee_{X} S \coloneqq \alpha  & \iff \alpha\in S^{u}\text{ and } \forall u\in S^{u}, \alpha\leq u.\\ \bigwedge_{X} S \coloneqq \beta  & \iff \beta\in S^{\ell}\text{ and }\forall l\in S^{\ell}, l\leq \beta. \end{align}  $$

>[!remark]- Notation
> The upper and lower bounds, and the supremum and infimum of $S$ are defined with respect to the poset $X$ itself, and the upper bounds of $S$ may change when taken as as a subset of some other suborder of $X$. This is why $X$ is incorporated into the notations $S^{u}_{X}$, $\bigvee_{X}S$, $\sup_{X}(S)$, etc.
> Sometimes the set $S$ is indexed as $S=\left\{ x_{i}: i\in I \right\}$ and the supremum or infimum is written as $\bigvee_{i\in I}x_{i}$ or $\bigwedge_{i\in I}x_{i}$. The poset $X$ is omitted from the notation in this case but this is not to be confused with $\bigvee_{I}S$ or $\bigwedge_{I}S$.
> Moreover, supremum and infimum can even be seen as a partial binary operation $\lor$ and $\land$, where we define $$  x\lor y\coloneqq \sup \left\{ x,y \right\} \quad \text{and}\quad x\land y\coloneqq \inf \left\{ x,y \right\}. $$

The existence of finite or all suprema and infima gives us the notion of a [[Lattice|lattice]].

### Constructions on posets

#### Opposite

Given a poset $(X,\leq)$ the *opposite* poset $(X,\leq ^{\mathrm{op}})$ is given by $x\leq ^{\mathrm{op}}y$ if and only if $y\leq x$.
There are a couple of other ways to interpret this opposite construction:
1. If $R_{\leq}\subseteq X\times X$ is the order relation, then $R_{\leq ^{\mathrm{op}}}$ is precisely the [[Relation#^200b05|inverse relation]] $R_{\leq}^{-1}$.
2. If $X$ is taken to be the [[Order#Order categories|order category]] then the opposite poset $(X,\leq ^{\mathrm{op}})$ is precisely the opposite category $X^{\mathrm{op}}$. In fact, we will use the notation $X^{\mathrm{op}}$ for the opposite poset despite it having the same underlying set $X$.

Results concerning the interplay of a poset with its opposite is the most basic form of duality in order theory.

>[!corollary]+ Opposite of opposite
> For any poset $X$, we have the primary duality $$  (X^{\mathrm{op}}) ^{\mathrm{op}}=X.  $$

>[!proposition]+ Up-down duality
> 1. Given a poset $X$ and suborder $U\subseteq X$, $U$ is an up set in $X$ if and only if $U^{\mathrm{op}}\subseteq X^{\mathrm{op}}$ is a down set. Similarly, $I\subseteq X$ is a down set if and only if $I^{\mathrm{op}}$.
> 2. Given a poset $X$ and any suborder $S\subseteq X$, consider the suborder $S^{\mathrm{op}}\subseteq X^{\mathrm{op}}$ of the opposite poset, with the same underlying subset $S$. Then initial segment of $S^{\mathrm{op}}$ is opposite to the final segment of $S$. $$  (S^{\mathrm{op}})^{\downarrow} = ({S}^{\uparrow} )^{\mathrm{op}}.  $$

>[!proof]-
> 1. Suppose $U\subseteq X$ is an up set. Then for any $u\in U^{\mathrm{op}}$, if $x\in X^{\mathrm{op}}$ with $x\leq ^{\mathrm{op}}u$, then $u\leq x$, so $x\in U$, hence $x\in U^{\mathrm{op}}$, making $U^{\mathrm{op}}$ a down set. It is very similarly shown that the opposite of a down set is an up set. Combining with $(U^{\mathrm{op}}) ^{\mathrm{op}}=U$, we see the claimed result.
> 2. First we show that both are equal as sets, as follows: $$  (S^{\mathrm{op}}) ^{\downarrow} = \left\{ x\in X\mid  \exists s\in S: x\leq ^{\mathrm{op}} s \right\} = \left\{ x\in X \mid \exists s\in S: s\leq x \right\}= {S}^{\uparrow} ,  $$
>    and of course $({S}^{\uparrow})^{\mathrm{op}}$ has the same underlying set ${S}^{\uparrow}$. Notice that both are suborders of $X^{\mathrm{op}}$. Therefore the equal subsets induce equal suborders $(S^{\mathrm{op}})^{\downarrow}=({S}^{\uparrow})^{\mathrm{op}}$. <p align="Right">$\blacksquare$</p>

#### Products

We define an appropriate notion of products of posets such that we get product objects in $\mathsf{Pos}$, i.e. the products satisfy the [[#^f7deb7|universal property]]. As is evident, the proof of the universal property of this product is obvious. What is *not* obvious is why this particular definition of the product is chosen and how it is decided. In short, the definition is chosen exactly such that the product given by this definition satisfies the universal property.

To "choose the definition" of the product of $P$ and $Q$, we need to find the underlying set $P\times Q$, and the order on this underlying set. We make two observations: for any poset $P$, we have $$  P\cong_{\mathsf{Pos}} \mathrm{Hom}_{\mathsf{Pos}}(\mathbf{1},P)\quad \text{and}\quad R_{\leq }\cong_{\mathsf{Set}}\mathrm{Hom}_{\mathsf{Pos}}(\mathbf{2},P).    $$
Here $R_{\leq}\subseteq P\times P$ is the order relation on $P$. Then by the same universal property of the product we see that $$  \begin{align} \overbrace{ P\times Q }^{ \mathsf{Pos} } & \cong  \mathrm{Hom}_{}(\mathbf{1},P\times Q)  \cong \mathrm{Hom}_{}(\mathbf{1},P)\times \mathrm{Hom}_{}(\mathbf{1}, Q) \cong \overbrace{ P\times Q }^{ \mathsf{Set} }, \text{ and}\\ R_{P\times Q} & \cong  \mathrm{Hom}_{}(\mathbf{2}, P\times Q)  \cong \mathrm{Hom}_{}(\mathbf{2}, P) \times \mathrm{Hom}_{}(\mathbf{2}, Q) \cong R_{P}\times R_{Q},  \end{align}    $$
where $R_{P}$, $R_{Q}$, etc. denote the respective order relations. In particular, any isotone $\mathbf{2}\to P$ is uniquely determined by a pair $(p_{1}\leq p_{2})$ in $P$. So if $\mathbf{2}\to P\times Q$ gives the pair $(p_{1},q_{1})\leq(p_{2},q_{2})$, then by the universal propertly (along with the projections), we get unique maps $\mathbf{2}\to P$ and $\mathbf{2}\to Q$ corresponding to $(p_{1}\leq p_{2})$ and $(q_{1}\leq q_{2})$. This also works the other way. Hence we get the following definition of the product poset.

>[!definition]+ Product poset (binary)
> Given posets $P$ and $Q$, we define the *product* $P\times Q$ with the order given by $$  (p_{1},q_{1}) \leq (p_{2},q_{2}) \iff (p_{1}\leq p_{2}\land q_{1}\leq q_{2}) .  $$
> The corresponding *projections* $\pi_{1}:P\times Q\twoheadrightarrow P$ and $\pi_{2}:P\times Q\twoheadrightarrow Q$ are isotones, given by $$  \pi_{1}(x,y) \coloneqq x\quad \text{and}\quad \pi_{2}(x,y) \coloneqq y,\quad \forall (x,y) \in X\times Y.  $$

It is quite obviously a poset, and also, this is also an example of a [[relation|product relation]].

>[!proposition]+ Universal property
> For any poset $R$ and isotones $f:R\to P$ and $g:R\to Q$, there is a unique $h:R\to P\times Q$ such that $\pi_{1}\circ h=f$ and $\pi_{2}\circ h=g$.
> ```tikz
> \usepackage{tikz-cd}
> \usepackage{amsmath}
> \usepackage{amsfonts}
> \begin{document}
>   
> \begin{tikzcd}[scale=1,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.2}},every label/.append style={font=\large},arrows={line width=0.6pt}]
> 
> R
>	\arrow[drr,bend left,"g"]
>	\arrow[ddr,bend right,"f"']
>	\arrow[dr,dotted,"\exists ! h"]
> & & \\
> & P\times Q 
>	\arrow[r,two heads,"\pi_1"]
>	\arrow[d,two heads,"\pi_2"]
> & Q
> \\ 
> & P
> & 
> 
> \end{tikzcd} 
> 
> \end{document}
> ```

^f7deb7

>[!proof]-
> Note that $(f,g)$ is always one such map, with $r \mapsto(f(r),g(r))$, and is isotone as well. Now, suppose there is another such map $h: R\to P\times Q$. Then we see that for each $r\in R$, $\pi_{1}(h(r))=f(r)$ and $\pi_{2}(h(r))=g(r)$, which means necessarily $h(r)=(f(r),g(r))$, i.e. $h=(f,g)$, so this map is unique. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Finite products
> Given posets $X_{1},\dots,X_{n}$, the product $X_{1}\times \cdots\times X_{n}$, also denoted $\prod_{i=1}^{n}X_{i}$, is a poset under the order $$  (x_{1},\dots ,x_{n}) \leq (y_{1},\dots ,y_{n}) \iff \forall i,\; x_{i}\leq y_{i},  $$
> along with projection isotones $\pi_{k}: \prod_{i=1}^{n}X_{i}\twoheadrightarrow X_{k}$ given by $\pi_{k}:(x_{1},\dots,x_{n})\mapsto x_{k}$.
> For poset $Z$ and isotones $f_{i}: Z\to X_{i}$, there is a unique isotone $F:Z\to \prod_{i=1}^{n}X_{i}$ such that $\pi_{k}\circ F=f_{k}$.

The product posets (with similar universal property) also exist for aribrary families of posets, not only finite ones.

>[!definition]+ Product poset
> Given a [[Indexed set|family]] $\left\{ X_{\alpha}\mid \alpha\in\Lambda \right\}$ of posets, the product $\prod_{\alpha}^{}X_{\alpha}$ is a poset with the order $$  \forall f,g\in \prod_{\alpha\in\Lambda}^{} X_{\alpha},\quad f\leq g \iff \forall\alpha\in\Lambda,\; f(\alpha) \leq g(\alpha) .  $$
> The *canonical projections* are $\pi_{\lambda}: \prod_{\alpha}^{}X_{\alpha}\twoheadrightarrow X_{\lambda}$, for all $\lambda\in\Lambda$, given by $\pi_{\lambda}:f\mapsto f(\lambda)$.

>[!proposition]+ Universal property
> Given family $\left\{ X_{\alpha}\mid\alpha\in\Lambda \right\}$ of posets, a poset $Z$ and isotones $f_{\alpha}: Z\to X_{\alpha}$ (for all $\alpha\in\Lambda$), there is a unique isotone $$  \varphi: Z \to  \prod_{\alpha\in\Lambda} X_{\alpha},   $$
> such that $\pi_{\alpha}\circ\varphi=f_{\alpha}$ for all $\alpha\in\Lambda$.

>[!proof]-
> Such an isotone $\varphi$ exists and is given as follows: $$  \forall z\in Z,\quad \varphi_{z}: \alpha \mapsto f_{\alpha}(z) .  $$
> This is an isotone since if $z_{1}\leq z_{2}\in Z$ then $f_{\alpha}(z_{1})\leq f_{\alpha}(z_{2})$ for all $\alpha\in\Lambda$, so $\varphi_{z_{1}}\leq\varphi_{z_{2}}$. Moreover, for all $\alpha\in\Lambda$, we have $$  \pi_{\alpha}\circ \varphi (z) = \pi_{\alpha}(\varphi_{z} )= \varphi_{z}(\alpha) = f_{\alpha}(z) ,\quad \forall z\in Z.   $$
> Therefore we have an isotone $\varphi:Z\to \prod_{\alpha}^{}X_{\alpha}$ such that $\pi_{\alpha}\circ\varphi=f_{\alpha}$ for all $\alpha\in\Lambda$.
> 
> Suppose there is some $\psi:Z\to \prod_{\alpha}^{}X_{\alpha}$ such that $\pi_{\alpha}\circ\psi=f_{\alpha}$ for all $\alpha\in\Lambda$. Then note that for all $z\in Z$ and $\alpha\in\Lambda$, we have $$  \psi_{z}(\alpha) = \pi_{\alpha}(\psi_{z}) = f_{\alpha}(z) =\varphi_{z}(\alpha),   $$
> therefore $\psi_{z}=\varphi_{z}$ for all $z\in Z$, giving $\psi=\varphi$, so indeed this isotone $\varphi$ is unique. <p align="Right">$\blacksquare$</p>

#### Coproducts

>[!definition]+ Coproduct poset
> Given a family $\left\{ (X_{\alpha},\leq_{\alpha})\mid\alpha\in\Lambda \right\}$ of posets, the coproduct $\coprod_{\alpha}X_{\alpha}$ is the set $$  \coprod_{\alpha\in\Lambda} X_{\alpha} \coloneqq \bigcup_{\alpha\in\Lambda} \left\{ \alpha \right\}\times X_{\alpha},  $$
> with the order being such that $(\alpha,x)\leq(\beta,y)$ if and only if $\alpha\leq \beta$ and $x\leq_{\alpha}y$.
> 
> In simplified notation, if the sets $X_{\alpha}$ are treated as disjoint, then $\coprod_{\alpha}X_{\alpha}=\bigcup_{\alpha}X_{\alpha}$ is ordered as follows: $$  \forall x,y\in \coprod_{\alpha\in\Lambda} X_{\alpha},\quad x\leq y \iff \exists \lambda\in\Lambda: x,y\in X_{\lambda} \text{ and } x\leq_{\lambda} y.  $$
> The canonical inclusions $\iota_{\lambda}:X_{\lambda}\hookrightarrow \coprod _{\alpha} X_{\alpha}$ are given by $\iota_{\alpha}: x \mapsto (\alpha,x)$.

>[!proposition]+ Universal property
> Given a family $\left\{ X_{\alpha} \mid\alpha\in\Lambda \right\}$ of posets, a poset $Z$ and isotones $g_{\alpha}:X_{\alpha}\to Z$, there is a unique $\gamma: \coprod_{\alpha}X_{\alpha}\to Z$ such that $\gamma \circ\iota_{\alpha}=g_{\alpha}$.

>[!proof]-
> We define $\gamma$ by $\gamma:(\alpha,x)\mapsto g_{\alpha}(x)$. This is an isotone since if $(\alpha,x)\leq(\beta,y)$ then $\alpha=\beta$, and $g_{\alpha}(x)\leq g_{\beta}(y)$, so $\gamma(\alpha,x)\leq \gamma(\beta,y)$.
> Also, for any $\alpha\in\Lambda$, and $x\in X_{\alpha}$, we see that $$  (\gamma \circ \iota_{\alpha}) (x)  = \gamma(\iota_{\alpha}(x) ) = \gamma(\alpha,x) =g_{\alpha}(x) ,  $$
> so indeed $\gamma \circ\iota_{\alpha}=g_{\alpha}$.
> 
> Now suppose there is some isotone $\varphi: \coprod_{\alpha}X_{\alpha}\to Z$ such that $\varphi \circ \iota_{\alpha}=g_{\alpha}$. Then notice that necessarily $\varphi$ is given by $$  \varphi(\lambda,x) =(\varphi \circ \iota_{\lambda}) (x) = g_{\lambda}(x) =\gamma(\lambda,x) ,\quad \forall(\lambda,x) \in \coprod_{\alpha} X_{\alpha} , $$
> so $\varphi=\gamma$, so this isotone $\gamma$ is unique. <p align="Right">$\blacksquare$</p>

>[!definition]+ Ordinal sum
> Given a poset $\Lambda$ and a family $\left\{ X_{\alpha}\mid\alpha\in\Lambda \right\}$ of posets indexed by $\Lambda$, the *ordinal sum* $\displaystyle{ \bigoplus_{\alpha\in\Lambda}X_{\alpha} }$ is the set $\coprod_{\alpha}X_{\alpha}$ with the order $$  (\alpha,x) \leq (\beta,y) \iff \begin{cases} \alpha < \beta  & (\alpha\ne \beta) \; \text{or}\\ x\leq y & (\alpha=\beta) \end{cases}  $$

#### Poset of ideals

>[!definition]+ Poset of ideals
> Given a poset $X$, the *poset $\mathcal{O}(X)$ of ideals of $X$* is the set of all ideals (down sets) of $X$, ordered by inclusion.

Notice that $\mathcal{O}(X)$ is a suborder of $\mathcal{P}(X)$, the power set of $X$ (ordered by inclusion).

The following are two categorical lemmas for the next proposition.

>[!lemma]- Two isomorphisms
> 1. For posets $X$ and $Y$, we have the canonical isomorphism $$  \mathrm{Hom}_{\mathsf{Pos}}(X^{\mathrm{op}},Y^{\mathrm{op}}) \cong \mathrm{Hom}_{\mathsf{Pos}}(X,Y) ^{\mathrm{op}}.  $$
> 2. For isomorphic posets $X\cong Y$, the following isomorphism is natural in $Z$: $$  \mathrm{Hom}_{\mathsf{Pos}}(Z,X) \cong \mathrm{Hom}_{\mathsf{Pos}}(Z,Y) .  $$

>[!proof]-
> 1. This isomorphis is canonical. For brevity we denote $$  H_{1}\coloneqq \mathrm{Hom}_{\mathsf{Pos}}(X^{\mathrm{op}},Y^{\mathrm{op}}) \quad \text{and}\quad H_{2}\coloneqq \mathrm{Hom}_{\mathsf{Pos}}(X,Y) ^{\mathrm{op}}.  $$
>    We construct two order maps $\underline{(-)}: H_{1}\to H_{2}$ and $\overline{(-)}:H_{2}\to H_{1}$ as follows, and show that they are inverses.
>    For $f\in H_{1}$, define $\underline{f}\in H_{2}$ by $\underline{f}(x)\coloneqq f(x)$ for all $x\in X$, and for $g\in H_{2}$, define $\overline{g}\in H_{1}$ by $\overline{g}(x)\coloneqq g(x)$ for all $x\in X$. These are indeed well-defined since if $f: X^{\mathrm{op}}\to Y^{\mathrm{op}}$ then for $x_{1}\leq x_{2}$, i.e. $x_{2}\leq ^{\mathrm{op}}x_{1}$, we have $$\underline{f}(x_{2})=f(x_{2})\leq ^{\mathrm{op}} f(x_{1})=\underline{f}(x_{1}),$$
>    i.e. $\underline{f}(x_{1})\leq \underline{f}(x_{2})$. So $\underline{f}\in H_{2}$. Similarly, if $g\in H_{2}$ then for $x_{1}\leq ^{\mathrm{op}}x_{2}$ i.e. $x_{2}\leq x_{1}$, we see that $$\overline{g}(x_{2})=g(x_{2})\leq g(x_{1})=\overline{g}(x_{1}),$$
>    i.e. $\overline{g}(x_{1})\leq ^{\mathrm{op}}\overline{g}(x_{2})$. So $\overline{g}\in H_{1}$ as well.
>    Now suppose $f_{1}\leq f_{2}\in H_{1}$, so for all $x\in X$, we have $f_{1}(x)\leq ^{\mathrm{op}}f_{2}(x)$, i.e. $$  \underline{f_{2}}(x) = f_{2}(x) \leq f_{1}(x) =\underline{f_{1}}(x) ,  $$
>    which means $\underline{f_{2}}\leq \underline{f_{1}}$, i.e. $\underline{f_{1}}\leq ^{\mathrm{op}}\underline{f_{2}}$. Therefore $\underline{(-)}$ is an order map.
>    Also suppose $g_{1}\leq ^{\mathrm{op}}g_{2}\in H_{2}$, so for all $x\in X$, we have $g_{2}(x)\leq g_{1}(x)$, so $$  \overline{g_{1}}(x) = g_{1}(x) \leq ^{\mathrm{op}} g_{2}(x) =\overline{g_{2}}(x) ,  $$
>    which means $\overline{g_{1}}\leq \overline{g_{2}}$. Therefore $\overline{(-)}$ is an order map as well.
>    Moreover, since both $\underline{(-)}$ and $\overline{(-)}$ are $\mathrm{id}_{Y^{X}}$ as set maps, they are inverses of each other, and therefore are isomorphisms, and we have $$  \mathrm{Hom}_{\mathsf{Pos}}(X^{\mathrm{op}},Y^{\mathrm{op}})\cong \mathrm{Hom}_{\mathsf{Pos}}(X,Y) ^{\mathrm{op}}.   $$
> 2. Given an isomorphism $\varphi: X\to Y$, we form the isomorphism $$\varphi_{*}:\mathrm{Hom}_{}(Z,X)\to \mathrm{Hom}_{}(Z,Y)$$ natural in $Z$, given by $f\mapsto \varphi \circ f$. Given any order map $\alpha:Z\to Z'$, the map $\alpha^{*}$ induced by $\alpha$ is given by $f\mapsto f\circ\alpha$ for all $f\in \mathrm{Hom}_{}(Z',W)$ (for any poset $W$). Clearly, $\alpha^{*}\varphi_{*}=\varphi_{*}\alpha^{*}$, so $\varphi_{*}$ is natural in $Z$. Also, it is an isomorphism since $\varphi$ is, so $(\varphi_{*})^{-1}=(\varphi ^{-1})_{^{*}}$. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Dualities
> 1. The poset of ideals is canonically opposite to the [[Order maps#Enrichment|poset]] $\mathrm{Hom}_{\mathsf{Pos}}(X,\mathbf{2})$ of order maps: $$  \mathcal{O}(X)^{\mathrm{op}} \cong \mathrm{Hom}_{\mathsf{Pos}}(X,\mathbf{2}) .  $$
> 2. The ideals of the opposite poset $X^{\mathrm{op}}$ form a poset opposite to the ideals of $X$, i.e. $$\mathcal{O}(X^{\mathrm{op}})\cong \mathcal{O}(X)^{\mathrm{op}}.$$

>[!proof]-
> 1. The ansatz is the same as [[#^294937|this proof]]. Given an ideal $I\in \mathcal{O}(X)$, define the order map $\pi_{I}\in \mathrm{Hom}(X,\mathbf{2})$ given by $\pi_{I}(x)=0\iff x\in I$. Given any map $f\in \mathrm{Hom}_{}(X,\mathbf{2})$ define the ideal $\mathrm{ker}(f)\coloneqq f^{-1}\left\{ 0 \right\}$. This gives us functions $\pi$ and $\mathrm{ker}$ between $\mathcal{O}(X)$ and $\mathrm{Hom}_{}(X,\mathbf{2})$.
>    >[!claim]+ 
>    > The functions $\pi: \mathcal{O}(X)^{\mathrm{op}}\to \mathrm{Hom}_{}(X,\mathbf{2})$ and $\mathrm{ker}: \mathrm{Hom}_{}(X,\mathbf{2})\to \mathcal{O}(X)^{\mathrm{op}}$ are order maps and inverses of each other, therefore isomorphisms.
>    
>    >[!proof]-
>    > - Firstly, $\pi: \mathcal{O}(X)^{\mathrm{op}}\to \mathrm{Hom}_{}(X,\mathbf{2})$ is an order map, since if $J\subseteq ^{\mathrm{op}}I\in \mathcal{O}(X)^{\mathrm{op}}$, i.e. $I\subseteq J\in \mathcal{O}(X)$ are ideals, then notice that for all $x\in X$, $$  x\in I \quad \text{or} \quad x\in J\setminus I\quad \text{or} \quad x\in J^\mathrm{c}.   $$
>    >   These correspond to the following exhaustive cases: $$  \pi_{I }(x) =\pi_{J}(x) =0\quad \text{or}\quad \pi_{I}(x) =1,\,\pi_{J}(x) =0\quad \text{or}\quad \pi_{I}(x) =\pi_{J}(x) =1.  $$
>    >   In all cases we see that $\pi_{I}(x)\geq \pi_{J}(x)$. Therefore necessarily $\pi_{J}\leq \pi_{I}$.
>    > - Secondly, $\mathrm{ker}$ is an order map since if $f\leq g\in \mathrm{Hom}_{}(X,\mathbf{2})$, then for all $x\in X$, if $g(x)=0$ then $f(x)=0$ as well, so $$  \mathrm{ker}(g) = g^{-1}\left\{ 0 \right\} \subseteq f^{-1}\left\{ 0 \right\}=\mathrm{ker}(f),  $$
>    >   i.e. $\mathrm{ker}(f)\subseteq ^{\mathrm{op}}\mathrm{ker}(g)$.
>    > - Lastly, the maps $\pi$ and $\mathrm{ker}$ are inverses of each other since by definition $x\in \mathrm{ker}(\pi_{I})$ if and only if $x\in I$, so $\mathrm{ker}\circ\pi=\mathrm{id}_{\mathcal{O}(X)^{\mathrm{op}}}$ and for any $f\in \mathrm{Hom}_{}(X,\mathbf{2})$, note that $\pi_{\mathrm{ker}(f)}(x)=0$ if and only if $f(x)=0$, so $f=\pi_{\mathrm{ker}(f)}$, so again $\pi \circ\mathrm{ker}=\mathrm{id}_{\mathrm{Hom}_{}(X,\mathbf{2})}$. <p align="Right">$\blacksquare$</p>
>    
>    Therefore we have $\mathcal{O}(X)^{\mathrm{op}}\cong\mathrm{Hom}_{\mathsf{Pos}}(X,\mathbf{2})$, and of course $\mathcal{O}(X)\cong\mathrm{Hom}_{\mathsf{Pos}}(X,\mathbf{2})^{\mathrm{op}}$.
> 2. The proof is the following chain of isomorphisms: $$  \mathcal{O}(X^{\mathrm{op}}) \cong \mathrm{Hom}_{}(X^{\mathrm{op}},\mathbf{2})^{\mathrm{op}} \cong  \mathrm{Hom}_{}(X,\mathbf{2}^{\mathrm{op}}) \cong  \mathrm{Hom}_{}(X,\mathbf{2}) \cong \mathcal{O}(X) ^{\mathrm{op}}.   $$
>    The first and last ones are from the first part, the middle two are from the lemma. <p align="Right">$\blacksquare$</p>

## Examples

