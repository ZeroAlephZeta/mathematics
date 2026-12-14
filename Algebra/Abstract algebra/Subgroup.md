---
context:
  - "[[Abstract algebra]]"
  - "[[Algebra/Abstract algebra/Group theory]]"
tags:
  - algebra
  - abstract-algebra
  - group-theory
---

>[!definition]+ Subgroup
> Given a [[Group|group]] $G$, a *subgroup* $H\leq G$ is a a subset $H\subseteq G$ such that $H$ is also a group under the restriction of the operation of $G$ to $H$.

>[!proposition]- Trivial subgroups
> For any group $G$, the trivial group $\left\{ e_{G} \right\}$ and $G$ itself are subgroups of $G$.

>[!proof]-
> The trivial group is a group, and is a subset of $G$. The group itself forms a group under its operation. Therefore $\left\{ e_{G} \right\},G\leq G$. <p align ="Right"> $\blacksquare$ </p>

>[!proposition]+ Subgroup identity
>1. For a group $G$ and a subgroup $H\leq G$ of it, the identities are the same, i.e. $e_{H}=e_{G}$.
>2. For a group $G$, a nonempty subset $\emptyset\ne H\subseteq G$ is a subgroup if and only if $ab^{-1}\in H$ for all $a,b\in H$.

^01e143

