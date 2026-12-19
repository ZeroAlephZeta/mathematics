---
aliases:
  - subspace
context:
  - "[[Linear algebra]]"
  - "[[Vector space]]"
wiki:
  - "[Wikipedia](https://en.wikipedia.org/wiki/Linear_subspace)"
  - "[nLab](https://ncatlab.org/nlab/show/linear+subspace)"
tags:
  - algebra
  - linear-algebra
---

>[!definition]+ Subspace
> Given vector space $V$ over $\mathbb{F}$, a subset $U\subseteq V$ is a *subspace* of $V$ if it is also a vector space over $\mathbb{F}$ under the same definition of addition and scalar multiplication.

^c6b9ec

#### Characterisation

Since we are carrying over the same algebra, it is enough to show a certain few things to prove if a subset is a subspace. 
>[!proposition]- Proving subspaces
> $U\subseteq V$ is a subspace if and only if the following: 
> 1. $0\in U$,
> 2. $\forall u,v\in U,\ (u+v)\in U$,
> 3. $\forall u\in U,\lambda \in\mathbb{F},\ \lambda u\in U$.

^c1b298

>[!proof]-
> Proving the converse is the main thing. Carrying over the algebra of the original subset confirms that commutativity, associativity, distribution, and multiplicative identity works as usual. And we have also assumed closure. So the only thing to be proven is the existence of additive inverses. Notice that since for any $v\in V$, $(-1)v=(-v)$ is uniquely defined, we also have that $\forall v\in U,\ (-v)\in U$ holds by closure. <p align="Right">$\blacksquare$</p>

This can be made even shorter and easier.

>[!lemma]+ Subspace criterion
> A subset $\emptyset\ne W\subseteq V$ is a subspace if and only if for all $x,y\in W$ and $\alpha\in \mathbb{F}$, $\alpha x+y\in W$.

^4ff93e

