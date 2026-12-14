---
aliases:
  - Graphs and Matrices
---
### Problem 1

Give the adjacency matrix for each of the following graphs.
1. $P_{2k}$ and $P_{2k+1}$, where the vertices are labeled from one end of the path to the other.
2. $C_{2k}$ and $C_{2k+1}$, where the vertices are labeled consecutively around the cycle.
3. $K_{m,n}$, where the vertices in the first partite set are labeled $v_1,\dots , v_m$.
4. $K_n$, where the vertices are labeled any way you please.

##### Solution

1. The adjacency matrix for a path $P_{n}$ is $J_{n}(1)+J_{n}(1)^{\mathrm{T}}-2I_{n}$. In particular, $$  \begin{bmatrix}  0 & 1 &  &  &   &  & \\ 1 & 0 & 1 & & &  & \\  & 1 & 0 & 1 &   &  & \\ &  & 1 & 0 &   &  & \\  &   &   &   & \ddots  &   &   \\  &  &  &  &   & 0 & 1\\ &  &  &  &  & 1 & 0   \end{bmatrix}_{n} . $$
2. The adjacency matrix of a cycle $C_{n}$ is the matrix of $P_{n}$ but the entries $(1,n)$ and $(n,1)$ are $1$ instead of $0$. $$    \begin{bmatrix}  0 & 1 &  &  &   &  & 1 \\ 1 & 0 & 1 & & &  & \\  & 1 & 0 & 1 &   &  & \\ &  & 1 & 0 &   &  & \\  &   &   &   & \ddots  &   &   \\  &  &  &  &   & 0 & 1\\1 &  &  &  &  & 1 & 0   \end{bmatrix}_{n} .   $$
3. Let $\mathbb{1}_{k,l}$ and $\mathbb{0}_{k,l}$ denote the $k\times l$ matrix with all entries $1$ and $0$ respectively. Then the adjacency matrix of $K_{m,n}$ with the given labelling is $$  \begin{bmatrix}  \mathbb{0}_{m\times m} & \mathbb{1}_{m\times n}\\ \mathbb{1}_{n\times m} & \mathbb{0}_{n\times n}  \end{bmatrix} . $$ ^7a4846
4. The adjacency matrix of $K_{n}$ under any labelling is $\mathbb{1}_{n\times n}-I_{n}$, i.e. $$  \begin{bmatrix}  0 & 1 & 1 & \cdots   & 1 & 1\\ 1 & 0 & 1 & \cdots  & 1 & 1\\ 1 & 1 & 0 & \cdots  &   1 & 1\\ \vdots  & \vdots  & \vdots  & \ddots  & \vdots  & \vdots \\1 & 1 & 1 & \cdots  & 0 & 1\\ 1 & 1 & 1 & \cdots  & 1 & 0  \end{bmatrix}.  $$

---

### Problem 2

Without computing the matrix directly, find $A^3$ where $A$ is the adjacency matrix of $K_4$.

##### Solution

The $(i,j)$-th entry of $A^{k}$ is the number of $k$-walks between $v_{i}$ and $v_{j}$. In $K_{4}$ since all vertices look alike, it suffices to look at the number of $3$-walks from a vertex to itself and to another vertex.

A $3$-walk to itself cannot come back until the end, so both middle vertices have to be different, chosen in $3\times2=6$ ways. For $3$-walks between two vertices, say $v_{1}$ and $v_{4}$, the possible walks are as follows: $$  \begin{array}{cc c c c c c } 
v_{1}v_{2}v_{1}v_{4} & v_{1}v_{2}v_{3}v_{4} & v_{1}v_{3}v_{1}v_{4} & v_{1}v_{3}v_{2}v_{4} \\ v_{1}v_{4}v_{1}v_{4} & v_{1}v_{4}v_{2}v_{4} & v_{1}v_{4}v_{3}v_{4}.
\end{array} $$
Therefore we see that $$  A^{4}= \begin{pmatrix}  6 & 7 & 7 & 7\\7 & 6 & 7 & 7\\7 & 7 & 6 & 7\\7 & 7 & 7 & 6  \end{pmatrix} . $$

---

### Problem 3

If $A$ is the adjacency matrix for the graph $G$, show that the $(j, j)$ entry of $A^2$ is the degree of $v_j$.

##### Solution

