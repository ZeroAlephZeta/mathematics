---
aliases:
  - Properties of Trees
---
### Problem 1

Draw each of the following, if you can. If you cannot, explain the reason.
1. A 10-vertex forest with exactly 12 edges;
2. A 12-vertex forest with exactly 10 edges;
3. A 14-vertex forest with exactly 14 edges;
4. A 14-vertex forest with exactly 13 edges;
5. A 14-vertex forest with exactly 12 edges.

##### Solution

1. This is not possible because a forest on $n$ vertices and $k$ components (trees) has $n-k$ edges.
2. Two disjoint paths, say $P_{2}$ and $P_{10}$.
3. Again not possible for the same reason, since the number of components is at least $1$.
4. Any 14-tree, say $P_{14}$.
5. Two disjoints trees, say $P_{5}$ and $P_{9}$.

---

### Problem 2

Suppose a tree has an even number of edges. Show that at least one vertex must have even degree.

##### Solution

The number of odd degree vertices of a graph has to be even. Therefore if in a tree there are no even degree vertices then the number of vertices has to be even so the number of edges will be odd.

---

### Problem 3

Let $T$ be a tree with maximum degree $\Delta$. Show that there are at least $\Delta$ leaves in $T$.

##### Solution

**Lemma.** *For a vertex $v$ of a tree $T$, the graph $T-v$ is a forest with $\mathop{\operatorname{deg}}(v)$ trees.*
*Proof.* Let $n\coloneqq \mathop{\operatorname{deg}}(v)$ and let $N_{T}(v)\coloneqq\left\{ u_{1},\dots,u_{n} \right\}$ be the neighbours of $v$. Let the connected component of $u_{i}$ be denoted $T_{i}$. For $i\ne j\in \left\{ 1,\dots,n \right\}$, the only path between $u_{i}$ and $u_{j}$ in $T$ passes through $v$, so in $T-v$ there are no such $u_{i}$-$u_{j}$ paths. Therefore each $u_{i}$ belongs to a distinct component of $T-v$, so $T_{i}\ne T_{j}$ if $i\ne j$.
Now consider any vertex $x\in V(T-v)$. In $T$ there is a unique $x$-$v$ path, and this path contains exactly one neighbour $u_{i}$ of $v$. Therefore every vertex in $T-v$ is connected to a unique $u_{i}$ vertex. Therefore $T_{1},\dots,T_{n}$ are precisely the only connected components of $T-v$.
Each such component is connected, by definition, and is acyclic since each $T_{i}$ is a subgraph of $T$. Therefore each $T_{i}$ is a tree, and there are $n=\mathop{\operatorname{deg}}(v)$ many of them, so $T-v$ is a forest with $\mathop{\operatorname{deg}}(v)$ trees. <p align="Right">$\blacksquare$</p>

Let $v$ be the vertex witnessing $\Delta=\Delta(T)$. Then $T-v$ is a forest with $\Delta$ trees. Each of these trees has at least two leaves. At most one of these can be a neighbour of $v$ in $T$. Therefore in $T$ at least one of these is a leaf, for each compnent. Therefore $T$ has at least $\Delta$ leaves. The bound is strict and is obtianed by every star tree.

---

### Problem 4

Let $F$ be a forest of order $n$ containing $k$ connected components. Prove that $F$ contains $n−k$ edges.

##### Solution

First we show the result for a tree, which has one component. 
Each component of $F$ is a tree. Let $n_{1},\dots,n_{k}$ be their orders, so $\sum n_{i}=n$. The $i$-th component has $n_{i}-1$ edges, so the total number of edges in $F$ is $$  \sum_{i=1}^{k} (n_{i}-1) = n-k.  $$

---

### Problem 5

Prove that a graph $G$ is a tree if and only if for every pair of vertices $u$, $v$, there is exactly one path from $u$ to $v$.

##### Solution

