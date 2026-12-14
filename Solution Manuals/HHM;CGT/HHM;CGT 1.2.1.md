---
aliases:
  - Definitions and a Few Properties
---
### Problem 1

### Problem 2

Find the radius and diameter of each of the following graphs: $P_{2k}$, $P_{2k+1}$, $C_{2k}$, $C_{2k+1}$, $K_n$, $K_{m,n}$.

##### Solution

For any vertex $v$ on a path $P_{n}$, the eccentricity of $v$ is the distance from the farther endpoint of $P_{n}$. The farther endpoint is at least $\frac{n-1}{2}$ distance away, since the other distance is at most $\frac{n-1}{2}$ in that case. In particular, we see that $\mathrm{rad}(P_{2k})=k$ and $\mathrm{rad}(P_{2k+1})=k$ as well.
On the other hand, the diameter is witnessed only by the two endpoints between each other, so $$  \mathrm{diam}(P_{2k}) =2k-1\quad \text{and}\quad \mathrm{diam}(P_{2k+1}) =2k.  $$
On a cycle $C_{n}$, all vertices look the same so $\mathrm{rad}(C_{n})=\mathrm{diam}(C_{n})$. Moreover, the radius is still $\left\lceil  \frac{n-1}{2}  \right\rceil$, so $$  \mathrm{rad}(C_{2k})= \mathrm{diam}(C_{2k}) = k = \mathrm{rad}(C_{2k+1}) =\mathrm{diam}(C_{2k+1}) .  $$
In any complete graph the distance between any two vertices is $1$, so that is the radius and the diameter. In a complete bipartite graph $K_{m,n}$, if $m,n\geq 2$ then the distance between any two vertices is $1$ or $2$, and no vertex is adjacent to every other vertex. Therefore the radius and diameter are both $2$. Similarly, $$  \mathrm{rad}(K_{1,n}) =\mathrm{rad}(K_{m,1}) = 1\quad \text{and}\quad \mathrm{diam}(K_{1,n}) = \mathrm{diam}(K_{m,1}) = 2.  $$

---

### Problem 3

