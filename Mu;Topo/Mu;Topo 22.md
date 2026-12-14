---
aliases:
  - Section 22
  - The Quotient Topology
---
### Problem 1

Check the details of example 3.

---

### Problem 2

1. Let $p:X\to Y$ be continuous. If there is a continuous $f:Y\to X$ such that $p\circ f=\mathrm{id}_{Y}$ then show that $p$ is a quotient map.
2. For $A\subseteq X$, a *retraction* of $X$ onto $A$ is a continuous map $r:X\to A$ such that $r|_{A}=\mathrm{id}_{A}$. Show that a retraction is a quotient map.

##### Solution

1. Clearly, $p$ is surjective since it [[Function#^b70d5d|has a right-inverse]]. Also for $V\subseteq Y$, if $p ^{-1}[V]$ is open in $X$ then since $f$ is continuous, $$  f^{-1}[p ^{-1}[V]]=\mathrm{id}_{Y}^{-1}[V]=V  $$
is open in $Y$, hence $p$ is a quotient map.

2. Clearly, $r$ is surjective since $r[A]=A$. Also the canonical injection $j:A\to X$ given by $j:a\mapsto a$ is continuous and $r\circ j=\mathrm{id}_{A}$. Therefore the retraction $r$ is a quotient map.

---

### Problem 3

Let $\pi_{1}:\mathbb{R}\times \mathbb{R}\to \mathbb{R}$ be the projection onto the first coordinate. And define the subspace $$  A:=\{ (x,y)\in \mathbb{R}\times \mathbb{R}\,|\, x\ge 0\text{ or }y=0 \}.  $$
And let $q:=\pi_{1}|_{A}$. Show that $q$ is a quotient map that is neither open nor closed.

##### Solution

Firstly notice that $q$ is continuous since it is a restriction of a continuous map to a subspace. Now we decompose $q$ as $\eta\circ r$ where $r:A\to X:=\mathbb{R}\times \{ 0 \}$ is the retraction given by $r:(x,y)\mapsto(x,0)$, and $\eta$ is the homeomorphism $\eta:(x,0)\mapsto x$. 
Also it is easy to show that $r$ is continuous hence a retraction since for any open $V\times \{ 0 \}\subseteq X$, we have $r^{-1}[V\times \{ 0 \}]=(V_{+}\times \mathbb{R})\cup (V_{-}\times \{ 0 \})$ open in $A$, where $$  V_{+}:=V\cap [0,\infty) \quad\text{and}\quad V_{-}:=V\cap \mathbb{R}^{-}.  $$
Therefore $r$ is a continuous surjection fixing $X$, hence a quotient map and therefore so is $q=\eta\circ r$.

---

### Problem 4

1. Define an equivalence $(\sim)\subseteq \mathbb{R}^{2}\times \mathbb{R}^{2}$ by $$  (x_{1},y_{2})\sim(x_{2},y_{2})\iff x_{1}+y_{1}^{2}=x_{2}+y_{2}^{2}  $$
	 and let $\mathbb{R}^{2}/\sim$ be the corresponding quotient space. Is it homeomorphic to some familiar space?
2. Repeat the same for the equivalence given by $x_{1}^{2}+y_{1}^{2}=x_{2}^{2}+y_{2}^{2}$ instead.

##### Solution

1. It is easy to notice that the equivalence classes are left-parabolas of the form $x+y^{2}=k$ for any $k\in \mathbb{R}$, since over $\mathbb{R}^{2}$, $x+y^{2}$ is surjective onto $\mathbb{R}$. Therefore 
	$$  X/\!\!\sim \,= \{ P_{r}:r\in \mathbb{R} \} \quad\text{with}\quad P_{r}:=\{ (x,y)\in \mathbb{R}^{2}:x+y^{2}=r \}.  $$
It is easy to see that the quotient space is homeomorphic to $\mathbb{R}$, but for the sake of rigour we define $q:\mathbb{R}^{2}\to \mathbb{R}$ given by $q(x,y)=x+y^{2}$. It easy to see that $q$ is a quotient map, and induces the map $\varphi:P_{r}\mapsto r$ upon decomposition, which is a homeomorphism and therefore $\mathbb{R}^{2}/\sim$ is homeomorphic to $\mathbb{R}$.

2. With complete similarity to the previous part, $\mathbb{R}^{2}/\sim$ here is homeomorphic to $[0,\infty)$.

---

### Problem 5

Let $p:X\to Y$ be an open map and $A$ be open in $X$. Then show that $q:A\to p[A]$ given by $q=p|_{A}$ is also open.

##### Solution

Firstly, $p[A]$ is open in $Y$. If $U$ is open in $A$, then clearly $U$ is also open in $X$, and therefore $q[U]=p[U]$ is open in $Y$ and also contained in $p[A]$, therefore open in $p[A]$. So $q$ is also an open map.

---

### Problem 6

Let $\mathbb{R}_{K}$ be the real line in $K$-topology. Let $Y$ be the quotient space obtained by identifying the entire $K$ set as a point. Let $p:\mathbb{R}_{K}\to Y$ be the quotient map.
1. Show that the quotient space $Y$ satisfies $\mathbf{T_{1}}$ but is not Hausdorff.
2. Show that $p\times p:\mathbb{R}_{K}\times \mathbb{R}_{K}\to Y\times Y$ is not a quotient map. \[*Hint:* The diagonal is not closed in $Y^2$  but its preimage is closed in $\mathbb{R}_K^2$.]

##### Solution

1. $Y$ is $\mathbf{T_{1}}$ since for any point $y\in Y$, if $p ^{-1}\{ y \}$ is a singleton, then it is clearly closed in $\mathbb{R}_{K}$, and otherwise $p ^{-1}\{ y \}=K$, which is also closed in $\mathbb{R}_{K}$. Therefore $\{ y \}$ is closed in $Y$ for any $y\in Y$, since $p$ is a quotient map, so $Y$ is $\mathbf{T_{1}}$. $Y$ is not Hausdorff, because every neighbourhood of $0$ contains a some point in $K$, so every neighbourhood of $p(0)$ in $Y$ contains $p(1)$, but since $0\not\in K$, $p(0)\ne p(1)$. Therefore $Y$ is not Hausdorff.
2. 

---

## Supplementary: topological groups

### Problem 1

Let $(H,\cdot)$ be a group that is also a $\mathbf{T_{1}}$ topological space $(H,\mathcal{T})$. Show the $H$ is a topological group if and only if the map $\eta:H\times H\to H$ given by $\eta:(x,y)\mapsto x\cdot y^{-1}$ is continuous.

##### Solution



---

### Problem 2

Show that the following are topological groups:
1. $(\mathbb{Z},+)$
2. $(\mathbb{R},+)$
3. $(\mathbb{R}^{+},\cdot)$
4. $(\mathbb{S}^{1},\cdot)$ where $\mathbb{S}^{1}=\{ z\in \mathbb{C}:\lvert z \rvert=1 \}$
5. $\mathrm{GL}_{n}$ in the subspace topology of $\mathbb{R}^{n^{2}}$

##### Solution



---

### Problem 3

Let $H$ be a subspace and subgroup of a topological group $G$. Then show that both $H$ and $\overline{H}$ are topological groups.

##### Solution



---

### Problem 4

Let $\alpha\in G$. Show that the map $f_{\alpha},g_{\alpha}:G\to G$ given by $$  f_{\alpha}(x)=\alpha x \quad\text{and}\quad g_{\alpha}(x)=x\alpha  $$
is a homeomorphism. Conclude that any topological group is *homogenenous*, i.e. for any $x,y\in G$ there is a homeomorphism with itself $\varphi:G\to G$ such that $\varphi(x)=y$.

##### Solution



---

### Problem 5

Given topological group $G$ and subgroup $H$, let $G/H$ denote the set of left cosets of $H$ in $G$. Since $G/H$ is a partition of $G$, let it be given the canonical quotient topology.
1. Show that for any $\alpha\in G$, the map $f_{\alpha}:x\mapsto \alpha x$ induces a homeomorphism $\varphi:xH\mapsto (\alpha x)H$ of $G/H$. Conclude that $G/H$ is homogeneous.
2. Show that if $H$ is closed in $G$ then $G/H$ satisfies $\mathbf{T_{1}}$.
3. Show that the quotient map $\pi:G\to G/H$ is open. 
4. Show that if $H$ is closed and a normal subgroup of $G$ then $G/H$ is a topological group.

##### Solution



---

### Problem 6

$(\mathbb{Z},+)$ is a normal subgroup of $(\mathbb{R},+)$ and $\mathbb{R}/\mathbb{Z}$ is a topological group. Find a well-known topological group homeomorphic to it.

##### Solution



---

### Problem 7

If $A,B\subseteq G$, a topological group, let $AB$ and $A^{-1}$ be naturally defined.
1. A neighbourhood $V$ of the identity $e$ is called ***symmetric*** if $V=V^{-1}$. If $U$ is a neighbourhood of $e$, show that there is a symmetric neighbourhood $V$ of $e$ such that $V\cdot V\subseteq U$.
2. Show that $G$ is Hausdorff. In fact, if $x\ne y$ then there is a neighbourhood $V$ of $e$ such that $V\cdot x$ and $V\cdot y$ are disjoint.
3. Show that $G$ satisfies the ***regularity axiom***: Given any closed $A$ and $x\not\in A$, there are disjoint open sets $U\supseteq A$ and $V\ni x$.
4. Let $H$ be a closed subgroup, and let $p:G\to G/H$ be the quotient map. Show that $G/H$ satisfies the regularity axiom.

##### Solution



---