The $(j,j)$-th entry of $A^{2}$ is the number of $2$-walks from $v_{j}$ to itself. Any such walk has to be of the form $v_{j}uv_{j}$ where $u$ is adjacent to $v_{j}$. Therefore there are exactly $\mathrm{deg}(v_{j})$ many such walks.

---

### Problem 4

Let $A$ be the adjacency matrix of the graph $G$.
1. Show that the number of triangles that contain $v_{j}$ is $\frac{1}{2}[A^{3}]_{j,j}$.
2. Prove that the number of triangles in $G$ is $\frac{1}{6}\mathrm{Tr}(A^{3})$.

##### Solution

1. We know that $[A^{3}]_{j,j}$ is the number of walks of the form $v_{j}uwv_{j}$. We see that $u\ne v_{j}$, $w\ne v_{j}$, and $u\ne w$ due to adjacency constraints. So each of these walks correspond to a triangle. Each triangle corresponds to two such walks: $v_{j}uwv_{j}$ and $v_{j}wuv_{j}$. Therefore the number of triangles containing $v_{j}$ is $\frac{1}{2}[A^{3}]_{j,j}$.
2. Each triangle contains three vertices. Each vertex is present in $\frac{1}{2}[A^{3}]_{j,j}$ triangles. So each triangle is counted thrice in the sum $\frac{1}{2}\mathrm{Tr}(A^{3})$, once by each of its vertices. Therefore the total number of triangles is $\frac{1}{6}\mathop{\operatorname{Tr}}(A^{3})$.

---

### Problem 5

Find the $(1, 5)$ entry of $A^{2009}$ where $A$ is the adjacency matrix of $C_{10}$ and where the vertices of $C_{10}$ are labeled consecutively around the cycle.

##### Solution

