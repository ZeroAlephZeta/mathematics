---
aliases:
  - group
  - Groups
  - groups
context:
  - "[[Abstract algebra]]"
  - "[[Algebra/Abstract algebra/Group theory]]"
tags:
  - algebra
  - abstract-algebra
  - group-theory
---
## Definitions

>[!definition]+ Group
> A *group* $(G,*)$ is a [[monoid]] with both-sided inverses, i.e. a set $G$ with a binary operation $(*):G\times G\to G$ on it such that
>- **Associativity.** For all $a,b,c \in G$, $a*(b*c)=(a*b)*c$.
>- **Identity.** There is $e\in G$ such that for all $a\in G$, $e=a*e = e*a$.
>- **Inverse.** For all $a\in G$, there is $b\in G$ such that $ab=ba=e$.

>[!remark]- Notation
> The identity (which we shall presently show unique) of a group $G$ is often denoted $e_{G}$.
> Inverses shall be denoted by the inverse notation, i.e. the inverse of $g$ being $g^{-1}$ (which also we shall presently show unique).
> We will always omit the symbol for the group operation $(*)$ and go with the conventional concatenation notation (i.e. $ab$ instead of $a*b$) unless it is at the risk of ambiguity. As a result we usually refer to a group just by the underlying set when the operation is clear from context.
> Also, due to associativity, we will omit the use of parentheses in expressions whenever possible.

>[!proposition]+ Uniqueness
>1. The identity element in a group is unique.
>2. The inverse of each element of a group is unique.

^cb0bbb

