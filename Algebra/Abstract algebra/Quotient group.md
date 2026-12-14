---
context:
  - "[[Abstract algebra]]"
  - "[[Algebra/Abstract algebra/Group theory]]"
tags:
  - algebra
  - abstract-algebra
  - group-theory
---

###### Motivation and construction

A set can by quotiented by an [[Equivalence|equivalence relation]] on it. We attempt to do the same for groups, as in we consider equivalence relations on a group and whether the quotient can be given an induced group structure. That is, given a group $G$ and an equivalence $(\sim)$ on it, we want that a group structure on $G/\sim$ such that the projection map $\pi: G\to G/\sim$ is a homomorphism, i.e. for all $a,b\in G$, $[a][b]=[ab]$ should hold in $G/\sim$. Note that this is the only possible group structure on $G/\sim$ such that the projection is a homomorphism.
The following shows that this operation being well-defined is sufficient for the rest of the conditions to hold.

>[!proposition]+ Group structure
> Given a group $G$ and an equivalence $(\sim)$ on it, if the operation $(*)$ on $G/\sim$ given by $[a]*[b]=[ab]$ is well-defined then $(G/\!\sim, *)$ is a group.

^56b59b

>[!proof]-
> Suppose the operation on the quotient $G/\sim$ as defined above is well-defined. Then notice the following:
>1. For $[a],[b],[c]\in G /\sim$, since the group operation on $G$ is associative, $$  [a]([b][c]) = [a][bc] = [a(bc)] = [(ab)c] = [ab][c] = ([a][b])[c].  $$
>2. There is $[e]\in G/\sim$ such that for all $[a]\in G/\sim$, $$  [a][e] = [ae] = [a] \quad \text{and}\quad [e][a] = [ea]=[a].  $$
>3. For all $[a]\in G /\sim$ there is $[a ^{-1}]\in G /\sim$ such that $$  [a][a^{-1}] = [aa^{-1}] = [e] \quad \text{and}\quad [a^{-1}][a] = [a^{-1}a] = [e].  $$
>
> Therefore $G/\sim$ is indeed a group under the given operation. <p align="Right">$\blacksquare$</p>

So we only need to check if this operation is well-defined, i.e. if $a\sim a'$ and $b\sim b'$ then $ab\sim a'b'$. If the operation is well-defined then we have the following two criteria by fixing one of the two elements in the above relation:
$$  \forall g\in G,\quad (a\sim b \overset{ * }{ \Longrightarrow }   ga\sim gb) \quad \text{and}\quad  (a\sim b\overset{ ** }{ \Longrightarrow } ag\sim bg) . $$
We show that these two criteria are sufficient for this operation to be well-defined.

### Criteria on subgroups

>[!definition]+ Congruence
> Let $G$ be a group with an equivalence $(\sim)$. For the ease of usage, we give names to these two criteria:
>1. The equivalence $(\sim)$ is *left-congruent* if for all $g\in G$ and $a,b\in G$, if $a\sim b$ then $ga\sim gb$ holds.
>2. The equivalence $(\sim)$ is *right-congruent* if for all $g\in G$ and $a,b\in G$, if $a\sim b$ then $ag\sim bg$ holds.
> 
> In either cases, the relations are called *left-congruence* and *right-congruence* respectively. 

^47314d

>[!proposition]+ Class of identity
> Let $G$ be a group with identity $e$ and let $(\sim)$ be a equivalence on $G$ which is either a left-congruence or a right-congruence. Then in both cass the equivalence class of $e$ is a subgroup of $G$: $[e]\leq G$.

>[!proof]-
> Suppose the given criterion holds and let $x,y\in[e]$. Then $x\sim e$ and $y\sim e$. Then notice that $y^{-1}\sim e$ as well. If $(\sim)$ is a left-congruence, then $$ x y^{-1} \sim x e = x  \sim e,  $$
> and if $(\sim)$ is a right-congruence, then $$  x y^{-1} \sim e y^{-1} = y ^{-1} \sim e.  $$
> Therefore either way $xy^{-1}\in[e]$ and $[e]$ is indeed a subgroup of $G$. <p align="Right">$\blacksquare$ </p>