For each graph in [[#Problem 3|Exercise 2]], find the number of vertices in the center.

##### Solution

In $P_{2k}$ there are two centres and in $P_{2k+1}$ there is only one centre. In any cycle, all vertices are centres, and the same holds for any complete graph or complete bipartite graph, if $m,n>1$. If $m=1$ or $n=1$ then there is exactly one centre.

---

### Problem 4

If $x$ is in the periphery of $G$ and $d(x, y) = \mathrm{ecc}(x)$, then prove that $y$ is in the periphery of $G$.

##### Solution

Clearly, $\mathrm{ecc}(y)\geq d(x,y)$ while since $x$ is in the periphery, $\mathrm{ec c}(y)\leq \mathrm{ec c}(x)$. Since these are equal, we see that $$  \mathrm{ec c}(x) =\mathrm{ec c}(y) =\mathrm{diam}(G) ,  $$
so $y$ is also in the periphery of $G$.

---

### Problem 5

If $u$ and $v$ are adjacent vertices in a graph, prove that their eccentricities differ by at most one.

##### Solution

Given $u,v\in V(G)$ adjacent, then for any $x\in V(G)$, we have $d(x,u)-1\leq d(x,v)\leq d(x,u)+1$. Therefore $$  \max_{x\in V(G) }d(x,u) -1 \leq \max_{x\in V(G) }d(x,v) \leq \max_{x\in V(G) }d(x,u) +1,  $$
so the eccentricities of $u$ and $v$ differ at most by $1$.

---

### Problem 6

A graph $G$ is called _self-centered_ if $C(G) = V (G)$. Prove that every complete bipartite graph, every cycle, and every complete graph is self-centered.

##### Solution

[[#Solution]].

---

### Problem 7

Given a connected graph $G$ and a positive integer $k$, the *$k$-th power of* $G$, denoted $G^k$, is the graph with $V (G^k) = V (G)$ and where vertices $u$ and $v$ are adjacent in $G^k$ if and only if $d_G(u, v) \leq k$.
1. Draw the 2nd and 3rd powers of $P_8$ and $C_{10}$.
2. For a graph $G$ of order $n$, what is $G^{\mathrm{diam}(G)}$?

##### Solution

2. For all $x,y\in V(G)$, we know that $d(x,y)\leq \mathrm{diam}(G)$, so $G^{\mathrm{diam}(G)}=K_{n}$.

---

### Problem 8

1. Find a graph of order $7$ that has radius $3$ and diameter $6$.
2. Find a graph of order $7$ that has radius $3$ and diameter $5$.
3. Find a graph of order $7$ that has radius $3$ and diameter $4$.
4. Suppose $r$ and $d$ are positive integers and $r \leq d \leq 2r$. Describe a graph that has radius $r$ and diameter $d$.

##### Solution

---

### Problem 9

Suppose that $u$ and $v$ are vertices in a graph G, $\mathrm{ecc}(u) = m$, $\mathrm{ecc}(v) = n$, and $m < n$. Prove that $d(u, v) \geq n−m$. Then draw a graph $G_{1}$ where $d(u, v) = n−m$, and another graph $G_{2}$ where $d(u, v) > n−m$. In each case, label the vertices $u$ and $v$, and give the values of $m$ and $n$.

##### Solution

Let $x$ be a vertex witnessing $\mathrm{ec c}(v)$, i.e. $d(x,v)=\mathrm{ec c}(v)=n$. Then we see that $$  n=d(x,v) \leq d(x,u) +d(u,v) \leq \mathrm{ec c}(u) +d(u,v) ,    $$
therefore $d(u,v)\geq n-m$.

Consider $G_{1}\coloneqq P_{4}$ and $G_{2}\coloneqq P_{4}$ with vertices $1,2,3,4$ in that order. Then $\mathrm{ec c}(1)=3$, $\mathrm{ec c}(2)=2$, and $d(1,2)=3-2$. Moreover, $\mathrm{ec c}(1)=\mathrm{ec c}(4)=3$ while $d(1,4)=3>0$.

---

### Problem 10

Let $G$ be a connected graph with at least one cycle. Prove that $G$ has at least one cycle whose length is less than or equal to $2 \mathrm{diam}(G) + 1$.

##### Solution

In a cycle of length $n$ if two vertices are the *diametrically opposite* or furthest from each other, and there are $k$ edges between them, then $2k\leq n\leq2k+1$.

Consider any cycle $C$ in $G$. If the length is more than $2\mathop{\operatorname{diam}}(G)+1$ then there are vertices $u$ and $v$ with $\mathop{\mathrm{diam}}(G)+1$ edges of $C$ between them along the shortest path between them along $C$. Therefore there is necessarily a $u$-$v$ path $P$ which does not coincide with the aforementioned path along $C$. From $u$ to $v$ let $w$ be the last intersection of $P$ and $C$. Then we obtain a cycle $$C'\coloneqq wPvCw.$$
From $w$ to $v$ there are at most $\mathop{\mathrm{diam}}(G)$ edges and from $v$ to $w$ there are at most $\mathop{\mathrm{diam}}(G)+1$ edges, so $C'$ has length at most $2\mathop{\mathrm{diam}}(G)+1$.

---

### Problem 11

1. Prove that if $G$ is connected and $\mathop{\mathrm{diam}}(G) \geq3$, then $\overline{G}$ is connected.
2. Prove that if $\mathop{\mathrm{diam}}(G) \geq3$, then $\mathop{\mathrm{diam}}(\overline{G}) \leq3$.
3. Prove that if $G$ is regular and $\mathop{\mathrm{diam}}(G) = 3$, then $\mathop{\mathrm{diam}}(\overline{G}) = 2$.

##### Solution

1. We use contrapositive and the fact that $\overline{\overline{G}}=G$. Suppose $G$ is disconnected. Consider any two vertices $u,v\in V(G)=V(\overline{G})$. Either $u$ and $v$ are in the same component or in distinct components. In the latter case, there is an edge $uv$ in $\overline{G}$, so $d_{\overline{G}}(u,v)=1$. In the former case, pick any vertex $w$ in another component of $G$. There are edges $uw$ and $vw$ in $\overline{G}$, so $d(u,v)\leq 2$. In either case, $d(u,v)<3$.
2. Since $\overline{\overline{G}}=G$, this is equivalent to its converse, so we show the converse. If $\mathop{\mathrm{diam}}(G)\leq 3$, then for all $u,v\in V(G)$, we have $d_{G}(u,v)\leq 3$, so 

---

