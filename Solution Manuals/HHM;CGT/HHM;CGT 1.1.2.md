---
aliases:
  - The Basics
---

### Problem 1

If $G$ is a graph of order $n$, what is the maximum number of edges in $G$?

##### Solution

If a graph $G$ has $n$ vertices then there are $\binom{n}{2}$ possible distinct pairs of vertices, hence at most $\binom{n}{2}$ distinct edges.

---

### Problem 2

Prove that for any graph $G$ of order at least $2$, the degree sequence has at least one pair of repeated entries.

##### Solution

If the graph is not connected, we only consider one of its connected components. The degrees of any vertex of a connected graph on $n$ vertices has to lie in the set $\left\{ 1,\dots,n-1 \right\}$, since each vertex has to have a neighbour and can have at most $n-1$ neighbours. Since $\mathrm{deg}: V(G)\to \left\{ 1,\dots,n-1 \right\}$ is a function where $\lvert V(G) \rvert=n$, $\mathrm{deg}$ cannot be injective, so there must be a pair of vertices of equal degree.

---

### Problem 3

Consider the graph $K_{5}$ on vertices $\left\{ a,b,c,d,e \right\}$.

1. How many different paths have $c$ as an end vertex?
2. How many different paths avoid vertex $c$ altogether?
3. What is the maximum length of a circuit in this graph? Give an example of such a circuit.
4. What is the maximum length of a circuit that does not include vertex $c$? Give an example of such a circuit.

##### Solution

---

### Problem 4

Is it true that a finite graph having exactly two vertices of odd degree must contain a path from one to the other? Give a proof or a counterexample.

##### Solution

Let $u$ and $v$ be the only two odd degree vertices of a graph $G$. If there is no $u$-$v$ path in $G$, then $u$ and $v$ lie in distinct connected components, each by definition having only one vertex of odd degree. But each of these components is a subgraph, and in particular a graph, so the number of odd degree vertices in these components has to be even. ($\rightarrow\leftarrow$)

---

### Problem 5

Let $G$ be a graph where $\delta(G) \ge k$.
1. Prove that $G$ has a path of length at least $k$.
2. If $k \ge2$, prove that $G$ has a cycle of length at least $k + 1$.

##### Solution

1. Consider a maximal path $P$ in $G$, with $v$ being an endpoint. Clearly $\mathrm{deg}(v)\geq k$, and if any neighbour $u$ of $v$ does not lie on this path $P$ then we can add $u$ to the path after $v$ and get a longer path containing $P$, contradicting the maximality of $P$. Therefore all neighbours of $v$ are on this path, and hence the path has at least $k+1$ vertices, i.e. has length at least $k$.
2. Given $k\geq 2$, we again consider such a maximal path $P$ with an endpoint $v$. Since all the neighbours of $v$ are on $P$, consider the neighbour $u$ of $v$ which is furthest from $v$ on the path $P$. Since there are at least $k$ such neighbours, the subpath $uPv$ has length at least $k$, and therefore we obtain a cycle $uPvu$ of length at least $k+1$.

---

### Problem 6

Prove that every closed odd walk in a graph contains an odd cycle.

##### Solution

We induct on the number of vertices of the walk. The smallest closed odd walk has three vertices and is necessarily a 3-cycle due to adjacency contraints. Given any closed odd walk $W\coloneqq v_{1}\dots v_{n}v_{1}$, if all vertices $v_{1},\dots,v_{n}$ are distinct then this walk is a cycle, and therefore is an odd cycle. If $v_{i}=v_{j}$ for some $1\leq i<j\leq n$, then this walk $W$ decomposes into two closed walks $$W_{1}\coloneqq v_{1}\dots(v_{i}=v_{j})\dots v_{n}v_{1}\quad\text{and}\quad W_{2}\coloneqq v_{i}\dots v_{j},$$
both containing fewer vertices than $W$. Note that $$  \mathrm{length}(W) = \mathrm{le ngth}(W_{1}) +\mathrm{le ngth}(W_{2}) ,  $$
so one of these lengths is odd, hence by the induction hypothesis, one of $W_{1}$ and $W_{2}$ contains an odd cycle, and therefore so does $W$.

