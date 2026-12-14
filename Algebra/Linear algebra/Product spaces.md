---
context:
  - "[[Linear algebra]]"
tags:
  - algebra
  - linear-algebra
---

>[!definition]+ Product space
> Given a family $\left\{ V_{i}: i\in I \right\}$ of vector spaces over $\mathbb{F}$, the *product space* $\prod_{i\in I}V_{i}$ is defined on the [[Cartesian product]], with addition and scalar multiplication defined component-wise: $$  \forall f,g\in \prod_{i\in I}V_{i},\lambda\in \mathbb{F}, \quad (f+g)(i) \coloneqq f(i)+g(i)\in V_{i}\text{ and } (\lambda f)(i)\coloneqq \lambda f(i)\in V_{i},    $$
> along with canonical projection maps $\pi_{j}:\prod V_{i}\to V_{j}$ defined by $\pi_{i}(f)\coloneqq f(i)$.

>[!proposition]+ Existence and universality of product
>1. Under the operations defined, $\prod V_{i}$ is a vector space over $\mathbb{F}$ for any family $\left\{ V_{i} \right\}$ of vector spaces over $\mathbb{F}$ and each projection map $\pi_{i}$ is epic.
>2. Moreover, for any family of maps $\left\{ T_{i}:W\to V_{i} \mid i\in I \right\}$, there is a unique map $\tau:W\to \prod V_{i}$ such that $T_{i}=\pi_{i}\circ\tau$ for all $i\in I$.

>[!proof]-
> We show that the product is indeed a vector space over the same field.
> >[!proof]-
> > Closure under addition and multiplication is immediately seen in the definition. Commutativity and associativitiy also follows directly from the definition and and the fact that the underlying product group underlies it. Similarly we see that the axioms regarding scalar multiplication hold as well. Also, the zero vector is the zero function $\mathbf{0}$ such that $\mathbf{0}(i)=0\in V_{i}$ for all $i\in I$, and for any $f\in \prod_{i\in I} V_{i}$, $(-f)(i)=-f(i)\in V_{i}$. Therefore the product is indeed a vector space over the same field $\mathbb{F}$.
> 
> For each $v\in V$, there is $f\in \prod V_{i}$ such that $f(i)=v$ and $f(j)=0$ for all $j\ne i$. And we see that $\pi_{i}(f)=v$. Therefore each projection map $\pi_{i}:\prod V_{i}\twoheadrightarrow V_{i}$ is indeed surjective [[Linear maps#^551b2b|hence]] epic.
> >[!claim]+
> > For any family of maps $\left\{ T_{i}:W\to V_{i} \mid i\in I \right\}$, there is a unique map $\tau:W\to \prod V_{i}$ such that $T_{i}=\pi_{i}\circ\tau$ for all $i\in I$. The map is given by $\tau(w)\in \prod V_{i}$ with $\tau_{w}(i)\coloneqq T_{i}(w)$.
> 
> >[!proof]
> > We define this map $\tau:W\to \prod V_{i}$ as follows: for each $w\in W$, define $\tau_{w}\in \prod V_{i}$ given by $\tau_{w}(i)=T_{i}(w)$ for each $i\in I$. This is linear since $$  \tau_{w+\lambda v}(i) = T_{i}(w+\lambda v) = T_{i}(w) + \lambda T_{i}(v) = \tau_{w}(i) + \lambda \tau_{v}(i)\quad  \forall i\in I,  $$
> > so $\tau(w+\lambda v) = \tau(w) + \lambda \tau(v)$. Moreover, $$  (\pi_{i}\circ \tau)w = \pi_{i}(\tau(w)) = \tau_{w}(i) = T_{i}(w) \quad \forall w\in W,  $$
> > so $\pi_{i}\circ\tau =T_{i}$ for all $i\in I$.
> > 
> > Now suppse there are two maps $\tau,\sigma$ such that $\pi_{i}\circ\tau=T_{i}=\pi_{i}\circ\sigma$. Then $$  \forall w\in W, i\in I,\; \tau_{w}(i) = T_{i}(w)= \sigma_{w}(i) \quad \Rightarrow \quad  \tau(w)=\sigma(w)\quad \Rightarrow \quad   \tau=\sigma . $$
> > Therefore indeed the map $\tau:W\to \prod V_{i}$ is unique. <p align="Right">$\blacksquare$</p>
> 
> This shows the existence and universal mapping property of product spaces. <p align="Right">$\blacksquare$</p>

#### Finite dimensional vector spaces

>[!proposition]+ Dimension of product
> Given a collection $\{ V_{1},\dots,V_{n} \}$ of finite dimensional vector spaces, the dimension of the product space is the sum of the individual dimensions, i.e. $$  \mathrm{dim}(V_{1}\times \dots \times V_{n}) = \mathrm{dim}(V_{1})+\dots +\mathrm{dim}(V_{n}).  $$

>[!proof]-
