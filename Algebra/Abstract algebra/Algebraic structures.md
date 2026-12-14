---
context:
  - "[[Abstract algebra]]"
tags:
  - algebra
  - abstract-algebra
---

# Fundamental structures
## Monoid
A *[[monoid]]* $(M,*)$ is a set with a binary operation defined on it following some axioms:
1. **Associativity.** $\forall x,y,z \in M, (x*y)*z = x*(y*z)$.
2. **Identity.** $\exists e \in M : \forall x \in M, \ e*x=x*e=x.$ 

## Group

A *[[group]]* is a pair $(G,*)$ of a set $G$ and a binary operation $*$ defined on it following some axioms:
1. **Associativity.** $\forall x,y,z \in G, (x*y)*z = x*(y*z)$.
2. **Identity.** $\exists e \in G : \forall x \in G, \ e*x=x*e=x.$ 
3. **Inverse.** $\forall x \in G, \exists x^{-1} \in G : xx^{-1} = x^{-1}x = e$.

### Abelian group
A [[#Group|group]] with commutativity over all elements is called an *Abelian group*, i.e. $\forall x,y \in G, \ x*y =y*x$. 

## Ring

A *[[ring]]* $(R, + , *)$ is a set $R$ with binary operations $+$ and $*$ defined on it, following some axioms:
1. $(R,+)$ is an [[#Abelian group|Abelian group]] with identity $0$.
2. The operation $(*)$ is associative.
3. **Distribution.** $\forall x,y,z \in R, \ x*(y+z)=(x*y)+(x*z)$ and $(x+y)*z = (x*z)+(y*z)$.

### Commutative ring

A [[#Ring|ring]] with commutative multiplication ($*$) is called a *Commutative ring*. 

### Unital ring

A [[#Ring|ring]] with a multiplicative identity ($1$) is called a *Unital ring*.

#### Commutative ring with identity

A [[#Commutative ring|commutative]] [[#Unital ring|unital]] ring is usually called a *Commutative ring with identity*.

#### Division ring

A [[#Unital ring|unital ring]] $(R,+,*)$ where every $r\in R$ has an inverse $r^{-1}\in R$ such that $r*r^{-1}=r^{-1}*r=1$ is called a division ring.

## Field

A *field* $(\mathbb{F}, + , *)$ is a set $R$ with binary operations $+$ and $*$ defined on it, following some axioms:
1. $(\mathbb{F}, +)$ is an [[#Abelian group|Abelian group]] with additive identity $0$.
2. $(\mathbb{F} \setminus \{0\},*)$ is an [[#Abelian group|Abelian group]] with multiplicative identity $1$. 
3. **Triviality.** $0 \neq 1$.
4. **Distribution.** $\forall x,y,z \in \mathbb{F}, \ x*(y+z)=(x*y)+(x*z)$ and $(x+y)*z = (x*z)+(y*z)$.

# Derived structures

### Module

A *module* $M$ is the action of a [[#Ring|ring]] $R$ on an [[#Abelian group|Abelian group]] $M$, i.e. there is a *scalar multiplication* $\mu:R\times M\to M$ defined on $M$ that respects the group structure of $M$. A module could be a *left module* or a *right module*.
1. For all $r\in R$ and $x,y\in M$, $\mu(r,x+y)=\mu(r,x)+\mu(r,y)$.
2. For all $r,s\in R$ and $x\in M$,
	1. if $M$ is a left module, then $\mu(r,\mu(s,x))=\mu(rs,x)$;
	2. if $M$ is a right module, then $\mu(r,\mu(s,x))=\mu(sr,x)$.

A more common notation for modules is writing $rx$ or $xr$ in place of $\mu(r,x)$ if $M$ is a left or right module respectively. This gives the notational advantage of $r(sx)=(rs)x$ for a left module and $(xs)r=x(sr)$ for a right module.

#### Vector space

A vector space is a [[#Module|module]] over a [[#Field|field]]. Alternatively, a *[[vector space]]* $V$ over a [[#Field|field]] $\mathbb{F}$ is the action of $\mathbb{F}$ on an [[#Abelian group]] $(V,+)$. In particular, the vector space is an abelian group with *scalar multiplication* $(\cdot):\mathbb{F}\times V\to V$ respecting the abelian and field structures of $\mathbb{F}$ and $V$.

### Algebra

An *algebra* is a [[#Module|module]] with a bilinear (distributive) product. In particular, an algebra $A$ over a [[#Ring|ring]] $R$ with a product $(*):A\times A\to A$ satisfies the following:
1. $A$ is a module over $R$.
2. For all $x,y,z\in A$, $$  x*(y+z) = (x*y)+(x*z)\quad \text{and}\quad (x+y)*z = (x*z)+(y*z).  $$
3. For all $r,s\in R$ and $x,y\in A$, $$  (r x)*(sy) = (rs)(x*y).  $$

#### Associative algebra

An [[#Algebra|algebra]] with an associative product $(*):A\times A\to A$ is called an *associative algebra*. Associative algebras can be seen as the action of a [[#ring]] on a [[#ring]].

#### Commutative algebra

An [[#Algebra|algebra]] with an commutative product $(*):A\times A\to A$ is called an *commutative algebra*.