---

### Problem 7

Draw a connected graph having at most 10 vertices that has at least one cycle of each length from 5 through 9, but has no cycles of any other length.

##### Solution

---

### Problem 8

Let $P_1$ and $P_{2}$ be two paths of maximum length in a connected graph $G$. Prove that $P_{1}$ and $P_{2}$ have a common vertex.

##### Solution

Since $P_{1}$ and $P_{2}$ are paths of maximum length, they are necessarily maximal paths. If $u_{1},v_{1}$ and $u_{2},v_{2}$ are the ends of the two paths, then all neighbours of $u_{1}$ and $v_{1}$ are on $P_{1}$ and all neighbours of $u_{2}$ and $v_{2}$ are on $P_{2}$. Since $G$ is connected, there is a $u_{1}$-$u_{2}$ path $P_{0}$ in $G$. Moving from $u_{1}$ to $u_{2}$, let $w_{1}$ be the last intersection of $P_{0}$ and $P_{1}$, and let $w_{2}$ be the first intersection of $P_{0}$ and $P_{2}$. Without loss of generality, let $u_{1}P_{1}w_{1}$ be not shorter than $v_{1}P_{1}w_{1}$, and let $u_{2}P_{2}w_{2}$ be not shorter than $v_{2}P_{2}w_{2}$. 

If $P_{1}$ and $P_{2}$ do not share a vertex then $w_{1}P_{0}w_{2}$ is a path of length at least one. Then a straightforward calculation shows that $u_{1}P_{1}w_{1}P_{0}w_{2}P_{2}u_{2}$ is a path longer than both $P_{1}$ and $P_{2}$, contradicting their maximum length. ($\rightarrow\leftarrow$)

---

### Problem 9

Let $G$ be a graph of order $n$ that is not connected. What is the maximum size of $G$?

##### Solution

If $G$ has $k$ components of order $n_{1},\dots,n_{k}$ (such that $\sum n_{i}=n$) then the maximum size is $$  \binom{n_{1}}{2}+\cdots +\binom{n_{k}}{2} = \frac{1}{2}\sum n_{i}^{2}-\frac{1}{2}\sum n_{i}=\frac{1}{2}\sum n_{i}^{2}- \frac{n}{2} . $$
Note that given $\sum n_i=n$, we have $\sum n_{i}^{2}\leq n^{2}$, with equality if and only if $k=1$. But since $k>1$ is given, note that $$  n^{2}-\sum_{i=1}^{k} n_{i}^{2} = 2\sum_{i<j=1}^{k} n_{i}n_{j}= 2\sum_{i<j=1}^{k-1} n_{i}n_{j} + 2n_{k}(n-n_{k}) .  $$
Since all the summands are at least $1$ this sum is minimised if $k=2$, to $2n_{1}n_{2}$. This is moreover minimised when $n_{1}=1$ or $n_{2}=1$, since they have to be non-zero. Therefore, the maximum size of $G$ is $\binom{n-1}{2}$.

---

### Problem 10

Let $G$ be a graph of order $n$ and size strictly less than $n−1$. Prove that $G$ is not connected.

##### Solution 1

Suppose $G$ is connected. Then $G$ cannot be a tree since a tree of order $n$ has size $n-1$. If $G$ is connected and is not a tree then it must contain a cycle, and removing the cycle we will get a tree on the same $n$ vertices but with even fewer edges. ($\rightarrow\leftarrow$)

##### Solution 2

---

### Problem 11

Prove that an edge $e$ is a bridge of $G$ if and only if $e$ lies on no cycle of $G$.

##### Solution

($\quad\Longrightarrow,\text{ contrapositive}\quad$) Suppose $e=xy$ lies on a cycle $C$ in $G$. Consider any two vertices $u,v\in V(G)$ which lie in the same component, with a path $P$ between them. If $e$ does not lie on the path $P$ then $P$ is still a $u$-$v$ path in $G-e$. If $e$ lies on the path $P$, then we have a walk $uPxCyPv$ (or $uPyCxPv$) from $u$ to $v$ in $G-e$, i.e. there is still a $u$-$v$ path in $G-e$. Therefore removing $e$ does not increase the number of components in $G$, so $e$ is not a bridge of $G$.