>[!lemma]+ Congruence classes are cosets
> Let $G$ be a group with an [[equivalence]] $(\sim)$.
>1.  The quotient is the set of [[Subgroup#^31d3fd|left-cosets]] of some subgroup $H$, i.e. $G /\!\sim\; =\left\{ gH : g\in G \right\}$ if and only if $(\sim)$ is a left-congruence. Moreover if both are true then $H=[e]$.
>2. The quotient is the set of [[Subgroup#^31d3fd|right-cosets]] of some subgroup $H$, i.e. $G /\!\sim\; =\left\{ Hg : g\in G \right\}$ if and only if $(\sim)$ is a right-congruence. Moreover if both are true then $H=[e]$.

^240fb6

>[!proof]-
> ($\quad\Longrightarrow\quad$) First we show that the partition $\left\{ gH : g\in G \right\}$ induces a left-congruence on $G$. Note that if the equivalence induced by this partition is indeed a left-congruence then we have $H=[e]=eH$.
> >[!proof]-
> > Since $g\in gH$ for all $g\in G$, we see that the equivalence induced by the partition is given by $a\sim b$ if and only if $a\in bH$ and $b=aH$ (*both being the same condition*), i.e. there is $h\in H$ such that $a=bh$. But then for $h\in H$ we also have $ga=gbh$, i.e. $ga\sim gb$. Therefore this equivalence is a left-congruence. <p align="Right">$\blacksquare$</p>
> 
> ($\quad\Longleftarrow\quad$) Now we show the converse.
> >[!claim]+
> > Suppose the relation is a left-congruence. Then $[g]=gH$ where $H\coloneqq[e]$.
>
> >[!proof]-
> > Consider $g,x\in G$ and suppose $x\in[g]$. Then $x\sim g$, so $g^{-1}x\sim e$, i.e. $g^{-1}x\in[e]=H$. So there is $h\in H$ such that $g^{-1}x=h$ i.e. $x=gh$, which shows that $x\in gH$.
> > 
> > Now consider $g,x\in G$ and suppose $x\in gH$. Then there is $h\in H$ such that $x=gh$. Since $h\in H$ we have $h\sim e$. Therefore $x = gh\sim ge=g$, i.e. $x\in[g]$.
> > 
> > Therefore $[g]=gH$. <p align="Right">$\blacksquare$</p>
> 
> This shows the first part about left-congruences.
> 
> ($\quad\Longrightarrow\quad$) First we show that the partition $\left\{ Hg : g\in G \right\}$ induces a left-congruence on $G$. Note that if the equivalence induced by this partition is indeed a right-congruence then we have $H=[e]=eH$.
> >[!proof]-
> > Since $g\in Hg$ for all $g\in G$, we see that the equivalence induced by the partition is given by $a\sim b$ if and only if $a\in Hb$ and $b=Ha$ (*both being the same condition*), i.e. there is $h\in H$ such that $a=hb$. But then for $h\in H$ we also have $ag=hbg$, i.e. $ag\sim bg$. Therefore this equivalence is a right-congruence. <p align="Right">$\blacksquare$</p>
>
> ($\quad\Longleftarrow\quad$) Now we show the converse.
> >[!claim]+
> > Suppose the relation is a right-congruence. Then $[g]=Hg$ where $H\coloneqq[e]$.
>
> >[!proof]-
> > Consider $g,x\in G$ and suppose $x\in[g]$. Then $x\sim g$, so $xg^{-1}\sim e$, i.e. $xg^{-1}\in[e]=H$. So there is $h\in H$ such that $xg^{-1}=h$ i.e. $x=hg$, which shows that $x\in Hg$.
> > 
> > Now consider $g,x\in G$ and suppose $x\in Hg$. Then there is $h\in H$ such that $x=hg$. Since $h\in H$ we have $h\sim e$. Therefore $x = hg\sim eg=g$, i.e. $x\in[g]$.
> > 
> > Therefore $[g]=Hg$. <p align="Right">$\blacksquare$</p>
> 
> This shows the second part about right-congruences. <p align="Right">$\blacksquare$</p>

>[!lemma]+ Criteria on equivalence
> For a group $G$ and an [[equivalence]] $(\sim)$ on $G$, the operation on $G /\sim$ *induced by* $G$ is well-defined: $[a][b] = [ab]$ for all $[a],[b]\in G /\sim$ and $G /\sim$ is a group under this operation, if and only if the equivalence is a congruence.

^7b0668

>[!proof]-
> ($\quad\Longrightarrow\quad$) If the operation is well-defined, then for $[a]=[a']$ and $[b]=[b']$, necessarily $[ab]=[a'b']$. Moreover $[ab]=[a'b]$ and $[ab]=[ab']$ also hold. Therefore if $a\sim a'$ then $ab\sim a'b$ holds for all $b\in G$, and if $b\sim b'$ then $ab\sim ab'$ holds for all $a\in G$, which means that the equivalence is a congruence.
> 
> ($\quad\Longleftarrow\quad$) Given the equivalence is a congruence, we show that the operation is well-defined, i.e. if $[a]=[a']$ and $[b]=[b']$ in $G /\sim$ then $[ab]=[a'b']$ holds as well. If $[a]=[a']$ and $[b]=[b']$, then $a\sim a'$ and $b\sim b'$. Then $$  ab \sim  a'b \sim  a'b', \quad \text{i.e.} \quad [ab] = [a'b'].  $$
> Therefore the operation is well-defined, and we have [[#^56b59b|shown]] that $G /\sim$ is a group under it. <p align="Right">$\blacksquare$</p>

>[!theorem]+ Quotient by normal subgroup
> Let $G$ be a group and let $N\trianglelefteq G$ be a [[normal subgroup]]. Then the set of cosets $$  G/N \coloneqq \left\{ gN : g\in G\right\}  $$
> is a group under the operation induced from $G$, given by $(aN)(bN)\coloneqq abN$.

>[!proof]-
> Given group $G$ and normal $N\trianglelefteq G$ in $G$, we know that each left-coset and right-coset are equal, i.e. $gN=Ng$ for all $g\in G$. Let $(\sim)$ be the equivalence on $G$ indued by the partition $G/N$, i.e. each equivalence class $[g]$ is simulateneously equal to the left-coset $gN$ and the right-coset $Ng$. [[#^240fb6|Therefore]] $(\sim)$ is a congruence, which in turn [[#^7b0668|shows that]] $G/\sim$ is a group under the operation $[a][b]\coloneqq[ab]$ on it. Therefore $G/N$ is a group under the operation $(aN)(bN)\coloneqq abN$ on it. <div style="text-align: right;"> Q.E.D.  </div>

## Quotient group

>[!definition]+ Quotient group
> Given a group $G$ with $N\trianglelefteq G$ normal in $G$, the *quotient group* $G/N$ is the set of cosets $\left\{ gN: g\in G \right\}$ under the group operation given by $(aN)(bN)\coloneqq abN$. The identity of $G /N$ is the coset $e_GN$ and inverses are given by $(gN)^{-1}=g^{-1}N$.
> Moreover there is a *canonical projection* $\pi:G\twoheadrightarrow G /N$ given by $\pi:g\mapsto gN$.

^e566d8

>[!proposition]+ Canonical projection
> For a group $G$ and $N\trianglelefteq G$ normal in $G$, the canonical projection map $\pi :G\twoheadrightarrow G /N$ is surjective with $\mathrm{ker}(\pi)=N$.

^664b2e

>[!proof]-
> For any $gN\in G /N$, note that $\pi(g)=gN$, so $\pi$ is indeed surjective.
> 
> Suppose $g\in \mathrm{ker}(\pi)$. Then $$  \pi(g) = gN = eN \quad \Rightarrow \quad g\in eN = N.  $$
> So $\mathrm{ker}(\pi)\subseteq N$. Moreover if $g\in N$ then $gN=N$ since for all $n\in N$, $gn\in N$, and there is $g^{-1}n\in N$ such that $g(g^{-1}n)=n$, so $gN\subseteq N$ and $N\subseteq gN$, i.e. $gN=N=eN$. Therefore $\pi(g)=eN$, which means that $g\in \mathrm{ker}(\pi)$. So $N\subseteq \mathrm{ker}(\pi)$ as well. This shows that $N=\mathrm{ker}(\pi)$. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Universal property
> Given a group $G$ and $N\trianglelefteq G$ normal in $G$, with projection $\pi: G\to G /N$, for any homomorphism $\varphi: G\to K$ such that $N\leq \mathrm{ker}(\varphi)$, there is a unique $\tilde{\varphi}:G /N\to K$ such that $$  \varphi = \tilde{\varphi}\circ \pi . $$

>[!proof]-
> First we construct such a homomorphism, and then show that it is unique.
> Given $\varphi: G\to K$ such that $N\leq \mathrm{ker}(\varphi)$, define the map $\tilde{\varphi}: G /N\to K$ by $\tilde{\varphi}(gN)\coloneqq\varphi(g)$. This is well-defined, since if $aN=bN$, then $a^{-1}b\in N\leq \mathrm{ker}(\varphi)$, so $$\varphi(a)^{-1}\varphi(b)=\varphi(a^{-1}b)=e_{K}\quad \Rightarrow \quad \varphi(a)=\varphi(b).$$
> Also, note that by definition, $$  \forall g\in G, \quad (\tilde{\varphi}\circ \pi)(g) = \tilde{\varphi}(\pi(g)) = \tilde{\varphi}(gN) = \varphi(g).  $$
> Therefore $\tilde{\varphi}\circ\pi=\varphi$ holds as well.
> 
> For the uniqeness, suppose there is another such map $\psi: G /N\to K$ such that $\psi \circ\pi=\varphi$. Then $\psi \circ\pi=\tilde{\varphi}\circ\pi=\varphi$, and $\pi$ is surjective, hence epic, so necessarily $\psi=\tilde{\varphi}$. Therefore this map is uniquely defined. <p align="Right">$\blacksquare$</p>

