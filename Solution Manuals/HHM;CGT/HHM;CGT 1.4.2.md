---
aliases:
  - Eulerian Trails and Circuits
---
### Problem 1

For each of the following, draw an Eulerian graph that satisfies the conditions, or prove that no such graph exists.
1. An even number of vertices, an even number of edges.
2. An even number of vertices, an odd number of edges.
3. An odd number of vertices, an even number of edges.
4. An odd number of vertices, an odd number of edges.

##### Solution

1. Quadrilateral.
2. Not possible since every vertex must have even degree.
3. Triangle.
4. Again not possible like (2).

---

### Problem 2

### Problem 3

Fleury's algorithm.

### Problem 4

Prove Corollary 1.21.

*The connected graph $G$ contains an Eulerian trail if and only if there are at most two vertices of odd degree.*

##### Solution

($\quad\Longrightarrow\quad$) Suppose $G$ has an Eulerian trail, say starting at $u$ and ending at $v$. If $u=v$ then it is an Eulerian circuit and necessarily all vertices of $G$ have even degree. If these are distinct vertices then consider the new graph $G'\coloneqq G+uv$. This has an Eulerian circuit, by virtue of the new edge $uv$ we added, so all vertices of $G'$ have even degree. Moreover, $$  \mathop{\operatorname{deg}}_{G}(u) = \mathop{\operatorname{deg}}_{G'}(u) -1,\quad \text{and}\quad \mathop{\operatorname{deg}}_{G}(v) =\mathop{\operatorname{deg}}_{G'}(v) -1,\quad \text{and}\quad \mathop{\operatorname{deg}}_{G}(w) =\mathop{\operatorname{deg}}_{G'}(w) \quad \forall w\ne u,v.         $$
Therefore only $u$ and $v$ have odd degree in $G$.

($\quad\Longleftarrow\quad$) If no vertex has odd degree then we have an Eulerian circuit in $G$ hence an Eulerian trail. If two vertices $u$ and $v$ have odd degree then consider again $G'\coloneqq G+uv$ and note that $G'$ is again Eulerian. Choose the Eulerian circuit and remove the edge $uv$ to get an Eulerian trail in $G$.

---

### Problem 5

Prove that if every edge of a graph $G$ lies on an odd number of cycles, then $G$ is Eulerian.

##### Solution

This is due to [Asinomás](https://math.stackexchange.com/q/3131721/1607483).

We count the number of cycles each vertex of $G$ is contained in. Let $v\in V(G)$. Each cycle $C$ that $v$ is contained in also contains precisely two edges $e$ and $e'$ incident to $v$. For any edge $e$ incident to $v$, we can say that this edge contributes $\chi(e)$ many cycles in which $v$ is contained. But each cycle is counted by precisely two edges. Therefore the total number of cycles $v$ is contained in is half the total contribution by all the edges $v$ is adjacent to: $$  \frac{1}{2}\sum_{e\ni v} \chi(e) .   $$
We are given that each $\chi(e)$ term is odd. Since the sum is even, there must be an even number of summands, i.e. an even number of edges must be incident to $v$. Therefore $\mathop{\operatorname{deg}}(v)$ is even for each vertex $v$, so $G$ is Eulerian.

---

### Problem 6

Let $G$ be a connected graph which is regular of degree $r$. Prove that the line graph of $G$, $L(G)$, is Eulerian.

##### Solution

Consider any vertex $\hat{e}$ of $L(G)$, which corresponds to the edge $e=uv$ in $G$. Each neighbour $\hat{f}$ of $\hat{e}$ corresponds to an edge incident to $u$ or $v$. Since $G$ is $r$-regular and $\mathop{\operatorname{deg}}(v)=\mathop{\operatorname{deg}}(u)=r$, we can say that $\hat{e}$ has $2r$ neighbours. Therefore the line graph $L(G)$ is $2r$-regular, and hence Eulerian too.

---

### Problem 7

Let $G= K_{n_1,n_2}$.
1. Find conditions on $n_{1}$ and $n_{2}$ that characterize when $G$ will have an Eulerian trail.
2. Find conditions that characterize when $G$ will be Eulerian.

##### Solution

1. If $G$ has to have an Eulerian trail [[#Problem 4|then]] $G$ can have at most two vertices of odd degree. If $A$ and $B$ are the two partite sets of $G$ with $\lvert A \rvert=n_{1}$ and $\lvert B \rvert=n_{2}$, then for each $u\in A$, $\mathop{\operatorname{deg}}(u)=n_{2}$ and for each $v\in B$, $\mathop{\operatorname{deg}}(v)=n_{1}$. If no vertex has odd degree then both $n_{1}$ and $n_{2}$ should be even. If two vertices $u$ and $v$ have odd degree, then
	1. If $u,v\in A$, then $n_{2}$ is odd, and $n_{1}=2$. Similarly $n_{1}$ is odd and $n_{2}=2$ if $u,v\in B$.
	2. If $u\in A$ and $v\in B$, then both $n_{1}$ and $n_{2}$ are odd, so necessarily $n_{1}=n_{2}=1$, and $G=uv$.
2. As we concluded if every vertex has to have even degree then $n_{1}$ and $n_{2}$ both should be even.

---

### Problem 8

Let $G= K_{n_1,\ldots,n_k}$ , where $k \geq 3$.
1. Find conditions on $n_1,\dots, n_k$ that characterize when $G$ will have an Eulerian trail.
2. Find conditions that characterize when $G$ will be Eulerian.

##### Solution

Let $n\coloneqq\sum n_{i}$. Let the partite sets be $A_{i}$ with $\lvert A_{i} \rvert=n_{i}$.
1. If no vertex has odd degree and $G$ is Eulerian, then $n-n_{i}$ is even for all $i\in \left\{ 1,\dots,k \right\}$. If $n$ is even then this means that each $n_{i}$ is even, with no restriction on $k$. If $n$ is odd then each $n_{i}$ is odd and $k$ is odd as well. Now suppose two vertices $u$ and $v$ have odd degree. If for some $j$ we have $u,v\in A_{j}$ then $n-n_{j}$ is odd #d 
2. As we concluded, $G$ is Eulerian if and only if either each $n_{i}$ is even, or each $n_{i}$ is odd with odd $k$.

---