>[!proof]-
>1. Since $H\ne \emptyset$, there is $h\in H$, $$  h^{-1}\in H \text{ and } hh^{-1}=e_{G}\in H. $$
>   Moreover, for all $h\in H$, $e_{G}h=he_{G}=h$, since $h\in G$ as well. [[Group#^cb0bbb|Therefore]] necessarily $e_{H}=e_{G}$.
>2. ($\quad\Longrightarrow\quad$) Follows trivially from the definition of a group.
>   ($\quad\Longleftarrow\quad$) We already know that the operation is associative. Since $H\ne \emptyset$, there is $h\in H$, so by the condition, $hh^{-1}=e_{G}\in H$, and is the identity of $H$ as well. Moreover, for any $h\in H$, $e_{G}h^{-1}=h^{-1}\in H$ such that $hh^{-1}=h^{-1}h=e_{G}=e_{H}$, so every element has an inverse in $H$. Therefore $H$ is a subgroup of $G$. <p align="Right">$\blacksquare$</p>


### Subgroups from homomorphisms

>[!proposition]+ Image subgroup
> For any homomorphism $\varphi: G\to H$, the image $\varphi(G')$ of any subgroup $G'\leq G$ of $G$ is a subgroup of $H$.

>[!proof]-
> Consider a subgroup $G'\leq G$ and let $x,y\in\varphi(G')$. Then there are $a,b\in G'$ such that $x=\varphi(a)$ and $y=\varphi(b)$. Then since $ab ^{-1}\in G'$ [[Subgroup#^01e143|since]] it is a subgroup of $G$. And [[Group homomorphism#^7fd704|since]] $\varphi(ab ^{-1})=\varphi(a)\varphi(b)^{-1}=xy^{-1}$, we see that $\varphi(ab ^{-1})\in\varphi(G')$. Therefore $\varphi(G')\leq H$ is a subgroup of $H$. <p align="Right">$\blacksquare$</p>

>[!corollary]- Image of group
> Since every group is a subgroup of itself, the image of any homomorphism is a subgroup of the codomain.

>[!proposition]+ Preimage subgroup
> For any homomorphism $\varphi: G\to H$, and a subgroup $H'\leq H$, the preimage $\varphi ^{-1}(H')$ is a subgroup of $G$.

>[!proof]-
> Consider $a,b\in\varphi ^{-1}(H')$. Then $\varphi(a),\varphi(b)\in H'$, which is a subgroup, so $$\varphi(ab ^{-1}) = \varphi(a) \varphi(b)^{-1} \in H' \Longrightarrow ab ^{-1}\in\varphi ^{-1}(H').$$
> Therefore $\varphi ^{-1}(H')$ is a subgroup of $G$. <p align="Right">$\blacksquare$</p>

>[!definition]+ Kernel
> The *kernel* of a homomorphism $\varphi: G\to H$ is defined as the preimage of the trivial subgroup: $$  \mathrm{ker}(\varphi)\coloneqq  \left\{ g\in G \mid  \varphi(g)=e_{H} \right\} = \varphi ^{-1}\left\{ e_{H} \right\}.  $$

>[!proposition]- Kernel subroup
> For a homomorphism $\varphi: G\to H$, $\mathrm{ker}(\varphi)\leq G$ is a subgroup of $G$.

>[!proof]- 
> Firstly, since $\varphi(e_{G})=e_{H}$, we see that $e_{G}\in \mathrm{ker}(\varphi)$, so the kernel is nonempty. Suppose $a,b\in \mathrm{ker}(\varphi)$, so $$  \varphi(ab ^{-1}) = \varphi(a)\varphi(b)= e_{H}e_{H}=e_{H},  $$
> so $ab ^{-1}\in \mathrm{ker}(\varphi)$ as well, [[Subgroup#^01e143|hence]] $\mathrm{ker}(\varphi)$ is a subgroup of $G$. <p align="Right">$\blacksquare$</p>

### The subgroup lattice

^71cfd1

>[!definition]+ Poset of subgroups
> The set $\mathrm{Sub}(G)$ of all subgroups of $G$ is partially ordered by the subgroup inclusion $(\leq)$, and is called the *poset of subgroups of $G$*.

>[!corollary]+ Top and bottom
> The group iself $G$ is the maximum (greatest) element, or *top*, and the trivial subgroup $\left\{ e \right\}$ is the minimum (least) element, or *bottom*, in the poset $\mathrm{Sub}(G)$.

>[!proposition]+ Intersection is meet
> Given a group $G$ and a family $\left\{ H_{i}: i\in I \right\}$ of subgroups of $G$, the intersection $\bigcap_{i\in I}H_{i}$ is also a subgroup of $G$. Moreover, if $K\leq H_{i}$ for all $i\in I$, then $K\leq \bigcap H_{i}$.

^20ed64

>[!proof]-
> Consider any $x,y\in \bigcap H_{i}$. Then for all $i\in I$, $x,y\in H_{i}$, [[#^01e143|hence]] $xy^{-1}\in H_{i}$. So $xy^{-1}\in \bigcap_{i\in I}H_{i}$ holds as well, [[#^01e143|i.e.]] the intersection $\bigcap H_{i}$ is a subgroup of $G$ as well.
> 
> If $K\leq H_{i}$ for all $i\in I$, then we know that $K\subseteq H_{i}$ for all $i\in I$. Therefore $K\subseteq \bigcap H_{i}$. But since $K$ is also a group, we see that $K\leq \bigcap H_{i}$. <p align="Right">$\blacksquare$</p>

Since the poset $\mathrm{Sub}(G)$ has arbitrary meets and a top element $G$, it already has arbitrary joins and is a complete lattice.

### Cosets of a subgroup

>[!definition]+ Coset
> For a group $G$ and a subgroup $H\leq G$, a *left-coset of $H$ in $G$* is a subset of the form $$  gH \coloneqq \left\{ gh\mid h\in H \right\} \subseteq G,  $$
> and a *right-coset of $H$ in $G$* is a subset of the form $$  Hg\coloneqq \left\{ hg\mid h\in H \right\}\subseteq G.  $$

^31d3fd

>[!lemma]+ Coset partition
>1. The set $\left\{ gH: g\in G \right\}$ of left-cosets of $H\leq G$ is a partition of $G$.
>2. The set $\left\{ Hg: g\in G \right\}$ of right-cosets of $H\leq G$ is a partition of $G$.
>3. These two partitions are isomorphic. In particular, $j: \left\{ gH \right\}\to \left\{ Hg \right\}$ given by $j: gH\mapsto Hg^{-1}$ is a bijection.

^1f0b6a

>[!proof]-
>1. Firstly notice that for any $g\in G$ there is $gH$ in this set such that $g=ge\in gH$ as $e\in H$. Now suppose there for some $g_{1},g_{2}\in G$, the cosets intersect, i.e. there is $x\in g_{1}H\cap g_{2}H$. Then there are $h_{1},h_{2}\in H$ such that $x=g_{1}h_{1}=g_{2}h_{2}$. Therefore $$  g_{1} = g_{2}h_{2}h_{1}^{-1} \quad \text{and}\quad g_{2} = g_{1}h_{1}h_{2}^{-1},   $$
>   so for any $h\in H$, $g_{1}h\in g_{2}H$ and $g_{2}h\in g_{1}H$, which means $g_{1}H\subseteq g_{2}H$ and $g_{2}H\subseteq g_{1}H$. Therefore the two cosets are equal: $g_{1}H=g_{2}H$. That is, intersecting cosets are equal.
>   Therefore $\left\{ gH:g\in G \right\}$ is a partition of $G$.
>
>2. We proceed completely parallelly. Firstly notice that for any $g\in G$ there is $Hg$ in this set such that $g=eg\in Hg$ as $e\in H$. Now suppose there for some $g_{1},g_{2}\in G$, the cosets intersect, i.e. there is $x\in H g_{1}\cap Hg_{2}$. Then there are $h_{1},h_{2}\in H$ such that $x=h_{1}g_{1}=h_{2}g_{2}$. Therefore $$  g_{1} = h_{2}^{-1}h_{1}g_{2} \quad \text{and}\quad g_{2} = h_{1}^{-1}h_{2}g_{1},   $$
>   so for any $h\in H$, $hg_{1}\in Hg_{2}$ and $hg_{2}\in Hg_{1}$, which means $Hg_{1}\subseteq Hg_{2}$ and $Hg_{2}\subseteq Hg_{1}$. Therefore the two cosets are equal: $Hg_{1}=Hg_{2}$. That is, intersecting cosets are equal.
>   Therefore $\left\{ Hg:g\in G \right\}$ is also a partition of $G$.
>3. Name the sets $L\coloneqq \left\{ gH: g\in G \right\}$ and $R\coloneqq\left\{ Hg: g\in G \right\}$ and consider the functions $j:L\to R$ and $j^{-1}: R\to L$ given by $$  j: gH\mapsto Hg^{-1}\quad \text{and}\quad j^{-1}: Hg\mapsto g^{-1}H.  $$
>   We show that both are well-defined functions. Indeed if $aH=bH$ then $a=bh$ for some $h\in H$, i.e. $a^{-1}=h^{-1}b^{-1}$ with $h^{-1}\in H$, so $$Ha^{-1}=j(aH)=j(bH)=Hb ^{-1}.$$
>   Similarly we can show that $j^{-1}$ is well-defined as well. Now notice that $$  \begin{align}
\forall gH\in L, &  \quad (j^{-1}\circ j)(gH) = j^{-1}(j(gH)) = j^{-1}(Hg^{-1}) = (g^{-1})^{-1}H = gH,\text{ and} \\
\forall Hg\in R, & \quad (j\circ j^{-1})(Hg) = j(j^{-1}(Hg)) = j(g^{-1}H) = H(g^{-1})^{-1} = Hg.
\end{align}  $$
> Therefore $j^{-1}\circ j=\mathrm{id}_{L}$ and $j\circ j^{-1}=\mathrm{id}_{R}$, i.e. both functions are bijections and $$  \left\{ gH: g\in G \right\} \cong \left\{ Hg: g\in G \right\}.  $$ <p align="Right">$\blacksquare$ </p>

##### Index and Lagrange's theorem

>[!definition]+ Index of a subgroup
> The cardinality of [[#^1f0b6a|either]] coset paritions of $G$ by $H$ is called the *index of $H$ in $G$*, denoted by $$  [G:H] \coloneqq \lvert \left\{ gH: g\in G \right\} \rvert = \lvert \left\{ Hg: g\in G \right\} \rvert .  $$

^d6c097

>[!theorem]+ Lagrange's theorem
> For a group $G$ with a subgroup $H$, every left coset and every right coset of $H$ is isomorphic (as sets) to $H$. Moreover, $$  \lvert G \rvert = [G:H] \lvert H \rvert,   $$
> in particular, if any two of these cardinalities are finite, then so is the other, and the above relation holds.

^420886

>[!proof]-
> For each $a\in G$, the map $h\mapsto ah$ is a bijection between $H$ and $aH$, since it is a surjection by definition, and if $ah_{1}=ah_{2}$ then $h_{1}=h_{2}$. Similarly $h\mapsto ha$ is a bijection between $H$ and $Ha$. Therefore every left coset and every right coset of $H$ is isomorphic to $H$.
> 
> We consider only the set $L$ of left cosets of $H$ in $G$ for now. Since $L$ is a family of nonempty sets, there is a [[Axiom of Choice|choice function]] $f:L\to G$ such that the image $L'\coloneqq f[L]$ is a set of representatives of each coset in $L$. In particular, since all cosets in $L$ are pairwise disjoint, $f$ is injective, and hence is a bijection considered $f:L\to L'$. Moreover, we know the cardinality $\lvert L \rvert=[G:H]$,  i.e. $\lvert L' \rvert=[G:H]$.
> Now we establish a bijection $\chi: L'\times H\to G$ given by $\chi :(a,h)\mapsto ah$.
> This function is injective because if there are $a,b\in L'$ and $h_{1},h_{2}\in H$ such that $ah_{1}=bh_{2}$, then we see that $a^{-1}b=h_{2}h_{1}^{-1}\in H$, i.e. $aH=bH$, but then $$  a = f(aH) = f(bH) = b,  $$
> that is to say that if $a,b$ are from the same coset then they must be the same element. Therefore $e=a^{-1}b=h_{2}h_{1}^{-1}$, i.e. $h_{1}=h_{2}$ as well. Therefore $(a,h_{1})=(b,h_{2})$ and $\chi$ is injective.
> The function is surjective as well, since for any $g\in G$, there is a coset $C\in L$ such that $g\in C$. Let $x\coloneqq f(C)$, i.e. $g\in xH$, i.e. there is $h\in H$ such that $g=xh=\chi(x,h)$ where $x=f(C)\in L'$ and $h\in H$. Therefore $\chi$ is a bijection and we see that $$  G \cong L'\times H \quad \text{i.e.}\quad \lvert G \rvert = [G:H]\lvert H \rvert .  $$ <div style="text-align: right;"> Q.E.D.  </div>

>[!corollary]+ Finite version
> When any two of the three cardinalities $\lvert G \rvert$, $\lvert H \rvert$, and $[G:H]$ are finite then necessarily the third is also finite, and the relation holds. In particular, the order of any subgroup of a finite group divides the order of the main finite group.

>[!remark]+ Axiom of choice
> The previous proof involves the [[Axiom of Choice|axiom of choice]]. In fact, Lagrange's theorem (even a weaker version of it) [does not follow](https://mathoverflow.net/a/262294/584288) from ZF axioms, i.e. it requires the axiom of choice for the general infinite case. Moreover, a slightly stronger version is [equivalent to](https://mathoverflow.net/a/257303/584288) the axiom of choice.