>[!proof]-
> ($\Rightarrow$) Trivial.
> ($\Leftarrow$) Suppose $x,y\in W$ and $\alpha\in \mathbb{F}$ $\Longrightarrow\alpha x+y\in W$. Then considering $\alpha=1$, we see that $\alpha x+y=x+y\in W$. Assuming $W\ne \emptyset$, let $y=x\in W$, and letting $\alpha=\lambda-1$, we see that $\alpha x+y=\lambda x\in W$, hence scalar multiplication gives closure. These are enough to show that $W\subseteq V$ is a subspace. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Finite combinations
> It is easy to see now using [[Principle of mathematical induction|induction]] that $U$ is a subspace of $V$ over $\mathbb{F}$ if and only if for any finite set $\left\{ v_{i} \right\}\subseteq U$ and $\left\{ \alpha_{i} \right\}\subseteq \mathbb{F}$ (with $i\in \left\{ 1,\dots,n \right\}$) the [[Span and independence#^c47ae1|linear combination]] is in $U$ as well: $$  \sum_{i=1}^{n} \alpha_{i}v_{i} \in U.  $$

^31337e

### The subspace lattice

For a vector space $V$ over $\mathbb{F}$, the collection $\mathrm{Sub}(V)$ of all subspaces of $V$ forms a [[Lattice|lattice]] with respect to the containment relation.

>[!proposition]- Intersection is a subspace
> Given a vector space $V$ over $\mathbb{F}$ and a non-empty collection $\mathcal{S}$ of subspaces of $V$, the intersection $\bigcap \mathcal{S}$ is also a subspace of $V$.

^9e7285

>[!proof]-
> Since each $U\in \mathcal{S}$ is a subset $U\subseteq V$ of $V$, their intersection $\bigcap \mathcal{S}\subseteq V$ is also a subset of $V$.
> 
> Suppose $\lambda\in \mathbb{F}$ and $u,v\in \bigcap \mathcal{S}$. For any $U\subseteq \mathcal{S}\ne \emptyset$, since $u,v\in U$, [[Subspaces#^4ff93e|then]] $u+\lambda v\in U$ for all $U\in \mathcal{S}$. Therefore $u+\lambda v\in \bigcap \mathcal{S}$, [[Subspaces#^c6b9ec|hence]] $\bigcap \mathcal{S}$ is a subspace of $V$. <p align="Right">$\blacksquare$</p>

>[!definition]+ Sum of subspaces
> Given a collection $\left\{ U_{i} \mid i\in I \right\}$ of subspaces of a vector space $V$, the *sum* of these subspaces is defined as the space of all finite sums of vectors in each subspace $U_{i}$ as follows: $$  \sum_{i\in I} U_{i} \coloneqq \left\{ \sum_{i\in I} u_{i} \mid u_{i}\in U_{i}\; \forall i\in I\text{ and } \left\{ u_{i} \right\}_{i\in I} \text{ has finite support}  \right\}.   $$

^91a08e

>[!proposition]- Sum is a subspace
> Given a collection $\left\{ U_{i} \right\}$ of subpsaces of a vector space $V$ over $\mathbb{F}$, the sum $\sum U_{i}$ is a subspace of $V$.

^81e379

>[!proof]-
> Since for all $i\in I$ and $u_{i}\in U_{i}$, we have $u_{i}\in V$, and $\left\{ u_{i}\mid i\in I \right\}$ has finite support, then each $\sum_{i\in I}u_{i}$ is a finite linear combination of vectors in $V$, hence $\sum u_{i}\in V$. Therefore $\sum U_{i}\subseteq V$.
> 
> Now suppose $\lambda\in \mathbb{F}$, $\sum u_{i},\sum v_{i}\in \sum U_{i}$, with $u_{i},v_{i}\in U_{i}$ for all $i\in I$ and $\left\{ u_{i} \mid i\in I \right\}$ and $\left\{ v_{i}\mid i\in I \right\}$ having finite support, then each $U_{i}$ being a subspace of $V$, [[Subspaces#^4ff93e|we have]] $u_{i}+\lambda v_{i}\in U_{i}$, and also $\left\{ u_{i}+\lambda v_{i} \mid i\in I \right\}$ has finite support. So $\sum u_{i}+\lambda \sum v_{i}\in \sum U_{i}$, [[Subspaces#^4ff93e|therefore]] $\sum U_{i}$ is a subspace of $V$ over $\mathbb{F}$. <p align="Right">$\blacksquare$</p>

>[!corollary]- Commutativity and associativity
> From the definition, it is clear that the sum and intersection of subspaces is commutative and associative as a binary operation, moreover, for any permutation (bijection) $\sigma:I\to I$ of the indexing set, the following holds trivially: $$  \sum_{i\in I} U_{i} = \sum_{i\in I} U_{\sigma(i)}\coloneqq \sum_{\sigma(i)\in I} U_{\sigma(i)} \quad \text{and}\quad \bigcap_{i\in I}U_{i} = \bigcap_{i\in I}U_{\sigma(i)}.  $$

>[!theorem]+ Subspace lattice
> The set $\mathrm{Sub}(V)$ of all subspaces of a vector space $V$ over $\mathbb{F}$, ordered by set inclusion, forms a [[Lattice|complete lattice]], with joins and meets being equal to sums and intersections of subspaces respectively:
> $$  \bigvee \mathcal{S} = \sum_{U\in \mathcal{S}} U \quad \text{and}\quad \bigwedge\mathcal{S} = \bigcap \mathcal{S}, \quad \forall \mathcal{S}\subseteq \mathrm{Sub}(V).   $$

>[!proof]-
> Firstly, we show that the sum of a collection of subspaces is the smallest (minimum) subspace containing the subspaces in the collection, i.e. for a collection $\left\{ U_{i}\mid i\in I \right\}\subseteq \mathrm{Sub}(V)$, if there is $U\in \mathrm{Sub}(V)$ such that $U_{i}\subseteq U$ for all $i\in I$, then $\sum_{i\in I}U_{i}\subseteq U$.
> >[!proof]- 
> > We have [[Subspaces#^81e379|seen]] that if $\left\{ U_{i} \right\}\subseteq \mathrm{Sub}(V)$ then $\sum U_{i}\in \mathrm{Sub}(V)$. Suppose there is $U\in \mathrm{Sub}(V)$ such that $U_{i}\subseteq U$ for each $i\in I$, then for any collection $\left\{ u_{i}\in U_{i}\mid i\in I \right\}$ of finite suport, $\sum u_{i}$ is a finite linear combination of vectors in $U$, so $\sum u_{i}\in U$, [[Subspaces#^91a08e|therefore]] $\sum U_{i}\subseteq U$. <p align="Right">$\blacksquare$</p>
> 
> Secondly, we have to show that for any collection $\mathcal{S}\subseteq \mathrm{Sub} (V)$, $\bigcap \mathcal{S}$ is the largest (maximum) subspace contained in every $U\in \mathcal{S}$, i.e. if there is $W\in \mathrm{Sub} (V)$ such that $W\subseteq U$ for all $U\in \mathcal{S}$, then $W\subseteq \bigcap \mathcal{S}$.
> >[!proof]- 
> > We have [[Subspaces#^9e7285|seen]] that for $\mathcal{S}\subseteq \mathrm{Sub} (V)$, $\bigcap \mathcal{S}\in \mathrm{Sub} (V)$. Now suppose $W\in \mathrm{Sub} (V)$ such that $W\subseteq U$ for all $U\in \mathcal{S}$. Then for any $w\in W$, we have $w\in U$ for all $U\in \mathcal{S}$, therefore $w\in \bigcap \mathcal{S}$. Therefore $W\subseteq \bigcap \mathcal{S}$. <p align="Right">$\blacksquare$</p>
> 
> Therefore $\mathrm{Sub} (V)$ ordered by subsset inclusion forms a complete lattice. <div style="text-align: right;"> Q.E.D.  </div>

>[!example]+ Counterexample to distributivity
> The subspace lattice is not distributive, unless the space has dimension $1$ or $0$. For a counterexample, consider the following subspaces of $\mathbb{R}^{2}$: $$  U\coloneqq \left\{ (x,y)\in \mathbb{R}^{2} \mid  x=y \right\}, \quad V = \left\{ (x,y)\in \mathbb{R}^{2} \mid y=0 \right\},\quad W=\left\{ (x,y)\in \mathbb{R}^{2}\mid x=0 \right\}.  $$
> It is easy to see that $$  U\cap (V+W) = U\cap \mathbb{R}^{2} = U \ne \left\{ 0 \right\} = \left\{ 0 \right\}+\left\{ 0 \right\} = (U\cap V)+(U\cap W).  $$

However, not all is lost.

>[!proposition]- Subdistributivity
> For any collection $\left\{ \left\{ V_{i,\lambda}\in \mathrm{Sub}(V) \mid\lambda\in\Lambda_{i} \right\} : i\in I \right\}$ subspaces of $V$, the following holds:
>  $$ \sum_{f\in \prod \Lambda_{i} } \bigcap_{i\in I} V_{i,f(i)} \subseteq \bigcap_{i\in I} \sum_{\lambda\in\Lambda_{i}} V_{i,\lambda}.    $$

>[!proof]-
> Suppose $v\in \sum_{f} \bigcap_{i} V_{i,f(i)}$. Then there is a collection $\left\{ v_{f}: f\in \prod \Lambda_{i} \right\}$ of finite support such that $v_{f}\in V_{i,f(i)}$ for all $i\in I$ and $v=\sum_{f}v_{f}$. Therefore for all $i\in I$ there is a collection $\left\{ v_{i,\lambda}\in V_{i,\lambda} \mid \lambda\in\Lambda_{i} \right\}$ of finite support, defined as follows: 
> For each $i\in I$ and $\lambda\in\Lambda_{i}$, define $v_{i,\lambda}\coloneqq \displaystyle{  \sum_{f(i)=\lambda} v_{f}  }$ where the sum is taken over all $f\in \prod \Lambda_{i}$ such that $f(i)=\lambda$. (*The sum is always (unnecessarily) nonempty.*) This gives a well-defined collection with finite support since there are only finitely many $f\in \prod \Lambda_{i}$ such that $v_{f}\ne 0$ such that $v= \sum_{\lambda} v_{i, \lambda}$, so for each $i\in I$, we see that $v\in \displaystyle{  \sum_{\lambda\in\Lambda_{i}} V_{i,\lambda}  }$, i.e. $v\in \bigcap_{i}\sum_{\lambda}V_{i,\lambda}$, hence we have the required inclusion. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Finite case
> For subspaces $U_{1},U_{2},U_{3}\in \mathrm{Sub}(V)$ of a vector space $V$, the following inclusion holds:
> $$  (U_{1}\cap U_{2})+ (U_{1}\cap U_{3})\subseteq  U_{1}\cap (U_{2}+U_{3}).  $$
> >[!proof]-
> > Suppose $v\in(U_{1}\cap U_{2})+(U_{1}\cap U_{3})$. Then there are $v_{1}\in U_{1}\cap U_{2}$ and $v_{2}\in U_{1}\cap U_{3}$ such that $v=v_{1}+v_{2}$, i.e. $v=v_{1}+v_{2}\in U_{1}$, and there are $v_{1}\in U_{2}$ and $v_{2}\in U_{3}$ such that $v=v_{1}+v_{2}\in U_{2}+U_{3}$. Therefore $v\in U_{1}\cap(U_{2}+U_{3})$. <p align="Right">$\blacksquare$</p>

^56740e

>[!proposition]+ Modular law
> The subspace lattice $\mathrm{Sub}(V)$ of a vector space $V$ is modular, i.e. if $U_{1}\subseteq U_{2}\in \mathrm{Sub}(V)$ then, $$  U_{1} +(W\cap  U_{2})= (U_{1}+W)\cap U_{2}, \quad \forall W\in \mathrm{Sub}(V).  $$

>[!proof]-
> Suppose $U_{1}\subseteq U_{2}\in \mathrm{Sub}(V)$, let $W\in \mathrm{Sub}(V)$. We know by [[Subspaces#^56740e|subdistributivity]] that $$  U_{1}+(W\cap U_{2})= (U_{1}\cap U_{2})+(W\cap U_{2}) \subseteq  (U_{1}+W)\cap U_{2}.  $$
> Let $v\in(U_{1}+W)\cap U_{2}$. Then $v\in U_{2}$ and there is $v_{1}\in U_{1}\subseteq U_{2}$ and $v_{2}\in W$ such that $v=v_{1}+v_{2}$. So $v_{2}=v-v_{1}\in U_{2}$ as well, i.e. $v_{1}\in U_{1}$ and $v_{2}\in W\cap U_{2}$. Therefore $v\in U_{1}+(W\cap U_{2})$, and the other inclusion holds as well. <p align="Right">$\blacksquare$</p>

### Independence

>[!proposition]+ Summation map
> Given a vector space $V$ over $\mathbb{F}$ and a collection $\left\{ U_{i} : i\in I \right\}$ of subspaes of $V$, the following summation map is a linear epimorphism: $$  \sigma: \bigoplus_{i\in I} U_{i} \twoheadrightarrow  \sum_{i\in I} U_{i} \quad \text{ given by }\quad \sigma(f)\coloneqq \sum_{i\in I} f(i).     $$

>[!proof]- 
> First we show that the function $\sigma$ is well-defined and is a linear map.
> >[!proof]-
> > Take $f\in \bigoplus U_{i}$. Since $f$ has finite support, we indeed have $\sum f(i)\in \sum U_{i}$. This shows that $\sigma$ is well-defined.
> > Consider any $\lambda\in \mathbb{F}$ and $f,g\in \bigoplus U_{i}$. Then $$  \sigma(f+\lambda g) = \sum_{i\in I} (f+\lambda g)(i) = \sum_{i\in I} f(i) + \lambda \sum_{i\in I} g(i) = \sigma(f)+\lambda \sigma(g).    $$
> > Therefore $\sigma$ is linear as well. <p align="Right">$\blacksquare$</p>
> 
> We now show that $\sigma$ is epic, [[Linear maps#^551b2b|i.e.]] surjective.
> >[!proof]-
> > Let $v\in \sum U_{i}$. By definition, there is some $\left\{ u_{i} : i\in I \right\}$ of finite support such that $v=\sum u_{i}$. Then $f\in \bigoplus U_{i}$ defined by $f(i)\coloneqq u_{i}$ also has finite support, and $v=\sum f(i)=\sigma(f)$. Therefore, $\sigma$ is surjective, and epic. <p align="Right">$\blacksquare$</p>
> 
> This completes the proof. <p align = "Right"> $\blacksquare$ </p>

>[!definition]+ Independent subspaces
> Given a vector space $V$, a collection $\left\{ U_{i}: i\in I \right\}$ of subspaces of $V$ is *independent* if $$  U_{i}\cap \sum_{j\ne i\in I} U_{j} = \left\{ 0 \right\}, \quad \forall i\in I.   $$

^2223fb


>[!lemma]+ Unique representation
> Given a vector space $V$ over $\mathbb{F}$ and a collection $\left\{ U_{i} \right\}$ of subspaces of $V$, the following are equivalent:
>1. The subspaces $\left\{ U_{i} \right\}$ are independent.
>2. For vectors $\left\{ u_{i}\in U_{i} \mid i\in I \right\}$ of finite support, $\sum_{i\in I}u_{i}=0$ if and only if $u_{i}=0$ for all $i\in I$.
>3. Every vector in $\sum U_{i}$ is uniquely represented as a sum of vectors from each $U_{i}$, i.e. for $\left\{ v_{i}\in U_{i}: i\in I \right\}$ and $\left\{ u_{i}\in U_{i} : i\in I \right\}$ of finite support, $$  \sum_{i\in I} u_{i} = \sum_{i\in I} v_{i} \iff  u_{i}= v_{i},\; \forall i\in I.   $$
>4. The summation map $\sigma: \bigoplus U_{i}\twoheadrightarrow\sum U_{i}$ is an isomorphism.

>[!proof]-
> ($1 \iff 2$) 
> >[!proof]-
> > ($\quad\Longrightarrow \; \text { contrapositive} \quad$)  Suppose there are vectors $\left\{ u_{i}\in U_{i}: i\in I \right\}$ such that $\sum u_{i}=0$ but there is $i\in I$ such that $u_{i}\ne 0$. Then we see that $$  u_{i} = \sum_{i\ne j\in I} (-u_{j}) \in \sum_{i\ne j\in I} U_{j} .  $$
> > Therefore $u_{i}\in U_{i}\cap\sum_{i\ne j} U_{j}$, so $U_{i}\cap \sum_{i\ne j}U_{j}\ne \left\{ 0 \right\}$.
> > ($\quad\Longleftarrow \; \text{ contrapositive} \quad$) Suppose there is $j\in I$ such that $$  0\ne v\in U_{j} \cap \sum_{i\ne j} U_{i}. $$
> > Then $(-v)\in U_{j}$ and $v\in \sum_{i\ne j}U_{i}$, so there are vectors $\left\{ u_{i}\in U_{i}: i\ne j\in I \right\}$ of finite support such that $v=\sum_{i\ne j} u_{i}$. Therefore we have found the collection $$  \left\{ u_{i}\in U_{i} \mid i\in I, u_{j}\coloneqq -v \right\} \text{ such that } \sum_{i\in I} u_{i} = -v + \sum_{i\ne j} u_{i}= 0 \text{ and } u_{j}\ne 0.  $$ <p align= "Right" > $\blacksquare$ </p>
> 
> ($2\iff 3$)
> >[!proof]-
> > ($\quad \Longrightarrow  \quad$) Suppose for $\left\{ u_{i}\in U_{i} \right\}$ and $\left\{ v_{i}\in U_{i} \right\}$ of finite support, we have $\sum u_{i}=\sum v_{i}$ but there is $j\in I$ such that $u_{j}\ne v_{j}$. Then We see that $\left\{ u_{i}-v_{i}\in U_{i} \right\}$ is of finite support as well, and $\sum(u_{i}-v_{i})=0$, but there is $j\in I$ such that $u_{j}-v_{j}\ne 0$.
> > ($\quad\Longleftarrow\quad$) Trivial, taking $v_{i}=0$ for all $i\in I$. <p align="Right">$\blacksquare$</p>
> 
> ($3 \iff 4$)
> >[!proof]-
> > ($\quad\Longrightarrow\quad$) Assuming unique representation, we show that $\sigma$ is injective. Since it is already surjective, that will show that it is bijective, hence an isomorphism. Let $f,g\in \bigoplus U_{i}$ such that $\sigma(f)=\sigma(g)$. This means $$  \sum_{i\in I} f(i) = \sum_{i\in I} g(i) \quad \text{for}\quad \left\{ f(i) \in U_{i} \right\},\left\{ g(i)\in U_{i} \right\}\text{ of finite support.}   $$
> > Therefore $f(i)=g(i)$ for all $i\in I$, hence $f=g\in \bigoplus U_{i}$. Therefore $\sigma$ is injective.
> > ($\quad\Longleftarrow\quad$) Suppose the summation map is an isomorphism, in particular an injection, and suppose there are vectors $\left\{ u_{i}\in U_{i} \right\}$ and $\left\{ v_{i}\in U_{i} \right\}$ of finite support such that $\sum u_{i}=\sum v_{i}$. Then there are functions $f,g\in \bigoplus U_{i}$ of finite support such that $f(i)=u_{i}$ and $g(i)=v_{i}$ for all $i\in I$, so $\sigma(f)=\sigma(g)$. Since $\sigma$ is injective, necessarily $f=g$, i.e. $u_{i}=v_{i}$ for all $i\in I$. <p align="Right">$\blacksquare$</p>
> 
> This shows that all four statements are equivalent. <p align="Right">$\blacksquare$</p>

>[!remark]- Direct sum notation
> Since for independent subspaces, their sum and direct sum are isomorphic, it is customary to denote the sum as a direct sum, i.e. writing $\bigoplus U_{i}$ as a subspace of $V$ instead of $\sum U_{i}$.

### Finite dimensional vector spaces

>[!proposition]+ Every subspace has a complement
>Given space $V$, and any subspace $U\subseteq V$, there is a subspace $W\subseteq V$ such that $V=U\oplus W$.

>[!proof]-
> If $U=\left\{ 0 \right\}$ then we just take $W=V$, and obtain $V=U\oplus W$. Otherwise, consider a basis $B_{1}$ of $U$, and extend it to a basis $B$ of $V$, and define $B_{2}\coloneqq B\setminus B_{1}$. Define $W\coloneqq \mathrm{span}(B_{2})$.
>
> >[!claim]+ 
> > $W$ is the complement of $U$, i.e. $V=U\oplus W$.
> 
> >[!proof]-
> > We show that indeed $U+W=V$. Note that any vector in $\mathrm{span}(U+W)$ can be written as a linear combination of $B_{1}\cup B_{2}=B$, so $U+W\subseteq V$, and that any vector in $V$ can be written as a linear combination of $B=B_{1}\cup B_{2}$, so we can see it as a sum of vectors in $\mathrm{span}(B_{1})=U$ and $\mathrm{span}(B_{2})=W$, therefore $V\subseteq U+W$. Therefore we see that $U+V=W$. 
> > Now to show that this sum is really a direct sum, we show that $W$ thus defined indeed has $\{ 0 \}$ intersection with $U$. For, if there is $0\ne v\in U\cap W$, then $v\in U$ and $(-v)\in W$, so $v+(-v)=0\in \mathrm{span}(B_{1}\cup B_{2})$  $=\mathrm{span}(B)$ will not have unique representation, so the intersection has to be $\{ 0 \}$.
> > Therefore for any subspace $U$, we have found a complementary subspace $W$ such that $U\oplus W=V$. <p align="Right">$\blacksquare$</p>
> 
> Therefore every subspace of a finite dimensional space has a complement. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Dimension of sum
> Let $U,W\subseteq V$ be subspaces. Then $$\mathrm{dim}(U+W)+\mathrm{dim}(U\cap W)=\mathrm{dim}(U)+\mathrm{dim}(W).$$

>[!proof]- 
>Firstly we observe that $U\cap W$ is a subspace of both $U$ and $W$. So there are subspaces $U'\subseteq U$ and $W'\subseteq W$ such that $U=(U\cap W)\oplus U'$ and $W=(U\cap W)\oplus W'$, and $V=U'\oplus W'\oplus(U\cap W)$. So we see from the previous proposition's construction that $$\mathrm{dim}(U)=\mathrm{dim}(U\cap W)+\mathrm{dim}(U'),$$ $$\mathrm{dim}(W)=\mathrm{dim}(U\cap W)+\mathrm{dim}(W'),$$ and 
>$$\mathrm{dim}(V)=\mathrm{dim}(U\cap W)+\mathrm{dim}(U')+\mathrm{dim}(W').$$ From this we clearly see that $$\mathrm{dim}(U+W)=\mathrm{dim}(U)+\mathrm{dim}(W)-\mathrm{dim}(U\cap W).$$ <p align="Right">$\blacksquare$</p>