($\quad\Longleftarrow, \text{ contrapositive}\quad$) Suppose $e=xy$ is not a bridge of $G$. Then in particular there is an $x$-$y$ path $P$ in $G-e$. Since $e$ does not lie on this path in $G$, we obtain a cycle by attaching $e$ to this path, so $e$ does lie on a cycle in $G$.

---

### Problem 12

Prove or disprove each of the following statements.
1. If $G$ has no bridges, then $G$ has exactly one cycle.
2. If $G$ has no cut vertices, then $G$ has no bridges.
3. If $G$ has no bridges, then $G$ has no cut vertices.

##### Solution

1. False: any $K_{n}$ suffices. In fact deleting any one edge from $K_{4}$ also suffices.
2. False: the edge of $K_{2}$ is a bridge but $K_{2}$ does not have a cut vertex.
   "aCtUaLlY" it is true if the graph has at least three vertices. Then one end of the bridge has to have degree at least two. Remove that vertex to disconnect the graph.
3. False: two $K_{3}$'s with just a common vertex. No bridge but the common vertex is a cut vertex.

---

### Problem 13

Prove or disprove: If every vertex of a connected graph $G$ lies on at least one cycle, then $G$ is $2$-connected.

##### Solution

Given $G$ connected, if every vertex lies on some cycle then every vertex has at least two neighbours, so $\kappa(G)\geq\delta(G)\geq 2$.

---

### Problem 14

Prove that every $2$-connected graph contains at least one cycle.

##### Solution

(Contrapositive) Of course the graph has to have at least three vertices. If the graph is connected but acyclic then it is a tree. A tree with at least three vertices has a vertex of degree at least two. Deleting this vertex disconnects all of its neighbours, so this vertex is a cut-vertex, so the graph is not $2$-connected.

---

### Problem 15

Prove that for every graph $G$,
1. $\kappa(G) \leq\delta(G)$;
2. if $\delta(G) \geq n−2$, then $\kappa(G) = \delta(G)$.

##### Solution

1. Choose $v\in V(G)$ witnessing $\delta(G)$. Clearly, $G$ cannot have $\delta(G)$ or fewer vertices. If $G$ has $\delta(G)+1$ vertices, then since all other vertices also have degree (at least and at most) $\delta(G)$, the graph is complete, so its connectivity is $\kappa(G)=\delta(G)$. If $G$ has more vertices, then choose a vertex $u$ which is not a neighbour of $v$. Then we see that $G-N_{G}(v)$ is disconnected, so $N_{G}(v)$ is a cut-set of size $\delta(G)$. Therefore $\kappa(G)\leq\delta(G)$.
2. If $\delta(G)=n-1$ then the graph is complete so by definition $\kappa(G)=\delta(G)=n-1$.
   Otherwise, $\delta(G)=n-2$. Consider any cut-set $S$ of size $n-3$ with $u,v,w$ being the remaining vertices. Since $\delta(G)=\lvert S \rvert+1$, each of $u$, $v$, and $w$ has a neighbour left in $G-S$, which necessarily means that $G-S\cong K_{3}$, so $S$ does not disconnect $G$. Therefore $\kappa(G)>n-3$, so $\kappa(G)\geq n-2=\delta(G)$, proving that $\kappa(G)=\delta(G)$.

----

### Problem 16

Let $G$ be a graph of order $n$.
1. If $\delta(G) \geq \frac{n−1}2$ , then prove that $G$ is connected.
2. If $\delta(G) \geq \frac{n−2}2$, then show that $G$ need not be connected.

##### Solution

1. Any component of $G$ has order at least $\frac{n+1}{2}$, since the least degree of a vertex is at most one less than this order. So $G$ can have at most one component.
2. Take the empty graph on two vertices. Or the disjoint union of two $K_{3}$'s.

---