Notice that $C_{10}$ is bipartite. The claim is that from $v_{1}$ to $v_{5}$ there is no walk of odd length. If there was one, we concatenate it with the walk $v_{1}v_{3}v_{3}v_{4}v_{5}$, of length $4$, so the resulting walk is closed and of odd length. This [[HHM;CGT 1.1.2#Problem 6|implies]] that there must be an odd cycle in $C_{10}$, which is impossible.

---

### Problem 6

Prove theorem 1.9.

Let $G$ be a connected graph on vertices $v_{1},\dots,v_{n}$ with adjacency matrix $A$.
1. If $k\in \mathbb{N}$ is smallest such that the $j$-th row (or column) of $S_{k}=I+A+\cdots+A^{k}$ has no zeroes, then $\mathrm{ecc}_{G}(v_{j})=k$.
2. If $r\in \mathbb{N}$ is smallest such that all entries of some row (or column) of $S_{r}$ are nonzero then $\mathrm{rad}(G)=r$.
3. If $m\in \mathbb{N}$ is smallest such that all entries of $S_{m}$ are nonzero then $\mathrm{diag}(G)=m$.

##### Solution

**Lemma.** *In a connected graph $G$ with vertices $V(G)=\left\{ v_{1},\dots,v_{n} \right\}$, if $p$ is the smallest power such that $(A^{p})_{ij}\ne 0$ then $d(v_{i},v_{j})=p$.*
*Proof.* The premises say that there is a $v_{i}$-$v_{j}$ walk of length $p$, and there is no shorter walk. This walk is necessarily a path, since every walk contains a (shorter) path. As a result the shortest path between $v_{i}$ and $v_{j}$ has length $p$, do $d(v_{i},v_{j})=p$.

1. The given premises suggest that from $v_{j}$ to every other vertex of $G$ there is some path of length at most $k$. Therefore $\mathrm{ec c}_{G}(v_{j})\leq k$. Moreover, there is some $i\ne j$ such that $(S_{k-1})_{i,j}=0$, so necessarily $k$ is the least power such that $(A^{k})_{i,j}\ne 0$. Therefore $d(v_{i},v_{j})=k$, so $\mathrm{ec c}_{G}(v_{j})\geq k$. This shows that $\mathrm{ec c}_{G}(v_{j})=k$.
2. The given premises suggest that there is $j\in \left\{ 1,\dots,n \right\}$ such that the $j$-th row of $S_{r}$ does not have a zero, so $\mathop{\mathrm{ec c}}_{G}(v_{j})\leq r$. Moreover, since $r$ is the smallest such exponent, we have $\mathop{\mathrm{ec c}}_{G}(v_{j})=r$. For any $i\in \left\{ 1,\dots,n \right\}$, the $i$-th column of $S_{r-1}$ contains a zero, so $\mathop{\mathrm{ec c}}_{G}(v_{i})\geq r$. Therefore $v_{j}$ has the least eccentricity of all vertices, so $v_{j}$ is in the centre of $G$ and $$  \mathop{\mathrm{rad}}(G) =r.  $$
3. The given premises suggest that $\mathop{\mathrm{ecc}}(v)\leq m$ for all $v\in V(G)$, i.e. $\mathop{\mathrm{diam}}(G)\leq m$. And there are some $i\ne j\in \left\{ 1,\dots,n \right\}$ such that $(S_{m-1})_{i,j}=0$, so necessarily $$\mathop{\mathrm{diam}}(G) \geq d(v_{i},v_{j})\geq m,$$
   therefore $\mathop{\mathrm{diam}}(G)=m$.

---

### Problem 7

Use theorem 1.9 to design an algorithm to determine the centre of a graph.

##### Solution

Consider the following algorithm, given a connected finite simple graph $G$ with adjacency matrix $A$ under enumeration $v_{1},\dots ,v_{n}$ of vertices.
1. Let $k=0$. Define $S_{0}=I_{n}$.
	1. If $G$ is complete, declare centre $V(G)$.
	2. Else, increase $k$ to $1$.
2. Define $S_{k}=S_{k-1}+A^{k}$.
	1. If $S_k$ has completely nonzero columns, let $C\subseteq V(G)$ be the indices of all columns of $S_{k}$ which have only nonzero entries. Declare centre $C$.
	2. Else every column of $S_{k}$ has a zero entry. Go to step 2.

This algorithm terminates because since $G$ is connected, $S_{n}$ must have only non-zero entries. Also, it returns the correct centre because by theorem 1.9, it stops at $k=\mathop{\mathrm{rad}}(G)$, and the vertices whose corresponding columns are completely nonzero witness the radius of $G$, hence constitute the centre of $G$.

---

### Problem 8

The graph $G$ has adjacency matrix $A$ and distance matrix $D$. Prove that if $A= D$, then $G$ is complete.

##### Solution

For a connected graph $G$, the only off-diagonal entries in the adjacency matrix $A$ are from $\left\{ 0,1 \right\}$ and in the distance matrix $D$, the off-diagonal entries are from $\mathbb{N}$. If $A=D$ then all off-diagonal entries are from $\left\{ 0,1 \right\}\cap \mathbb{N}=\left\{ 1 \right\}$, i.e. all off-diagonal entries are $1$, so the graph $G$ is complete.

---

### Problem 9

Give the distance matrices for the graphs in Exercise 1. You should create these matrices directly — it is not necessary to use the method described in the section.

##### Solution

1. In a path $P_{n}$ with [[#Problem 1|aforementioned]] vertex enumeration, we know that $$   d(v_{i},v_{j}) = \lvert i-j \rvert ,  $$
   so the distance matrix is of the form $$  \begin{bmatrix}  0 & 1 & 2 & \cdots  & n-2 & n-1\\ 1 & 0 & 1 & \cdots  & n-3 & n-2\\ 2 & 1 & 0 & \cdots  & n-4 & n-3\\ \vdots  & \vdots  & \vdots  & \ddots  & \vdots  & \vdots \\ n-2 & n-3 & n-4 & \cdots  & 0 & 1\\ n-1 & n-2 & n-3 & \cdots  & 1 & 0  \end{bmatrix} . $$
2. In a cycle $C_{n}$ with given enumeration, the distance is given by $$  d(v_{i},v_{j}) = \min\left\{ \lvert i-j \rvert , n-\lvert i-j \rvert  \right\}.  $$
3. Similar to the [[#^7a4846|adjacency matrix]], let $\mathbb{1}_{m\times n}$ denote $m\times n$ matrices with all entires $1$. Then the required distance matrix is given by $$  \begin{bmatrix}  2(\mathbb{1}_{m\times m}-I_{m}) & \mathbb{1}_{m\times n}\\ \mathbb{1}_{n\times m} & 2(\mathbb{1}_{n\times n}-I_{n})  \end{bmatrix}  . $$
4. The adjacency matrix and the distance matrix are the [[#Problem 8|same]].

---