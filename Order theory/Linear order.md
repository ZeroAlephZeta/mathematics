
>[!definition]+ Linear order
> Given a set $X$, a *linear order* or *total order* $(\leq)\subseteq X^{2}$ on $X$ is a [[Relation|relation]] with the following properties:
> 1. *Reflexivity.* For all $x\in X$, $x\leq x$.
> 2. *Antisymmetry.* For all $x,y\in X$, if $x\leq y$ and $y\leq x$ then $x=y$.
> 3. *Transitivity.* For all $x,y,z\in X$, if $x\leq y$ and $y\leq x$ then $x\leq z$.
> 4. *Dichotomy.* For all $x,y\in X$, $x\leq y$ or $y\leq x$.
> 
> Equivalently, a linear order is a [[Partial order|partial order]] with dichotomy, i.e. in which every two elements are comparable.
> 
> A *linearly ordered set*, or *totally ordered set*, or *chain* $(X,\leq)$ is a set $X$ with a linear order $(\leq)$ on it.

^28d24f

>[!corollary]+ Lattice
> Any chain $(X,\leq)$ is also a [[Lattice|lattice]] since for all $x\leq y\in X$, we have $$  x\lor y=y\quad \text{and}\quad x\land y=x.  $$

>[!definition]+ Strict order
> Given a set $X$, a *strict order* or *pseudo-order* $(<)\subseteq X^{2}$ on $X$ is a [[Relation|relation]] with the following properties:
> 1. *Irreflexivity.* For all $x\in X$, $x\not< x$, i.e. $x<x$ is false.
> 2. *Transitivity.* For all $x,y,z\in X$, if $x<y$ and $y<z$ then $x<z$.
> 3. *Trichotomy.* For all $x,y\in X$, exactly one of the following are true: either $x< y$, or $y<x$ or $x=y$.

^63c957

Strict orders and linear orders directly correspond with each other by a very simple construction.

>[!proposition]+ Strict and linear orders
> Given a set $X$, if $\prec$ is a strict order and $\leq$ is a linear order on $X$, then
> 1. the relation $\preceq$ defined by $x\preceq y$ if and only if $x\prec y$ or $x=y$, is a linear order on $X$; and
> 2. the relation $<$ defined by $x<y$ if and only if $x\leq y$ and $x\ne y$ is a strict order on $X$.
> 
> Moreover, these constructions are inverses of each other.

>[!proof]-
> 1. For all $x,y,z\in X$, $$  \begin{align}    \top &  \equiv  x=x   \implies (x\prec x \lor x=x) \equiv \boxed{ x \preceq x }. \\                      (x\preceq y \land y\preceq x) &   \implies (x\prec y \lor x=y) \land(y\prec x\lor y=x) \\   &   \implies (x\prec y \land y\prec x) \lor (x=y\land y\prec x) \lor(x\prec y\land x=y) \lor (x=y) \\  & \implies \bot \lor\bot\lor \bot  \lor (x=y) \implies \boxed{ x=y }. \\                  (x \preceq y \land y\preceq z) &  \implies (x\prec y \lor x=y) \land (y\prec z\lor y=z) \\ & \implies (x\prec y \land y\prec z) \lor(x=y\land y\prec z) \lor (x\prec y\land y=z) \lor(x=y=z) \\  & \implies (x\prec z) \lor (x\prec z) \lor (x\prec z) \lor (x=z) \implies \boxed{ x\preceq z }. \\                     \top  & \equiv (x\prec y) \lor(y\prec x) \lor(x=y)  \implies  (x\prec y\lor x=y) \lor (y\prec x \lor y=x) \\  & \equiv \boxed{ (x\preceq y) \lor (y\preceq x)  }.     \end{align}   $$
>    Therefore $(\preceq)$ is a linear order.
> 2. For all $x\in X$, since $x\ne x$ is false, necessarily $x\leq x \land x\ne x$ is false as well, so $x\not< x$. For $x,y,z\in X$, if $x<y$ and $y<z$ then $x\leq y\leq z$ and $x\ne y\ne z$, which implies $x\leq z$, and also implies $x\ne z$ since otherwise $x=y=z$ would hold. Therefore $x<z$ holds as well. Also, one of $x<y$, $y<x$, and $x=y$ holds, because $x\leq y\lor y\leq x$ implies either $x=y$ or $x<y \lor y<x$, exclusively. Consequentially $x=y$ cannot be true together with $x<y$ or with $y<x$. Moreover, $x<y$ and $y<x$ cannot be true together since $$  (x<y \land y<x) \implies (x\leq y\land x\ne y\land y\leq x\land y\ne x) \implies (x=y\land x\ne y) \implies  \bot .  $$
>    Therefore exactly one of $x<y$, or $y<x$, or $x=y$ hold, and $(<)$ is a strict order.
> 
> Note that given these orders $\prec$ and $\leq$, $$  (x\prec y \lor x=y) \land (x\ne y) \iff (x\prec y \land x\ne y) \lor (x=y\land x\ne y) \iff x\prec y,  $$
> since $x\prec y$ implies $x\ne y$. Also, $$  (x\leq y\land x\ne y) \lor x=y \iff (x\leq y\lor x=y) \land (x\ne y\lor x=y) \iff x\leq y.  $$
> Therefore these two constructions are inverses on each other. <p align="Right">$\blacksquare$</p>

>[!definition]+ Well-order
> Given a set $X$, a *well-order* $(\leq)$ is a [[Linear order#^28d24f|linear order]] such that every nonempty subset $S\subseteq X$ has a least element. $$  \forall S\subseteq X,\; S\ne \emptyset \implies \exists s_{0}\in S: \forall s\in S,\; s_{0}\leq s.  $$
> 
> Given a set $X$, a *strict well-order* $(<)$ is a [[Linear order#^63c957|strict order]] such that every nonempty subset $S\subseteq X$ has a least element. $$  \forall S\subseteq X,\; S\ne \emptyset \implies \exists s_{0}\in S: \forall s\in S,\;(s_{0}=s\lor s_{0}<s) .  $$
> 
> A *well-ordered set* or a *strictly well-ordered set* is a set $X$ with a well-order or a strict well-order, respectively.

