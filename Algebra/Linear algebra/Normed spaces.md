---
context:
  - "[[Linear algebra]]"
tags:
  - algebra
  - linear-algebra
  - metric-spaces
---

>[!definition]+ Norm
> A *norm* $\lVert \cdot \rVert$ on a vector space $V$ over $\mathbb{R}$ or $\mathbb{C}$ is a map $\lVert \cdot \rVert:V\to \mathbb{R}$ satisfying the following conditions:
> 1. **Positivity.** For $v\in V$, $\lVert v \rVert\geq 0$.
> 2. **Definiteness.** For $v\in V$, $\lVert v \rVert=0$ if and only if $v=0$.
> 3. **Triangle inequality.** For $u,v\in V$, $\lVert u+v \rVert\leq \lVert u \rVert+\lVert v \rVert$.
> 4. **Homogeneity.** For all $v\in V$ and $\alpha\in \mathbb{C}$, $\lVert \alpha v \rVert=\lvert \alpha \rvert\lVert v \rVert$.

^736325

>[!definition]+ Normed space
> A *normed space* $(V,\lVert \cdot \rVert)$ is a vector space $V$ with a norm $\lVert \cdot \rVert$ defined on it.

