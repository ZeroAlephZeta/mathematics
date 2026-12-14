---
aliases:
  - ZFC
tags:
  - foundations
  - set-theory
---
> Any mathematical object is a set.

We take sets as the fundamental mathematical building block and build from there. The axioms of axiomatic set theory are as follows:
1. **Extensionality.** Two sets are equal if and only if they have the same elements. $\forall x \forall y [\forall z (z \in x \Leftrightarrow z \in y) \Leftrightarrow (x=y) ]$.
2. **Regularity.** Every non-empty set contains a member disjoint with itself. $\forall x \neq \emptyset \ \exists y \in x: \ \not \exists z:(z \in y \wedge z \in x)$. ^cd787b
3. **Pairing.** For any two sets there is a set containing the two. $\forall x \forall y \ \exists z : (x \in z \wedge y \in z)$.
4. **comprehension.** Given a set and a property, there is a subset of the set containing elements satisfying the property. $\forall x \forall P \ \exists y =\{z \in x | P(z)\}$. ^6d5d9a
5. **Power set.** Given any set, there is a set of all of its subsets. $\forall x \exists \mathcal{P}(x)=\{y \subset x\}$.
6. **Union set.** For any set the union of its elements is a set. $\forall x \exists y = \bigcup x = \bigcup_{z \in x} z$.
7. **Replacement.** Image of a set under any definable function is a set. $\forall x \forall P \ \exists y = \{z | \exists u \in x : P(z,u)\}$.
8. **Infinity.** There is an infinite set. $\exists S: (\emptyset \in S \wedge (x \in S \Rightarrow x \cup \{x\} \in S))$.
9. **[[Axiom of Choice]].** Every collection of non-empty sets has a choice function on it. $\forall x((u \in x \Rightarrow u \neq \emptyset) \Rightarrow (\exists f:x \to \bigcup x : \forall y \in x \ f(y) \in y))$.

---