>[!proof]-
>1. The identity of a [[Monoid#^b5cb6f|monoid]] is unique.
>2. Suppose for some $a\in G$, there is $b,b'\in G$ such that $$  e = ab=ba=ab'=b'a.  $$
>   Then notice that $$  b = be = bab' = eb'=b'.  $$ <p align="Right">$\blacksquare$</p>

>[!remark]+ Both-sidedness of identities and inverses
> We only used the fact that $e$ is a left-identity, $e'$ is a right-identity. In the latter part we only used that $b$ is a left-inverse of $a$ and $b'$ is a right-inverse.
> In fact, this proof shows that if an operation admits both left and right identities, then it can only have a unique both-sided identity, and one-sided inverses guarantee both-sided inverses:
> >[!claim]+ 
> > If in a [[monoid]] $(G,*)$ for every $a\in G$ there is $b\in G$ such that $ba=e$ then $ab=e$ as well. Similarly if for all $a\in G$, there is $b\in G$ such that $ab=e$ then $ba=e$ as well.
> 
> >[!proof]-
> > In the first case, suppose $cb=ba=e$, then $$  ab= cbab = c(ba)b = ceb = e.  $$
> > In the latter case if $ab=bc=e$ then $$  ba = babc = b(ab)c = bec = e.  $$ <p align="Right">$\blacksquare$</p>
> 
> Also similarly, the existence of one-sided (say left-sided) identity and inverses guarantees the existence of both-sided inverses or identities.

>[!proposition]+ Basic properties
>1. Cancellation holds in groups. For $a,b,c\in G$, $ac=bc \Rightarrow a=b$ and $ca=cb \Rightarrow a=b$.
>2. For $a,b\in G$, $(ab)^{-1}=b ^{-1}a^{-1}$.

>[!proof]-
>1. This follows trivially from the existence of both-sided inverses. For $a,b\in G$, $$  \begin{align} ac = bc \Rightarrow ac c^{-1} = bcc^{-1} \Rightarrow ae=be\Rightarrow a=b,\\ ca = cb \Rightarrow c^{-1}ca = c^{-1} c b\Rightarrow ea = eb \Rightarrow a=b. \end{align}  $$
>2. We see that for $a,b\in G$, $$  (ab)(b^{-1}a^{-1}) = a(b b^{-1})a^{-1} = aea^{-1}=aa^{-1}=e.  $$
>   Since inverses are unique, we see that necessarily $(ab)^{-1} = a^{-1} b ^{-1}$. <p align="Right">$\blacksquare$</p>

## Groups and categories

A [[Monoid#Monoid and categories|monoid]] can be seen as a category, and so can be a group. For every group $G$, we can define a monoid category $\mathcal{G}$ (category with a single object) such that $\mathrm{Mor}_{\mathcal{G}}=G$ under composition. Here note that $G=\mathrm{Aut}_{\mathcal{G}}(*)$ (letting $*$ be that only object in $\mathcal{G}$).
Similar to monoid categories, a group homomorphism $\varphi:G\to H$ can be seen as a functor $\varphi:\mathcal{G}\to \mathcal{H}$ with corresponding group categories.

### Group action

The left-action of a group $G$ on an object $X$ of a category $\mathsf{C}$ can be seen as a functor $F:\mathcal{G}\to \mathsf{C}$ such that $X$ is the image of the object in the group category $\mathcal{G}$ corresponding to $G$. If $\mathsf{C}=\mathsf{Set}$ then we have the conventional group action on a set. If $\mathsf{C}=\mathsf{Vect}_{K}$ for some field $K$ then this action is a representation of the group. In all cases, we see that the functor induces a group homomorphism $$  \varphi:G\to \mathrm{Aut}_{\mathsf{C}}(X).  $$
Similarly, a right-action of $G$ can be seen as a contravariant functor from $\mathcal{G}$, i.e. a functor from $\mathcal{G}^{\mathrm{op}}$.

### Groupoids

This is a certain categorical generalisation of groups. Groups can be seen as categories with one object where every map is an isomorphism. Extending this, we have the following:

>[!definition]+ Groupoid
> A *groupoid* $\mathcal{G}$ is a category where every morphism is an isomorphism.

Evidently, *a group is a groupoid with a single object.* 

## Examples

###### Trivial group

>[!proposition]- Trivial group
> There is a unique group (upto isomorphism) with only one element, the identity, denoted $\left\{ e \right\}$, $0$ or $1$, and called the *trivial group*.

^b045bf

>[!proof]-
> Since every group has an identity, the singleton $\left\{ e \right\}$, if it forms a group, has to have the identity $e$ itself, and any binary operation has the unique data $e*e=e$, hence we have closure, associativity, the identity $e$, and the inverse of $e$ being $e$ itself. Therefore the singleton $\left\{ e \right\}$ is a group. Since any binary operation on $\left\{ e \right\}$ has only one data $(e,e)\mapsto e$, necessarily the singleton group is unique upto isomorphism (relabling). <p align="Right">$\blacksquare$</p>

#### Functions to a group

>[!proposition]+ Functions to group
> For a group $G$ and a set $S$, the set of functions $G^{S}$ is a group under the following operation: for $f,g:S\to G$, we define $fg:S\to G$ by $fg(s)=f(s)g(s)$ for all $s\in S$.

>[!proof]-
> This is a well-defined binary operattion on $G^{S}$, since $fg: S\to G$ is a well-defined function.
>1. The operation is associative, because for any $f,g,h\in G^{S}$, $$  (fg)h(s) = (fg(s))h(s) = (f(s)g(s))h(s) = f(s)(g(s)h(s))= f(s)(gh(s)) = f(gh)(s).  $$
>2. The constant function $e\coloneqq (s\mapsto e_{G})\in G^{S}$ is the identity, since for any $f\in G^{S}$ and $s\in S$, $$  fe(s)= f(s)e(s) = f(s)e_{G} = f(s)\quad \text{and}\quad ef(s) = e(s)f(s) = e_{G}f(s) = f(s).  $$
>3. Every function $f\in G^{S}$ has an inverse $\bar{f}\in G^{S}$ given by $\bar{f}(s)\coloneqq f(s)^{-1}$ for all $s\in S$. Then for any $f\in G^{S}$ and $s\in S$ we see that $$  f\bar{f}(s) = f(s) \bar{f}(s) = f(s)f(s)^{-1} = e_{G} = f(s)^{-1}f(s) = \bar{f}(s)f(s) = \bar{f}f(s).  $$
>
> Therefore $G^{S}$ is a groups under the operation defined. <p align="Right">$\blacksquare$</p>

This operation defined on $G^{S}$ is said to be the operation *induced* on it from $G$.

>[!proposition]+ Homomorphisms to Abelian groups
> Given a group $K$, the set $\mathrm{Hom} _{\mathsf {Grp}} (G,K)$ of all [[Group homomorphism|homomorphisms]] $G\to K$ is an [[Abelian group]] under the induced operation, for every group $G$, if and only if $K$ is Abelian.
> $$  \forall K\in \mathsf{Grp},\; \Big[(\forall G\in \mathsf{Grp},\;\mathrm{Hom}_{\mathsf{Grp}}(G,K)\in \mathsf{Ab}) \iff K\in \mathsf{Ab}\Big].  $$

>[!proof]-
> ($\quad\Longrightarrow\quad$) Suppose the given condition holds, i.e. $\mathrm{Hom}_{\mathsf{Grp}}(\mathbb{Z},K)$ is a group. Let $x,y\in K$, and define homomorphisms $\varphi,\psi:\mathbb{Z}\to K$ by $\varphi(1)=x$ and $\psi(1)=y$. Then since $\varphi \psi:\mathbb{Z}\to K$ is also a homomorphism, we see that $$  \begin{align}
xy &  = x ^{-1} x^{2}y^{2} y^{-1} = x ^{-1} \varphi(2)\psi(2)y ^{-1} = x ^{-1} \varphi \psi(2) y^{-1} = x ^{-1} \varphi \psi(1)^{2}y^{-1}\\ &  = x ^{-1} (\varphi(1)\psi(1))^{2}y^{-1} = x ^{-1} (xy)^{2}y^{-1} = x ^{-1} xyxy y^{-1} = yx. 
\end{align}  $$
> Therefore $xy=yx$ for all $x,y\in K$, i.e. $K$ is Abelian.
> 
> ($\quad\Longleftarrow\quad$) Suppose $K$ is Abelian and let $G$ be a group. Then for homomorphisms $\varphi,\psi:G\to K$, the resultant $\varphi \psi$ is also a homomorphism, since for all $g,h\in G$, $$  \varphi \psi(gh) = \varphi(gh)\psi(gh) = \varphi(g)\varphi(h)\psi(g)\psi(h) = \varphi(g)\psi(g)\varphi(h)\psi(h) = \varphi \psi(g)\varphi \psi(h).  $$
> Moreover $\varphi \psi=\psi\varphi$ since for any $g\in  G$, $$\varphi \psi(g)=\varphi (g)\psi(g) =\psi(g) \varphi (g)= \psi \varphi (g).$$
> Moreover, the constant function $e\coloneqq(g\mapsto e_{K})$ is a homomorphism, so $\mathrm{Hom}_{\mathsf{Grp}}(G,K)$ has an identity $e$ under this operation. And for any homomorphism $\varphi:G\to K$, there is $\bar{\varphi}:G\to K$ as well defined by $\bar{\varphi}(g)\coloneqq \varphi(g)^{-1}$ for all $g\in G$. This is a homomorphism since $K$ is Abelian: $$  \forall g,h\in G, \quad \bar{\varphi}(gh) = \varphi(gh)^{-1} = \varphi(h)^{-1}\varphi(g)^{-1} \overset{ ! }{ = } \varphi(g)^{-1}\varphi(h)^{-1} = \bar{\varphi}(g)\bar{\varphi}(h).  $$
> Therefore $\mathrm{Hom}_{\mathsf{Grp}}(G,K)$ is an Abelian group. <p align="Right">$\blacksquare$</p>

This shows that in the category of [[Abelian group|Abelian groups]], all $\mathrm{Hom}$-sets are abelian groups themselves.

#### Cyclic groups

[[Generator (Group)]] 

#### Automorphism groups

For any category $\mathsf{C}$ and any object $X\in \mathsf{C}$, there is a group $\mathrm{Aut}_{\mathsf{C}}(X)$, the group of all isomorphisms $X\to X$, i.e. automorphisms of $X$.

##### Symmetric groups

In the simplest case, we can take the category $\mathsf{Set}$ and take cardinalities, i.e. in finite case sets of the form $\mathbb{N}_{n}\coloneqq\left\{ 1,\dots,n \right\}$. There we define the symmetric group to be $$  S_{n}\coloneqq \mathrm{Aut}_{\mathsf{Set}}(\mathbb{N}_{n}),\quad \forall n\in \mathbb{N}.  $$
In general, in the category $\mathsf{Set}$, the automorphism group of any set $X$ is also denoted $\mathrm{Sym}(X)$, as in, the group of *symmetries* of $X$. If $X$ is finite, $\mathrm{Sym}(X)\cong S_{n}$ where $n=\lvert X \rvert$. In general $$\mathrm{Sym}(X)\cong S_{\kappa}\quad \text{where}\quad \kappa=\lvert X \rvert. $$
#### Dihedral groups

Another common class of groups are the dihedral groups $D_{2n}$, which are the groups of symmetries of regular polygons. They always have order $2n$ for the symmetries of a regular $n$-gon. The general presentation is: $$  D_{2n}\coloneqq \langle r,s \mid r^{n}=s ^{2}=e, rs=sr ^{-1} \rangle.   $$
