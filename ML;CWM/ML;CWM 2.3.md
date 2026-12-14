---
aliases:
  - Products of Categories
---
### Problem 1

Show that the product of categories includes the following know special cases: The product of monoids (categories with one object), of groups, of sets (discrete categories).

##### Solution

Consider two monoids $\mathcal{M}$ and $\mathcal{M}'$. Then their product category also has a single object, and an arrow in $\mathcal{M}\times \mathcal{M}'$ is a pair of arrows one from each monoid, and the identity arrow in $\mathcal{M}\times \mathcal{M}'$ is the pair $(\mathrm{id}_{1},\mathrm{id}_{2})$. So the product of the categories agrees with the product monoid.
Similarly for groups, we have that the product of the underlying monoids agree with the product of the categories $\mathcal{G}$ and $\mathcal{G}'$, and the inverse of any arrow $(g,h)$ in $\mathcal{G}\times \mathcal{G}'$ is the arrow $(g^{-1},h^{-1})$.
For two sets $\mathcal{A}$ and $\mathcal{B}$ regarded as discrete categories, the product $\mathcal{A}\times \mathcal{B}$ consists of pairs of objects $(a,b)$ where $a\in \mathcal{A}$ and $b\in \mathcal{B}$, and this is also a discrete category since any arrow is of the form $(\mathrm{id}_{a},\mathrm{id}_{b})$, hence is the identity arrow of the object $(a,b)$. Therefore the product category agrees with the Cartesian product of the sets.

---

### Problem 2

Show that the product of two preorders is a preorder.

##### Solution

Consider two preorders $P$ and $Q$, and the product $P\times Q$ of the two categories. The objects are of the form $(p,q)$ with $p\in P$ and $q\in Q$, and any arrow is of the form $(a,b):(p_{1},q_{1})\to(p_{2},q_{2})$ where $a:p_{1}\to p_{2}$ and $b:q_{1}\to q_{2}$, i.e. $p_{1}\leq p_{2}$ and $q_{1}\leq q_{2}$. We also have identity arrows from the underlying sets (discrete categories), and between any two objects there is at most one arrow. Therefore $P\times Q$ is also a preorder.

---

### Problem 3

If $\left\{ C_{i} \mid i\in I \right\}$ is a family of categories indexed by a sets I, describe the product $C= \prod_{i}C_{i}$, its projections $P_{i}:C\to C_{i}$, and establish the universal property of these projections.

##### Solution

The product category consists of functions $f:I\to \bigcup_{i}\mathrm{Obj}(C_{i})$ such that $f(i)\in C_{i}$, as objects. The arrows also functions $\varphi: I\to \bigcup_{i}\mathrm{Mor}(C_{i})$ such that if $\varphi: f\to g$ then $\varphi(i): f(i)\to g(i)$ is an arrow in $C_{i}$. The identity arrows (say at an object $x$) are of the form $\mathrm{id}_{x}$ with $\mathrm{id}_{x}(i)=\mathrm{id}_{x(i)}$. The projections are functors $P_{i}:C\to C_{i}$ such that for any object $f\in C$, $P_{i}(f)=f(i)$ holds and for any arrow $\varphi: f\to g$ in $C$, $P_{i}(\varphi)=\varphi(i)$ as well. These are indeed functors, since $$P_{i}(\mathrm{id}_{f})=\mathrm{id}_{f}(i)=\mathrm{id}_{f(i)},$$
and for arrows $\varphi:f\to g$ and $\psi: g\to h$, we have $$  P_{i}(\psi\varphi) = \psi\varphi(i)=\psi(i)\circ \varphi(i)=P_{i}(\psi)\circ P_{i}(\varphi).  $$

Moreover, if we have a family of functors $\left\{ F_{i}:  D\to C_{i} \right\}$, then we can form the functor $F$ such that for all $i\in I$, $F_{i}= P_{i}\circ F$. This functor $F: D\to \prod C_{i}$ is given by $$  F(d)\coloneqq (f: i\mapsto F_{i}(d))\quad \text{and}\quad F(p: d\to d')\coloneqq (\varphi: i \mapsto F_{i}(p)).  $$
Indeed $F$ is the unique functor to satisfy $F_{i}=P_{i}\circ F$ since any such functor would satisfy the above equation as well.

---

### Problem 4

Describe the opposite of the category $\mathbf{Matr}_{K}$.

##### Solution

The opposite category $\mathbf{Matr}_{K}^{\mathrm{op}}$ has transposes of matrices in $\mathbf{Matr}_{K}$ as its arrows. This indeed defines a category since for appropriate matrices $A$ and $B$, we have $(AB)^{\mathrm{T}}=B^{\mathrm{T}}A^{\mathrm{T}}$. Also, the transpose of an identity matrix is the same identity matrix.

In practice, this gives us a category with the same objects, finite ordinals in $\omega$ and arrows $m\to n$ being $m\times n$ matrices, composed by multiplying in the reverse order.

---

### Problem 5

Show that the ring of continuous real valued function on a topological space is the object function of a contravariant functor on $\mathbf{Top}$ to $\mathbf{Rng}$.

##### Solution

We define the functor $\mathcal{C}: \mathbf{Top}\to \mathbf{Rng}$ by $$  \mathcal{C}(X)\coloneqq \left\{ f:X\to \mathbb{R}\text{ continuous} \right\} = \mathrm{Hom}_{\mathbf{Top}}(X,\mathbb{R}),  $$
and notice that $\mathcal{C}$ is representable by $\mathrm{Hom}_{\mathbf{Top}}(-,\mathbb{R})$. Therefore, it is a contravariant functor, such that for any $f: X\to Y$ in $\mathbf{Top}$, we have $\mathcal{C}(f)=f^{*}$ such that $f^{*}(y: Y\to \mathbb{R})\coloneqq y\circ f:X\to \mathbb{R}$.

---