One of the greatest foundational issues of naïve set theory is the *principle of uncomprehension*, i.e. that for any predicate $\phi$, there is a set $S$ such that $x\in S$ if and only if $\phi(x)$.
In conventional notation, we can get the set $\left\{ x : \phi(x) \right\}$. Taking the predicate $$  \phi(x): x\not\in x,  $$
we get the set $R=\left\{ x\mid \phi(x) \right\}$, for which $\phi(R)\iff \lnot \phi(R)$, i.e. [[Paradoxes in naïve set theory#Russell's paradox|Russell's paradox]].

The theories $\mathsf{ZF}$ and $\mathsf{ZFC}$ of sets are founded on [[First order logic|FOL]], i.e. they are a *first order theory*. There are no inherently defined #d constants or operations. There are two binary relations, *membership $\in$* and *equality $=$*, that are related by the axiom of extensionality.

###### The axiom of existence

>[!axiom]+ Existence
> There exists a set. $$\exists x\,(x=x).$$

^3815b1
###### The axiom of extensionality

>[!axiom]+ Extensionality
> Two sets are equal if and only if they have the same elements.
> $$  \forall x\,\forall y\, (x=y\iff \forall z\,(z\in x\iff z\in y)).  $$

^769006

>[!remark]+ Other systems of logic
> In systems other than first order logic, equality may not be given or be verifiable. In that case we replace this equality by $$  \forall w\,(w\in x\iff w\in y)\land \forall z\,(x\in z \iff y\in z).  $$
> Under this reformulation, the axiom of extensionality says that $$  \forall w\, (w\in x \iff w\in y) \Longrightarrow \forall z\,(x \in z\iff y\in z).  $$

>[!proposition]+ Equality is an equivalence
> The equality relation $=$ is an equivalence relation.

>[!proof]-
> Trivial. #d <p align="Right">$\blacksquare$</p>

###### The axiom of regularity

>[!axiom]+ Regularity
> Every either contains no elements or contains an element disjoint from itself. $$  \forall x\, (\forall z\, (z\not\in x)\lor \exists y\,(y\in x\land \forall w\, \lnot (w\in y \land  w\in x))).  $$

^23eafe

This is also known as the *axiom of foundation*, and it ensures that poorly behaved and nested sets do not exist. In fact, this is equivalent to [[#^0509a2|this]] proposition, that *no set contains itself*. This gives us a certain direction regarding the membership relation $\in$ itself, namely that it is *irreflexive*. Moreover, we can [[#^5661d7|show]] that this membership relation is *asymmetric* as well, so for all set $x$ and $y$, $$  (x\in y)\land(y\in x)   $$
is false. One standard property of relations remains to be discussed regarding $\in$: *transitivity*.

>[!definition]+ Transitive set
> A set $x$ is said to be *transitive* or *$\in$-transitive* if for all sets $y$ and $z$, $z\in y\in x$ implies $z\in x$.

Certainly, it is true that sets exist that are not transitive, say $\left\{ \left\{ \emptyset \right\} \right\}$. Also, sets exist on which $\in$ is transitive, like $\left\{ \emptyset, \left\{ \emptyset \right\} \right\}$. The obvious question then is, whether every set has a *transitive closure*, i.e. for each set $x$ is there a set $\mathrm{TC}(x)$ which is the smallest transitive set containing $x$?

###### The axiom schema of comprehension

Once we have an existing set defined upto equality, we can resolve the issue of comprehension by *restricting* it.

>[!axiom]+ (Schema) Comprehension
> For any predicate $\phi(x,p)$ with parameter $p$ and every given set there is a set whose elements are the elements, of the given set, satisfying the predicate.
> $$  \forall p\,\forall x\,\exists y\, \forall z\,(z\in y\iff(z\in x\land \phi(z,p))).  $$

^e9101b

Since first order logic does not allow quantification over all predicates, instead of an axiom, we use an *axiom schema* which gives an axiom for each individual predicate.

>[!proposition]+ Null set
> There is a unique *empty set*, i.e. there exists a set which contains no sets, and it is unique upto equality.

>[!proof]-
> By the axiom of [[#^3815b1|existence]] there is a set $X$. Consider the predicate $$  \phi(x): x\ne x.  $$ By the axiom of [[#^e9101b|comprehension]], there is a set $\emptyset$ such that $x\in \emptyset$ if and only if $x\in X$ and $\phi(x)$ is true. But $\phi(x)$ is always false for every set, i.e. for every set $x$, $x\in \emptyset$ is false. Therefore $\emptyset$ contains no set.
> 
> To show that it is unique, suppose there is a set $\omega$ such that contains no elements, i.e. $$  \forall x\, (x\not\in \emptyset) \land (x\not\in \omega) \quad \Longrightarrow\quad  \forall x\, (x\not\in \emptyset \iff x\not\in \omega)\quad \iff \quad  \forall x\, (x\in \emptyset \iff x\in \omega) , $$
> i.e., by the axiom of [[#^769006|extensionality]], $\emptyset=\omega$. Therefore this *empty set* is unique. <p align="Right">$\blacksquare$</p>

>[!definition]+ Empty set
> The *empty set* $\emptyset$ is the unique set with no elements.

>[!corollary]- Nonempty sets
> For a set $x$ if $x\ne \emptyset$ then there is a set $y\in x$.

>[!proposition]+ Self-containment
> No set is a member of itself. $\lnot\exists x\,( x\in x)$.

^0509a2

>[!proof]-
> (Negation) Suppose there is a set $x$ such that $x\in x$. Consider the predicate $$  \phi(z,p): z = p.  $$
> By the axiom of [[#^6d5d9a|comprehension]] there is a set $y$ such that $z\in y$ if and only if ($z\in x$ and) $z=x$. So the only element of $y$ is $x$, and $y$ is not disjoint from $x$ since $x\in x$ and $y\in x$: $$  \exists y\, (x\in y\land \forall z\, (z\in y\Rightarrow (x\in z \land x\in y))),  $$
> which is the negation of the axiom of [[#^23eafe|regularity]], hence such a set $x$ cannot exist. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Intersection
> For any non-empty set $x\ne \emptyset$, there is a set $s$ such that if $a\in s$ then for all $z\in x$, $a\in z$. $$  \forall x \, \big(\exists z\,(z\in x) \implies  \exists s\,\forall a\, (a\in s\iff\forall z\, (z\in x \Rightarrow a\in z))\big).  $$

>[!proof]-
> Given a non-empty set $x$, let $x_{0}\in x$. Then consider the following predicate: $$  \phi(t,p): \forall z\,(z\in p\implies  t\in z).  $$
> Then by the [[#^e9101b|comprehension]] there is a set $s$ such that $a\in s$ if and only if $a\in x_{0}$ and $\phi(a,x)$. <p align="Right">$\blacksquare$</p>

>[!definition]+ Intersection
> For a non-empty set $x$ the *intersection* $\bigcap x$ is the unique set such that $t\in \bigcap x$ if and only if $t\in y$ for all $y\in x$.

Unrestricted comprehension gave us sets of the form $\left\{ x\mid \phi(x) \right\}$. From restricted comprehension, we get sets of the form $\left\{ x \mid x\in A \land \phi(x) \right\}$, commonly written $\left\{ x\in A \mid \phi(x) \right\}$, where $A$ is some set that has been shown to exist already (i.e. independent of the definition of this new set). The change that has been made is rather subtle: $$  \left\{ x\in A : \phi(x) \right\} \quad \text{ as compared to }\quad \left\{ x: \phi(x) \right\} , $$
but the loss is great so far. Most following axioms are there to make up for said loss, i.e. they axiomatise the existence of new sets.

On the other hand, given a set $x$, suppose we use the predicate $\phi$ to form the set $\left\{ a\in x: \phi(x) \right\}$ denoted $y$. Then we see that if $z\in y$ then necessarily $z\in x$. This gives us a *subset*.

>[!definition]+ Subset
> A set $y$ is called a *subset* of another set $x$, denoted $y\subseteq x$, if $a\in y$ implies $a\in x$.

The natural question that arises is that of all the subsets of a set, i.e. the set of all subsets of any set. The existence of that is postulated by the following.

###### The axiom of power set

>[!axiom]+ Power set
> For every given set there is a set containing every subset of the given set.
> $$  \forall x\, \exists p: \forall y\,(\forall a\,(a\in y \Rightarrow  a\in x) \Rightarrow y\in p).  $$

^a25d52

>[!proposition]+ Set of subsets
> For every set $x$ there is a unique set $\mathcal{P}(x)$ of all subsets of $x$, i.e. $y\in \mathcal{P}(x)$ if and only if $y\subseteq x$.

>[!proof]-
> Given a set $x$ we form the set $p$ as specified in the [[#^a25d52|axiom]] and consider the following predicate: $$  \phi(z): \forall a\, (a\in z \Rightarrow a\in x).  $$
> Then the set $\mathcal{P}(x)\coloneqq\left\{ y\in p: \phi(y) \right\}$ formed by [[#^e9101b|comprehension]] is the required power set. <p align="Right">$\blacksquare$</p>

>[!definition]+ Power set
> Given a set $x$, the *power set* $\mathcal{P}(x)$ is the unique set of all subsets of $x$.

^aab3b1

###### The axiom of pairing

Given two sets we ask if we can have a bigger set containing both of them. 

>[!axiom]+ Pairing
> For any two sets there is a set containing both given sets. $$  \forall x \, \forall y\, \exists z \, (x\in z \land x\in y).  $$

^ce2bcb

>[!proposition]+ Pairs and singletons
> 1. For all sets $x$ and $y$, there is a set $p$, denoted $\left\{ x,y \right\}$ such that $z\in p$ if and only if $z=x$ or $z=y$. $$  \forall x\, \forall y\, \exists p\, \forall z\, (z\in p \iff (z=x \lor z=y)).  $$
> 2. For every set $x$ there is a set $s$, denoted $\left\{ x \right\}$ such that $y\in s$ if and only if $y=x$. $$  \forall x\, \exists s \, \forall y\, (y\in s\iff y=x).  $$

^20fb82

>[!proof]-
>1. For sets $x$ and $y$, by the axiom of [[#^ce2bcb|pairing]] there is a set $z$ such that $x\in z$ and $y\in z$, i.e. for set $a$, if $a=x$ or $a=y$, then $a\in z$. Define a predicate $\phi(a):(a=x\lor a=y)$. Then by the axiom of [[#^6d5d9a|comprehension]]. there is a set $p\coloneqq \left\{ a\in z \mid \phi(a) \right\}$, such that $a\in p$ if and only if $a\in z$ and $a=x\lor a=y$. Now we see that $$  (a\in z )\land (a=x\lor a=y) \iff (a=x\lor a=y) \quad \text{since}\quad (a=x\lor a=y)\Rightarrow a\in z.  $$
>   Therefore the set $p$ is such that $a\in p$ if and only if $a=x$ or $a=y$.
>2. In the previous proof, using $y\coloneqq x$, we see that there is a set $s$ such that $a\in s$ if and only if $a=x$ or $a=y=x$, i.e. if and only if $a=x$. <p align="Right">$\blacksquare$</p>

>[!lemma]+ Extension of pairs and singletons
>1. For any set $x$, we have $\left\{ x \right\}=\left\{ x,x \right\}$.
>2. For sets $x$ and $y$, $\left\{ x \right\}=\left\{ y \right\}$ if and only if $x=y$.
>3. For sets $a$, $b$, $c$, and $d$, $\left\{ a,b \right\}=\left\{ c,d \right\}$ if and only if $a=c$ and $b=d$, or $a=d$ and $b=c$.

^6f4c22

>[!proof]-
> 1. For some set $p$, if $p\in \left\{ x \right\}$. Then by [[#^20fb82|definition]] $p=x$, i.e. $p=x\lor p=x$, which in turn means $p\in \left\{ x,x \right\}$. If $p\in \left\{ x,x \right\}$ then $p=x\lor p=x$, hence $p=x$, so $p\in \left\{ x \right\}$.
> 2. ($\quad\Longrightarrow\quad$) Suppose for sets $x$ and $y$ we have $\left\{ x \right\}=\left\{ y \right\}$. Since $x\in \left\{ x \right\}$, we have $x\in \left\{ y \right\}$, which means $x=y$.
>    ($\quad\Longleftarrow\quad$) Suppose $x=y$. Then for any set $p$, if $p\in \left\{ x \right\}$, then $p=x$, so $p=y$, hence $p\in \left\{ y \right\}$, and if $p\in \left\{ y \right\}$ then $p=y$, so $p=x$, hence $p\in \left\{ x \right\}$. Therefore $\left\{ x \right\}=\left\{ y \right\}$.
> 3. ($\quad\Longrightarrow\quad$) Suppose $\left\{ a,b \right\}=\left\{ c,d \right\}$. Since $a\in \left\{ a,b \right\}$, we have $a\in \left\{ c,d \right\}$, so $a=c$ or $a=d$. Similarly $b=c$ or $b=d$. Moreover, we have $c=a$ or $c=b$, and $d=a$ or $d=b$. If $a=c$ and $b=c$, then $a=b=c=d$. Similarly so if $a=d$ and $b=d$. Otherwise $a=c$ nad $b=d$, or $a=d$ and $b=c$.
>    ($\quad\Longleftarrow\quad$) First suppose $a=c$ and $b=d$. For a set $z$, if $z\in \left\{ a,b \right\}$, then $z=a$ or $z=b$, hence $z=c$ or $z=d$, so $z\in \left\{ c,d \right\}$. And if $z\in \left\{ c,d \right\}$, then $z=c$ or $z=d$, hence $z=a$ or $z=b$, so $z\in \left\{ a,b \right\}$. Hence $\left\{ a,b \right\}=\left\{ c,d \right\}$. The case for $a=d$ and $b=c$ is similar. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Equality of pair and singleton
> Combining parts (1) and (3) we see that for sets $x$, $y$, and $z$, if $\left\{ x \right\}=\left\{ y,z \right\}$, then $x=y=z$.

^d3b67f

>[!proposition]+ Asymetry of membership
> For all sets $x$ and $y$, it is false that $x\in y$ and $y\in x$.

^5661d7

>[!proof]-
> Suppose there are sets $x$ and $y$ such that $x\in y\in x$. Consider the pair $z\coloneqq\left\{ x,y \right\}$. Then for $t\in z$, either $t= x$ or $t= y$. But $y\in x$ and $y\in z$, and $x\in y$ and $x\in z$, therefore $z$ contains no elements disjoint with itself, contradicting [[#^cd787b|regularity]]. Therefore such set $x$ and $y$ cannot exist. <p align="Right">$\blacksquare$</p>

>[!definition]+ Ordered pairs
> For all sets $x$ and $y$ the set $\left\{ \left\{ x \right\},\left\{ x,y \right\} \right\}$ exists and is called the *ordered pair* $\langle x,y \rangle$.

>[!lemma]+ Characterisation of ordered pairs
> For sets $a,b,c,d$, $$  \langle a,b \rangle =\langle c,d \rangle \iff (a=c\land b=d).  $$

>[!proof]-
> ($\quad\Longrightarrow\quad$) Suppose $\langle a,b \rangle=\langle c,d \rangle$, i.e. $$  \left\{ \left\{ a \right\},\left\{ a,b \right\} \right\}=\left\{ \left\{ c \right\},\left\{ c,d \right\} \right\}.  $$
> [[#^6f4c22|Then]] $\left\{ a \right\}=\left\{ c \right\}$ and $\left\{ a,b \right\}=\left\{ c,d \right\}$, or $\left\{ a \right\}=\left\{ c,d \right\}$ and $\left\{ a,b \right\}=\left\{ c \right\}$. In the former case, we see that $$  \begin{align}  & (a=c)\land((a=c \land b=d)\lor(a=d\land  b=c))  \\   \iff &  (a=c\land a=c\land b=d)\lor(a=c\land a=d\land b=c) \\  \iff  & (a=c\land b=d)\lor(a=b=c=d)\iff (a=c\lor b=d). \end{align}  $$
> and in the latter case we [[#^d3b67f|see]] that $a=c=d$ and $c=a=b$, so $a=b=c=d$. In both cases we have $a=c$ and $b=d$.
> ($\quad\Longleftarrow\quad$) Suppose $a=c$ and $b=d$. [[#^6f4c22|Then]] $\left\{ a \right\}=\left\{ c \right\}$ and $\left\{ a,b \right\}=\left\{ c,d \right\}$, then again $$\left\{ \left\{ a \right\},\left\{ a,b \right\} \right\}=\left\{ \left\{ c \right\},\left\{ c,d \right\} \right\}.$$ <p align="Right">$\blacksquare$</p>

###### The axiom of union

>[!axiom]+ Union
> For every set there is a set containing every element of every element of the given set.
> $$  \forall x\, \exists u\, \forall z\,(\exists y\, (y\in x\land z\in y) \Rightarrow z\in u).  $$

^ddeccc

>[!proposition]+ Union set
> For every set $x$ there is a set $u$ such that $z\in u$ if and only if there is $y\in x$ such that $z\in y$.

>[!proof]-
> Given a set $x$, we take the set $v$ given by the [[#^ddeccc|axiom]], such that if there is $y\in x$ such that $z\in y$ then $z\in v$, and consider the following predicate: $$  \phi(z): \exists y:(y\in x\land z\in y).  $$
> Then we [[#^e9101b|comprehend]] the set $u\coloneqq \left\{ z\in v: \phi(z) \right\}$, which is the required set, since now $z\in u$ also implies that there is $y\in x$ such that $z\in y$. <p align="Right">$\blacksquare$</p>

>[!definition]+ Union set
> For evey set $x$, the *union set* $\bigcup x$ is the unique set such that $z\in \bigcup x$ if and only if there is $y\in x$ with $z\in y$.

>[!definition]+ Binary union and intersection
> For sets $x$ and $y$ we define the *union* $x\cup y\coloneqq\bigcup \left\{ x,y \right\}$ and the *intersection* $x\cap y\coloneqq\bigcap \left\{ x,y \right\}$.

^9836c1

>[!corollary]- Singleton
> For any set $x$, $$  \bigcup \left\{ x \right\}=\bigcap \left\{ x \right\}=x.  $$

^339c36

>[!proposition]+ Set of ordered sets
> Given sets $x$ and $y$ there is a set $p$ such that $z\in p$ if and only if there are $a\in x$ and $b\in y$ such that $z=\langle a,b \rangle$.

>[!proof]-
> Given sets $x$ and $y$, consider $u\coloneqq\mathcal{P}(\mathcal{P}(x\cup y))$, whose existence can be shown from [[#^aab3b1|power sets]] and [[#^9836c1|unions]]. Consider the predicate $$  \phi(z): \exists a\,\exists b \,(a\in x\land b\in y\land z=\langle a,b \rangle ).   $$
> In abbreviated terms, this gives us the set $$p\coloneqq\left\{ z\in \mathcal{P}(\mathcal{P}(x\cup y)): \exists a\in x\,\exists b\in y\, z=\langle a,b \rangle \right\}.$$ <p align="Right">$\blacksquare$</p>

>[!definition]+ Cartesian product
> Given sets $x$ and $y$, the *Cartesian product* $x \times y$ is the set of all ordered pairs $\langle a,b \rangle$ where $a\in x$ and $b\in y$.

>[!definition]+ Function
> Given sets $x$ and $y$, a *function $f: x\to y$ from $x$ to $y$* is a subset $f\subseteq x \times y$ such that
>- for all $a\in x$ there is $b\in y$ such that $\langle a,b \rangle\in f$, and
>- for $a\in x$ and $b,b'\in y$, if $\langle a,b \rangle,\langle a,b' \rangle\in f$ then $b=b'$.

>[!remark]+ Notation
> Since it is evident that for a function $f: x\to y$, for each $a\in x$ there is a unique $b\in y$ such that $\langle a,b \rangle\in f$, we denote this $b\in y$ by $f(x)$.

>[!proposition]+ Set of functions
> Given sets $x$ and $y$, there is a set $y^{x}$ such that $f\in E$ if and only if $f: x\to y$ is a function.

>[!proof]-
> Consider the set $\mathcal{P}(x\times y)$. Since every function $f: x\to y$ is a subset $f\subseteq x \times y$, we have $f\in \mathcal{P}(x \times y)$. Consider the predicate $\phi(z,x,y)$ given by "$z: x\to y$ is a function", and we see that $y^{x}\coloneqq \left\{ f\in \mathcal{P}(x \times y): \phi(f,x,y) \right\}$ is the required set. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Equality of functions
> For sets $a$, $b$, $c$, and $d$, given functions $f: a\to b$ and $g: c\to d$, they are equal, $f=g$, if and only if $a=c$, and for all $x\in a=c$, $f(x)=g(x)$.

###### The axiom of infinity

>[!axiom]+ Infinity
> There is a set $w$ such that $\emptyset\in w$ and for all $x$ if $x\in w$ then $x\cup \left\{ x \right\}\in w$. $$  \exists w\,(\emptyset \in w\land \forall x\,(x\in w\Rightarrow x\cup \left\{ x \right\}\in w)).  $$



###### The axiom of replacement

>[!axiom]+ Replacement
> For any functional predicate, and every set, there is a set containing the image of the given set under the predicate.
> $$  \forall X\; \forall\phi(x,y) \;\Big((\forall x\in X\; \exists ! y: \phi(x,y))\Rightarrow \exists Y: \forall y\; \big((\exists x\in X: \phi(x,y))\Rightarrow y\in Y\big)\Big).  $$

###### The axiom of choice

>[!axiom]+ Choice

