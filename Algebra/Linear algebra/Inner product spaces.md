---
context:
  - "[[Linear algebra]]"
tags:
  - algebra
  - linear-algebra
  - metric-spaces
---

>[!definition]+ Inner product
> Given a vector space $V$ over certain feasible field $\mathbb{F}$, an *inner product* on $V$ is a function $\langle \cdot,\cdot \rangle:V\times V\to \mathbb{F}$ such that the following hold:
> 1. **Linearity.** For all $u,v,w\in V$ and $\alpha\in \mathbb{F}$, $\langle u+\alpha v,w \rangle=\langle u,w \rangle+\alpha\langle v,w \rangle$.
> 2. **Conjugate symmetry.** For all $u,v\in V$, $\langle v,u \rangle= \overline{\langle u,v \rangle}$.
> 3. **Positivity.** For all $v\in V$, $\langle v,v \rangle\geq 0$.
> 4. **Definiteness.** For all $v\in V$, if $\langle v,v \rangle=0$ then $v=0$.

^578e1a

>[!remark]- Feasible fields
> Primarily, we take $\mathbb{F}=\mathbb{C}$ or $\mathbb{F}=\mathbb{R}$. Any field that we choose has to have a "familiar" notion of conjugates, and has to contain an additively ordered subfield.

>[!definition]+ Inner product space
> An *inner product space* $(V,\langle \cdot,\cdot \rangle)$ is a vector space $V$ with an inner product $\langle \cdot,\cdot \rangle$ defined on it.

>[!proposition]+ Basic properties