($\quad\Longrightarrow\quad$) Suppose $G$ is a tree, i.e. connected and acyclic. Then for any two vertices $u\ne v\in V(G)$, there is a $u$-$v$ path in $G$. If there are two paths $P_{1}$ and $P_{2}$ which are not equal, then there is some vertex $x$ on $P_{1}$ which is not on $P_{2}$. From $x$ towards $u$ consider the first vertex $x_{1}$ present in both $P_{1}$ and $P_{2}$ and from $x$ towards $v$ consider the first vertex $x_{2}$ present in both $P_{1}$ and $P_{2}$. Then $x_{1}P_{1}x_{2}P_{2}x_{1}$ is a cycle in $G$. ($\rightarrow\leftarrow$)

($\quad\Longleftarrow\quad$) Suppose between any two vertices there is a unique path in $G$. Since there is always a path, $G$ is connected. If $G$ had a cycle then between any two verties on the cycle there would be two distinct paths in $G$. ($\rightarrow\leftarrow$) Therefore $G$ is acyclic and connected, hence a tree.

---

### Problem 6

Prove that $T$ is a tree if and only if $T$ contains no cycles, and for any new edge $e$, the graph $T + e$ has exactly one cycle.

##### Solution

($\quad\Longrightarrow\quad$) Suppose $T$ is a tree. Then $T$ is acyclic. Consider any two vertices $u\ne v\in V(T)$ such that $e=uv\not\in E(T)$. Since $T$ is connnected there is a $u$-$v$ path $P$ in $T$. This path is also present in $T+e$. Adding the edge $e$ to $P$ gives us a cycle $P+e$ in $T+e$. Suppose there is another cycle $C$ in $T+e$. If $e$ does not lie on this cycle, then $P'$ is also present in $T$. ($\rightarrow\leftarrow$) If $e$ is an edge in $C$ then we can say that $C=P'+e$ for a $u$-$v$ path $P'$. These paths $P$ and $P'$ are distinct paths, otherwise the cycles $C$ and $P+e$ would be the same. This gives us two distinct paths $P$ and $P'$ between two vertices $u$ and $v$ in $T$. ($\rightarrow\leftarrow$) Therefore either way there cannot be another cycle $C$ in $T+e$.

($\quad\Longleftarrow\quad$) Suppose $T$ is acyclic, and for any new edge $e$, $T+e$ has a unique cycle. If $T$ is not connected then between any two vertices in different components we can add a new edge without introducing any cycles. ($\rightarrow\leftarrow$) Therefore $T$ is connected as well, hence a tree.

---

### Problem 7

Show that every edge in a tree is a bridge.

##### Solution

Let $e=uv$ be an edge in a tree $T$. This edge forms the unique $u$-$v$ path in $T$, so there is no $u$-$v$ path in $T-e$. Therefore removing $e$ increases the number of components in $T$, hence $e$ is a bridge.

----

### Problem 8

Show that every nonleaf in a tree is a cut vertex.

##### Solution

Let $v$ be a vertex in a tree $T$ which is not a leaf. Then $v$ has at least two neighbours $u$ and $u'$. Then $uvu'$ is the only $u$-$u'$ path in $T$, and there is no path between $u$ and $u'$ in $T-v$, so removing $v$ increases the number of components in $T$, so $v$ is a cut-vertex.

---

### Problem 9

Find a shorter proof to Theorem 1.14. Hint: Start by considering a longest path in $T$.
*Let $T$ be the tree of order $n \geq2$. Then $T$ has at least two leaves.*

##### Solution

Consider a maximal path $P$ in $T$ with endpoints $u$ and $v$. Then all neighbours of $u$ are necessarily on $P$, otherwise we can form a longer path containing $P$. But if there is more than one neighbour of $u$ then we can form a cycle in $T$. ($\rightarrow\leftarrow$) Therefore $u$ has exactly one neighbour in $T$, hence is a leaf. Same can be said about $v$. Moreover if there are at least two vertices in $T$ then there are at least two vertices in $T$ and $u\ne v$. Therefore $T$ has at least two leaves.

