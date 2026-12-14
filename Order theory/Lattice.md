---
tags:
  - order-theory
  - lattice-theory
aliases:
  - lattice
  - lattices
---
#### Definitions

>[!definition]+ Lattice (initial definition)
> A *lattice* $(X,\leq)$ is a poset such that for all $x,y\in X$, the supremum $x\lor y=\sup_{X}\left\{ x,y \right\}$ and infimum $x\land y=\inf_{X}\left\{ x,y \right\}$ exist. This defines operations $\lor$ and $\land$ on $X$, called *join* and *meet*, respectively.

^31a631

>[!lemma]+ Connecting lemma
> Given a lattice $(X,\leq)$, for all $x,y\in X$, the following are equivalent: $$  x\leq y\quad \iff \quad x\lor y=y\quad \iff \quad x\land y=x.  $$

^0f4123

>[!proof]-
> ($1\Rightarrow 2,3$) For $x,y\in X$, suppose $x\leq y$. Then $y\in \left\{ x \right\}_{X}^{u}$ and $x\in \left\{ y \right\}_{X}^{\ell}$ So $$  \left\{ x,y \right\}_{X}^{u} = \left\{ x \right\}_{X}^{u}\cap \left\{ y \right\}_{X}^{u} = \left\{ y \right\}_{X}^{u}\quad \text{and}\quad \left\{ x,y \right\}_{X}^{\ell}=\left\{ x \right\}_{X}^{\ell}\cap \left\{ y \right\}_{X}^{\ell}=\left\{ x \right\}_{X}^{\ell}.  $$
> This gives us $x\lor y=y$ and $x\land y=x$.
> 
> ($2\Rightarrow 1$) If $x\lor y=y$, then $y\in \left\{ x,y \right\}^{u}$, so $x\leq y$ by [[Partial order#^b44666|definition]].
> ($3\Rightarrow 1$) Similarly, if $x\land y=x$ then $x\in \left\{ x,y \right\}^{\ell}$, so $x\leq y$ by definition. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Properties of join and meet
> Given a lattice $(X,\leq)$, the join and meet operations have the following properties.
> 1. *Associativity.* For $x,y,z\in X$, $$  x\lor(y\lor z) =(x\lor y) \lor z\quad \text{and}\quad x\land(y\land z) =(x\land y) \land z.  $$
> 2. *Commutativity.* For $x,y\in X$, $$  x\lor y=y\lor x\quad \text{and}\quad x\land y=y\land x.  $$
> 3. *Idempotency.* For $x\in X$, $x\lor x=x\land x=x$.
> 4. *Absorption.* For $x,y\in X$, $$  x\lor(x\land y) =x = x\land(x\lor y) .  $$

^4fedde

>[!proof]-
>1. We show that both are equal to $\sup_{X}\left\{ x,y,z \right\}$. Clearly, $$  x\lor(y\lor z) ,(x\lor y) \lor z\in \left\{ x,y,z \right\}^{u}.  $$
>   Suppose $u\in \left\{ x,y,z \right\}^{u}$. Then $x,y,z\leq u$, and $x\lor y\leq u$, and $y\lor z\leq u$. This gives us $x\lor(y\lor z)\leq u$ and $(x\lor y)\lor z\leq u$. Therefore both $x\lor(y\lor z)$ and $(x\lor y)\lor z$ are minimum elements of $\left\{ x,y,z \right\}^{u}$, which, since it exists, is unique, so they are both equal to $\sup_{X}\left\{ x,y,z \right\}$.
>   Similarly we show the dual, as $$  x\land(y\land z) ,(x\land y) \land z\in \left\{ x,y,z \right\}^{\ell},  $$
>   and for any $l\leq x,y,z$, we have $l\leq x\land(y\land z)$ and $l\leq(x\land y)\land z$, making both of these the greatest element of $\left\{ x,y,z \right\}^{\ell}$, so both are equal to $\inf_{X}\left\{ x,y,z \right\}$.
>2. It is immediate from the definition that both $x\lor y$ and $y\lor x$ are the least element in $\left\{ x,y \right\}^{u}$, since $\left\{ x,y \right\}=\left\{ y,x \right\}$. Similarly, both $x\land y$ and $y\land x$ are the greatest element of $\left\{ x,y \right\}^{\ell}$. Both pairs are equal.
>3. By the [[#^0f4123|lemma]], since $x\leq x$, we have $x\lor x=x$ and $x\land x=x$.
>4. Notice that $x\land y\leq x,y$, and $x,y\leq x\lor y$, so by the [[#^0f4123|lemma]] we see that $$  x\lor(x\land y) =x=x\land(x\lor y) .  $$ <p align="Right">$\blacksquare$</p>

>[!proposition]+ Finite meets and joins
> Given a lattice $X$, any nonempty finite subset $S\subseteq X$ has both a supremum $\sup_{X}(S)$ and an infimum $\inf_{X}(S)$, i.e. if $\emptyset\ne S\subseteq X$ is finite then $S^{u}_{X}$ has a least element and $S^{\ell}_{X}$ has a greatest element.

>[!proof]-
> We proceed by [[Principle of mathematical induction|induction]] on the cardinality of $S$. If $S=\left\{ s \right\}$ then of course $$\sup_{X}(S)=s=\inf_{X}(S).$$
> Suppose for $n\in \mathbb{N}$ any $S\subseteq X$ with cardinality $\lvert S \rvert=n$ has a supremum and an infimum. Consider $S'\subseteq X$ of cardinality $n+1$, and let the set be given by $S'=\left\{ x_{0},\dots,x_{n} \right\}$ where $x_{i}\in X$. Then we know that $u\coloneqq\sup_{X}\left\{ x_{1},\dots,x_{n} \right\}$ and $l\coloneqq\inf_{X}\left\{ x_{1},\dots,x_{n} \right\}$ exist. We claim that $x_{0}\lor u=\sup_{X}(S')$ and $x_{0}\land l=\inf_{X}(S')$.
> 
> Firstly, $x_{0}\land l\leq x_i\leq x_{0}\lor u$ for all $i$. So indeed $x_{0}\lor u\in(S')^{u}_{X}$ and $x_{0}\land l\in(S')_{X}^{\ell}$.
> Secondly, suppose $l'\leq x_{i}\leq u'$ for all $i$, i.e. $l'\in(S')_{X}^{\ell}$ and $u'\in(S')_{X}^{u}$. Then necessarily $l'\leq x_{0}\leq u'$ and $l'\leq x_{i}\leq u'$ for all $i\geq1$, so $l'\leq l\leq u\leq u'$, which gives us $l'\leq x_{0}\land l\leq x_{0}\lor u\leq u'$. Therefore indeed $x_{0}\lor u$ is the supremum of $S'$ and $x_{0}\land l$ is the infimum of $S'$. <p align="Right">$\blacksquare$</p>

It turns out that any pair $(\lor,\land)$ of operations satisfying [[#^4fedde|these]] properties gives rise to a natural parital order on the underlying set, and hence give the structure of a lattice.

>[!lemma]+ Algebraic formulation of a lattice
> Given a set $X$ with operations $\lor,\land:X\times X\to X$ such that both $\lor$ and $\land$ are associative, commutative, and for all $x\in X$, we have $x\lor x=x\land x=x$, and for all $x,y\in X$, we have $$  x \land(x\lor y) =x = x\lor(x\land y) ,  $$
> then the following relation is a partial order under which $X$ is a lattice: $$  \forall x,y\in X,\quad x\leq y\iff x \land y = x.  $$

>[!proof]-
> >[!claim]+ 
> > The relation $(\leq)$ defined above is a partial order.
> 
> >[!proof]-
> > 1. For $x\in X$, since $x\land x=x$, we have $x\leq x$, so $(\leq)$ is reflexive.
> > 2. For $x,y\in X$, if $x\leq y$ and $y\leq x$, then $$  x = x\land y=y\land x=y,  $$
> >    since $\land$ is commutative, so $x=y$. Therefore $(\leq)$ is antisymmetric.
> > 3. For $x,y,z\in X$, if $x\leq y$ and $y\leq z$, then $$  x = x\land y= x\land(y\land z) = (x\land y) \land z=x\land z,  $$
> >    since $\land$ is associative, so $x\leq z$. Therefore $(\leq)$ is transitive. <p align="Right">$\blacksquare$</p>
> 
> >[!claim]+ 
> > The definition of the order $(\leq)$ is dual in $\land$ and $\lor$, i.e. for all $x,y\in X$, $$  x\land y=x \iff x\lor y=y.  $$
> 
> >[!proof]-
> > ($\quad\Longrightarrow\quad$) Suppose $x\land y=x$. Then $$  x \lor y = (x\land y) \lor y = y\lor(y\land x)=y,  $$
> > by the absorption property.
> > ($\quad\Longleftarrow\quad$) Dually, suppose $x\lor y=y$. Then $$  x\land y=x\land(x\lor y) =x,  $$
> > again, by the absorption property. <p align="Right">$\blacksquare$</p>
> 
> >[!claim]+ 
> > The poset $(X,\leq)$ is a lattice. In fact, for all $x,y\in X$, we have $$  \sup _{X}\left\{ x,y \right\}=x\lor y\quad \text{and}\quad \inf _{X}\left\{ x,y \right\}=x\land y.   $$
> 
> >[!proof]-
> > For $x,y\in X$, note that $x\lor y\in \left\{ x,y \right\}^{\ell}$, since $$  (x\land y) \land x = (x\land x)\land y=x\land y= x\land (y\land y)= (x\land y) \land y,   $$
> > so $x\land y\leq x,y$. Simiarly, notice that $$  x\lor(x\lor y) =(x\lor x) \lor y=x\lor y= x\lor(y\lor y) =y\lor(x\lor y) ,   $$
> > so $x\lor y\in \left\{ x,y \right\}^{u}$ as well.
> > 
> > Now, suppose $l\in \left\{ x,y \right\}^{\ell}$, i.e. $l\leq x,y$. Then $$  l\land(x\land y) =(l\land x) \land y=l\land y=l,   $$
> > so $l\leq x\land y$, i.e. $x\land y$ is the greatest element of $\left\{ x,y \right\}^{\ell}$. Similarly, suppose $u\in \left\{ x,y \right\}^{u}$, i.e. $x,y\leq u$. Then $$  (x\lor y) \lor u = x\lor(y\lor u) =x\lor u=u,  $$
> > which has been shown above to be equivalent to $x\lor y\leq u$, so $x\lor y$ is the least element of $\left\{ x,y \right\}^{u}$.
> > 
> > Therefore we conclude that $(X,\leq)$ is a lattice, and $$  \sup _{X}(\left\{ x,y \right\}) =x\lor y\quad \text{and}\quad \inf _{X}\left\{ x,y \right\}=x\land y.   $$ <p align="Right">$\blacksquare$</p>
> 
> This shows that indeed any set with a pair of idempotent, associative, commutative, mutually absorptive operations on a set uniquely specifies a lattice structure on the set. <p align="Right">$\blacksquare$</p>

This gives us the definition of a lattice that we will be using from here on. Any statement with the [[#^31a631|initial definition]] in mind will be refer to a lattice as a *lattice order*.

>[!definition]+ Lattice
> A lattice $(X,\lor,\land)$ is a set $X$ with binary operations $\lor,\land: X\times X\to X$ satisfying the following properties:
> 1. *Associativity.* For all $x,y,z\in X$, $$  x\lor(y\lor z) = (x\lor y) \lor z\quad \text{and}\quad x\land(y\land z) =(x\land y) \land z.    $$
> 2. *Commutativity.* For all $x,y\in X$, $$  x\lor y=y\lor x\quad \text{and}\quad x\land y=y\land x.  $$
> 3. *Idempotency.* For $x \in X$, $x\lor x=x=x\land y$.
> 4. *Absorption.* For $x,y\in X$, $$  x \lor(x\land y) = x= x\land(x\lor y) .  $$

### Bounded lattice

>[!definition]+ Bounded lattice
> A lattice $(X,\lor,\land)$ is *bounded* if $\lor$ and $\land$ have identities $0\in X$ and $1\in X$ respectively, i.e. if there are $0,1\in X$ such that for all $x\in X$, $$  0\lor x=x=1\land x.  $$
> The lattice is *bounded above* if $\land$ has an identity $1$, and *bounded below* if $\lor$ has an identity $0$.

>[!corollary]+ Lattice order
> 1. Evidently, a bounded lattice order is a bounded poset, i.e. with a poset with a top element ($\top=1$) and a bottom element ($\bot = 0$).
> 2. For a bounded lattice, for all $x\in X$, we have $0\land x=0$ and $1\lor x=1$.
> 3. A lattice order $X$ has a top element $\top$ if and only if $\top$ is the identity of the $\land$ operation.
> 4. A lattice order $X$ has a bottom element $\bot$ if and only if $\bot$ is the identity of the $\lor$ operation.

### Complete lattice

>[!definition]+ Complete lattice
> A lattice $(X,\lor,\land)$ is *complete* if for any nonempty subset $\emptyset\ne S\subseteq X$, the supremum $\bigvee_{X}S$ and infimum $\bigwedge_{X}S$ exist, i.e. $S^{u}_{X}$ has a least element and $S_{X}^{\ell}$ has a greatest element, such that for all $s\in S$, $$  s\lor \bigwedge_{X} S = s= s\land \bigvee_{X} S.  $$
> Subsequentially, the lattice is *join-complete* if every nonempty subset $\emptyset\ne S\subseteq X$, $S_{X}^{u}$ has a least element, i.e. $S$ has a supremum $$ \bigvee_{X} S\coloneqq  \sup _{X}(S),  $$
> and is *meet-complete* if every nonempty subset $\emptyset\ne S\subseteq X$, $S_{X}^{\ell}$ has a greatest element, i.e. $S$ has an infimum $$  \bigwedge_{X} S\coloneqq \inf _{X}(S) .   $$

>[!corollary]+ Completeness implies boundedness
> If a lattice $X$ is join-complete, then it is bounded above, since $1=\bigvee_{X}X$, and if it is meet-complete, then it is bounded below, since $0=\bigwedge_{X}X$.
> Consequentially, a complete lattice is bounded.

>[!proposition]+ Characterisation of complete lattices
> Given a lattice $X$, the following are equivalent.
> 1. $X$ is complete;
> 2. Every subset $S\subseteq X$ has a join $\bigvee_{X}S$ and meet $\bigwedge_{X}S$;
> 3. $X$ is bounded above ($1\in X$) and meet-complete;
> 4. $X$ is bounded below ($0\in X$) and join-complete.

>[!proof]-
> ($1 \Rightarrow 2$) For a subset $S\subseteq X$, if $S\ne \emptyset$, then $\bigvee_{X}S$ and $\bigwedge_{X}S$ exist since $X$ is complete. If $S=\emptyset$, then note that $$  \bigvee_{X} S = 0\quad \text{and}\quad \bigwedge_{X} S = 1,  $$
> since for all $s\in \emptyset=S$ and $x\in X$, $s\leq x$ and $x\leq s$ holds, and $0\leq x\leq1$ for all $x\in X$ giving us there required supremum and infimum.
> ($1\Rightarrow 3,4$, $2\Rightarrow 1$) Trivial.
> 
> ($3\Rightarrow 1$) Consider any nonempty subset $S\subseteq X$. The infimum $\bigwedge_{X}S$ already exists. Since $s\leq1$ for all $s\in S$, we see that $1\in S_{X}^{u}\ne \emptyset$ so $\bigwedge_{X}S_{X}^{u}$ exists, and is the greatest element of $(S_{X}^{u})^{\ell}$. Since $s\leq u$ for all $s\in S$ and $u\in S_{X}^{u}$, we know that $S\subseteq(S_{X}^{u})^{\ell}$. This means $s\leq \bigwedge_{X}S_{X}^{u}$ for all $s\in S$, i.e. $\bigwedge_{X}S_{X}^{u}\in S_{X}^{u}$ is the least upper bound of $S$. Therefore the supremum $\bigvee_{X}S=\bigwedge_{X}S_{X}^{u}$ exists as well, and $X$ is a complete lattice.
> 
> ($4\Rightarrow 1$) Dually, for any nonempty subset $S\subseteq X$, the supremum $\bigvee_{X}S$ exists. Moreover, we have $0\in S_{X}^{\ell}\ne \emptyset$, and $(S_{X}^{\ell})^{u}$ has a least element $\bigvee_{X}S_{X}^{\ell}$, which is also a lower bound of $S$, i.e. the greatest lower bound. So $\bigwedge_{X}S=\bigvee_{X}S_{X}^{\ell}$ exists, and $X$ is a complete lattice. <p align="Right">$\blacksquare$</p>

