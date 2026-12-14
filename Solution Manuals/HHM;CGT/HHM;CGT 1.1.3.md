---
aliases:
  - Special Types of Graphs
---
### Problem 1

For $n \geq 1$, prove that $K_n$ has $\frac{n(n−1)}2$ edges.

##### Solution

If there are $n$ vertices there are $\binom{n}{2}$ pairs of distinct vertices, so that many possible edges.

---

### Problem 2

If $K_{r_1,r_2}$ is regular, prove that $r_1 = r_2$.

##### Solution

Let $A$ and $B$ be the two partite sets, of order $r_{1}$ and $r_{2}$ respectively. Any vertex in $A$ has degree $r_{2}$ and any vertex in $B$ has order $r_{1}$. If $K_{r_{1},r_{2}}$ is regular then $r_{1}=r_{2}$.

---

### Problem 3

Determine whether $K_4$ is a subgraph of $K_{4,4}$. If yes, then exhibit it. If no, then explain why not.

##### Solution

We know that $K_{4}$ contains $K_{3}$, an odd cycle, whereas $K_{4,4}$ does not have odd cycles.

---

### Problem 4

Determine whether $P_4$ is an induced subgraph of $K_{4,4}$. If yes, then exhibit it. If no, then explain why not.

##### Solution

If we consider a $P_{4}$ in $K_{4,4}$, say $abcd$. Then $K_{4,4}$ being complete bipartite, it is necessary that $a$ is adjacent to both $b$ and $d$ in $K_{4,4}$. But $ad$ is not an edge in this $P_{4}$. So $P_{4}$ cannot be an induced subgraph in $K_{4,4}$.

---

### Problem 5

List all of the unlabeled connected subgraphs of $C_{34}$.

##### Solution

If $G$ is a connected cyclic subgraph of $C_{34}$, then each vertex of $G$ has to have degree two, and for any vertex $v\in V(C_{34})\setminus V(G)$, the neighbours of $v$ cannot have degree two in $G$, so by induction all vertices have to be outside $G$. ($\rightarrow\leftarrow$)
So the only cyclic subgraph $C_{34}$ is itself. Therefore any proper subgraph has to be acyclic, so any connected proper subgraph $T$ of $C_{34}$ is a tree. Moreover, since $\Delta(T)\leq 2$, $T$ is necessarily a path. The paths on $C_{34}$ are of any length from $1$ to $33$. So the connected subgraphs of $C_{34}$ are $P_{i}$ with $i\in \left\{ 1,\dots,33 \right\}$.

---

### Problem 6

The concept of complete bipartite graphs can be generalized to define the *complete multipartite graph* $K_{r_1,r_2,\dots,r_k}$ . This graph consists of $k$ sets of vertices $A_1, A_2,\dots, A_k$, with $\lvert A_i \rvert= r_i$ for each $i$, where all possible “interset edges” are present and no “intraset edges” are present. Find expressions for the order and size of $K_{r_1,r_2,\dots,r_k}$.

##### Solution

The order of $K_{r_{1},\dots,r_{k}}$ is of course given by $$  n\coloneqq r_{1}+\cdots +r_{k}.  $$
Each vertex in $A_{i}$ has $n-r_{i}$ neighbours, and since each edge is counted twice, we have the size $$  \sum_{i=1}^{k} \frac{r_{i}(n-r_{i}) }{2} = \frac{1}{2}\left[ n^{2}-\sum_{i=1}^{k} r_{i}^{2} \right] .  $$

---

### Problem 7

The _line graph_ $L(G)$ of a graph $G$ is defined in the following way: the vertices of $L(G)$ are the edges of $G$, $V (L(G)) = E(G)$, and two vertices in $L(G)$ are adjacent if and only if the corresponding edges in $G$ share a vertex.
2. Find the complement of $L(K_5)$.
3. Suppose $G$ has $n$ vertices, labeled $v_1, \dots,v_n$, and the degree of vertex $v_{i}$ is $r_{i}$. Let $m$ denote the size of $G$, so $r_1 +r_2 +\cdots+r_n = 2m$. Find formulas for the order and size of $L(G)$ in terms of $n$, $m$, and the $r_{i}$.

##### Solution

---

### Problem 8

Prove that if graphs $G$ and $H$ are isomorphic, then their complements $\overline{G}$ and $\overline{H}$ are also isomorphic.

##### Solution

Two vertices are adjacent to $G$ if and only if their images are adjacent in $H$. This is equivalent to saying that two vertices are not adjacent in $G$, i.e. adjacent in the complement of $G$ if and only if they are not adjacent in $H$, i.e. adjacent in the complement of $H$.

---

### Problem 9

### Problem 10