---

### Problem 10

Let $T$ be a tree of order $n > 1$. Show that the number of leaves is $$  2+ \sum_{\mathop{\operatorname{deg}}(v) \geq 3} \mathop{\operatorname{deg}}(v) -2,   $$
where the sum is over all vertices of degree $3$ or more.

##### Solution

We induct on the order of the tree. For $n=2$, there are precisely two leaves and no vertex of degree $3$ or more. Suppose the formula is true for all trees of order $n$ for some $n\geq 2$. Consider any tree $T$ with order $n+1$ and a leaf $v$. Then $T-v$ is a tree of order $n$, so the formula holds for it. Consider the neighbour $u$ of $v$ in $T$. If $\mathop{\operatorname{deg}}_{T}(u)=2$ then $u$ is a leaf in $T-v$, so the total number of leaves does not change, neither does the set of vertices of degree at least $3$, so the formula holds for $T$. Otherwise $\mathop{\operatorname{deg}}_{T}(u)=\mathop{\operatorname{deg}}_{T-v}(u)+1$, and $\mathop{\operatorname{deg}}_{T}(w)=\mathop{\operatorname{deg}}_{T-v}(w)$ for all $w\ne u,v$. Since there is one less leaf in $T-v$ than in $T$, we can say that $$  \begin{align} \# (\text{leaves in }T)  & = \# (\text{leaves in }T-v) + 1 = 1+ 2+ \sum_{\mathop{\operatorname {deg}}_{T-v}(w) \geq 3 } (\mathop{\operatorname{deg}}_{T-v}(w) -2)\\  & = 2+ (\mathop{\operatorname{deg}}_{T-v}(w) +1  )+ \sum_{\mathop{\operatorname{deg}}(w) \geq 3}^{w\ne u} (\mathop{\operatorname{deg}}_{T-v}(w) -2) \\ & = 2+ \sum_{\mathop{\operatorname{deg}}_{T}(w) \geq 3 } (\mathop{\operatorname{deg}}_{T}(w) -2).      \end{align}   $$
Therefore again the formula holds for $T$ as well.

---

### Problem 11

For a graph $G$ define the average degree of $G$ to be $$  \mathop{\mathrm{avgdeg}}(G) \coloneqq \frac{1}{\lvert V(G)  \rvert }\sum_{v\in V(G) }\mathop{\operatorname{deg}}(v) .$$
If $T$ is a tree and $\mathop{\mathrm{avgde g}}(T)=a$ then find the number of vertices of $T$ in terms of $a$.

##### Solution

We know that for a tree $T$, $$  \sum_{v\in V(T) } \mathop{\operatorname{deg}}(v) = 2\lvert E(T)  \rvert = 2\lvert V(T)  \rvert -2.   $$
Therefore $$  \begin{align} &  &  2 - \frac{2}{\lvert V(T)  \rvert } &  = a \\
\implies  &  & \frac{2}{\lvert V(T)  \rvert }  &=2-a \\
\implies  &  & \lvert V(T)  \rvert  & = \boxed{ \frac{2}{2-a} }. \end{align} $$
---

### Problem 12

Let $T$ be a tree such that every vertex adjacent to a leaf has degree at least $3$. Prove that some pair of leaves in $T$ has a common neighbor.

##### Solution

Remove every leaf of $T$ and consider the new graph $S$. Since $T$ has nonleaf vertices, $S$ is not empty and is also a tree. Every vertex of $S$ has degree at least $3$ in $T$. If $S$ has only one vertex then all leaves of $T$ has this vertex as the common neighbour (and $T$ is a star). Otherwise, consider a leaf $v$ in $S$. If only one leaf of $T$ is adjacent to $v$ then the degree of $v$ in $T$ would be $2$. ($\rightarrow\leftarrow$)
Therefore at least two leaves of $T$ are adjacent to $v$, i.e. there is a pair of leaves of $T$ with common neighbour.

---