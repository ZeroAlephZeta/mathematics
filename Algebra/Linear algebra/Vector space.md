---
context:
  - "[[Linear algebra]]"
wiki:
  - "[nLab](https://ncatlab.org/nlab/show/vector+space)"
  - "[Wikipedia](https://en.wikipedia.org/wiki/Vector_space)"
tags:
  - algebra
  - linear-algebra
---

> [!definition]- Vector space
> Given a [[Algebraic structures#Field|field]] $\mathbb{F}$, a *vector space* $V$ on $\mathbb{F}$ is an [[Algebraic structures#Abelian group|abelian group]] $(V,+)$ with scalar multiplication $(\cdot):\mathbb{F}\times V\to V$, i.e. a set $V$ of *vectors*, along with a vector addition $(+):V\times V\to V$ and scalar multiplication $(\cdot):\mathbb{F}\times V\to V$ defined on it, satisfying the following properties:
>
>1. $\forall u,v\in V,\quad (u+v)\in V$,
>2. $\forall v\in V\land\lambda\in\mathbb{F},\quad \lambda v\in V$,
 >3. $\forall u,v\in V,\quad u+v=v+u$,
>4. $\forall u,v,w\in V,\quad u+(v+w)=(u+v)+w$,
>5. $\forall \lambda,\mu \in \mathbb{F}\land v\in V,\quad\lambda(\mu v)=(\lambda \mu)v$,
>6.  $\forall u,v\in V\land\lambda\in\mathbb{F},\quad \lambda (u+v)=\lambda u+\lambda v$,
>7. $\forall \lambda,\mu \in \mathbb{F}\land v\in V,\quad(\lambda+ \mu)v=\lambda v+\mu v$,
>8. If $1\in\mathbb{F}$ is the multiplicative identity, then $\forall v\in V,\quad 1v=v$.
>9. $\exists 0\in V:\forall v\in V,\ 0+v=v$.
>10. $\forall v\in V,\ \exists u \in V:u+v=0$. This *additive inverse* is usually denoted $-v$.

For notational simplicity we write $u+(-v)$ as $u-v$.
This gives rise to a number of simple yet useful propositions:

>[!proposition]+ Properties
> 1. The additive identity of a vector space is unique.
> 2. Additive inverse of every vector is unique.
> 3. $0\cdot v=0\in V$ for all $v\in V$.
> 4. $\lambda \cdot 0=0\in V$ for all $\lambda \in \mathbb{F}$.
> 5. $(-1)\cdot v=(-v)$ for all $v\in V$.

After these have been checked, we arrive at the concepts of subspaces.

###### Examples
1. $\mathbb{F}^n:=\{ (x_{1},\dots,x_{n})\ |\ x_{1},\dots,x_{n}\in \mathbb{F} \}$ is a vector space defined over $\mathbb{F}$ with natural component-wise addition and scalar multiplication defined on it.
2. For any non-empty set $S$, $\mathbb{F}^S$ is a vector space with addition and scalar multiplication paralleling the image-wise addition and multiplication already defined on $\mathbb{F}$. $\mathbb{F}^\mathbb{F}$ is a special example of this.
3. The *polynomials* over $\mathbb{F}$ is also a subspace of $\mathbb{F}^\mathbb{F}$, defined as $$\mathscr{P}(\mathbb{F}):=\{ p\in \mathbb{F}^\mathbb{F}\mid  \forall z\in \mathbb{F},\ p(z)=a_{0}+a_{1}z+\dots+a_{n}z^{n}\ \text{for some} a_{0},\dots,a_{n}\in \mathbb{F} \ \}.$$
4. Similar to the space of general polynomials is the set $\mathscr{P}_{m}(\mathbb{F})$ of polynomials of degree at most $m$, and even the set of monic polynomials with degree $m$, etc. are all subspaces of $\mathbb{F}^\mathbb{F}$.