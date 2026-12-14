---
aliases:
  - Hamiltonian Paths and Cycles
---
### Problem 1

Solve the Icosian game.

##### Solution

Not today.

---

### Problem 2

Prove that if $G$ is Hamiltonian, then $G$ is $2$-connected.

##### Solution

Suppose $G$ is Hamiltonian and we have a cycle $C\subseteq G$ with $V(G)=V(C)$. Suppoose we remove a vertex $v$ from $G$. Then we have a path $C-v$ tracing $G-v$, so $G-v$ is connected. Therefore $G$ is $2$-connected.

---

### Problem 3

Prove Theorem 1.23.

*Let $G$ be a graph of order $n \ge 3$. If $\mathop{\operatorname{deg}}(x) + \mathop{\operatorname{deg}}(y) \geq n$ for all pairs of nonadjacent vertices $x$ and $y$, then $G$ is Hamiltonian.*

##### Solution

First we show that $G$ is connected. For if it was disconnected, and $x$ and $y$ were vertices in distinct components of orders $n_{1}$ and $n_{2}$, say, then $$  \mathop{\operatorname{deg}}(x) +\mathop{\operatorname{deg}}(y) \leq n_{1}-1+n_{2}-1\leq n-2<n.  $$
Now, consider a maximal path $P$ in $G$, of length $p$, say, and let its vertices be $v_{1},\dots,v_{p}$ in order. Being a maximal path, $N(v_{1})\subseteq V(P)$ and $N(v_{2})\subseteq V(P)$. We form a cycle on these vertices $V(P)$. If $v_{1}v_{p}$ is an edge in $G$, then we obtain the cycle $C$. Otherwise we claim that there is $j\in \left\{ 1,\dots,p-1 \right\}$ such that $v_{j}\in N(v_{p})$ and $v_{j+1}\in N(V_{1})$. For each neighbour $v_{i}\in N(v_{p})$ of $v_{p}$ if $v_{i+1}$ was not a neighbour of $v_{1}$, then $v_{i+1}\not\in N[v_{i}]$ since $i+1\ne 1$. This implies that the mapping $v_{i}\mapsto v_{i+1}$ from $N(v_{p})$ is an injection into $V(P)\setminus N[v_{1}]$. Therefore $$  \lvert N(v_{p})  \rvert \leq \lvert V(P) \setminus N[v_{1}]  \rvert =\lvert V(P)  \rvert -\lvert N(v_{1})  \rvert-1 ,   $$
since $N(v_{1})\subseteq V(P)$. Therefore $$  n\leq \mathop{\operatorname{deg}}(v_{1}) +\mathop{\operatorname{deg}}(v_{p}) = \lvert N(v_{1})  \rvert + \lvert N(v_{p})  \rvert \leq \lvert V(P)  \rvert -1 \leq \lvert V(G)  \rvert -1 =n-1,  $$
which is impossible. ($\rightarrow\leftarrow$)

Therefore again we obtain a cycle, in this case $C=v_{1}Pv_{j}v_{p}Pv_{j+1}v_1$. Now suppose for the sake of contradiction that $$\left\{ v_{1},\dots,v_{p} \right\}=V(C)=V(P)\ne V(G),$$
i.e. there is some vertex $w\in V(G)\setminus V(C)$. Since $G$ is connected, there is a path $P'$ connecting $w$ and $C$. Choosing the first vertex $v_{i}$ common in $P'$ and $C$, we obtain a path $wP'v_{i}Cv_{i+1}$, which is a strictly longer path than $P$. ($\rightarrow\leftarrow$)
Therefore $V(C)=V(G)$ is necessary and $C$ is a Hamiltonian cycle in $G$, making $G$ Hamiltonian.

---

### Problem 4

Give the connectivity and independence number of the Petersen graph.

##### Solution

We choose the following drawing of the Petersen graph, and call $\langle v_{1},\dots,v_{5} \rangle$ the *inner star* and $\langle u_{1},\dots,u_{5} \rangle$ the *outer ring* of the graph.

Notice that the graph is $3$-regular, so the connectivity is at most $3$. We show that the connectivity is $3$. If we remove two vertices $u$ and $v$, consider the following cases:
1. If both $u$ and $v$ are on the outer ring, then the inner star is intact and the rest of the vertices of the outer ring are connected via the inner star.
2. Similarly, if both $u$ and $v$ are on the inner star then the outer ring is intact and the rest of the vertices of the inner star are connected via the outer ring.
3. If $u$ is on the inner star and $v$ on the outer ring, then the rest of the outer ring and the rest of the inner star are connected and there is at least one edge between them so they are connected to each other.

Either way, the graph reamins connected after removing any two vertices, so the connectivity of the Petersen graph is $3$.

Now we show that the independence number is $4$. Firstly, it is at least $4$ because $\left\{ v_{2},v_{5},u_{3}, u_{4} \right\}$ is independent. Now, we consider the following:
1. No three vertices on the outer ring form an independent set, since the outer ring is a $5$-cycle.
2. Simiarly the inner star is a $5$-cycle and no three vertices form an independent set.
3. Any subset of an independent set is independent.

Therefore we conclude that any independent set can contain at most two vertices from the outer ring and at most two vertices from the inner star, so it can have at most four vertices, and the independence number of the Petersen graph is $4$.

---

### Problem 5

**Prove or disprove:** The independence number of a bipartite graph is equal to the cardinality of one of its partite sets.

##### Solution

---

### Problem 6

Prove that if $G$ is of order $n$ and is regular, then $\alpha(G) \leq n/2$.

##### Solution

The only $1$-regular graph is $K_{2}$, and $\alpha(K_{2})=1=2/2$. Let $G$ be $r$-regular with $r\geq 2$. Suppose for the sake of contradition there is some independent set $X\subseteq V(G)$ with $\lvert X \rvert> n/2$. Let $Y$ be the rest of the vertices, i.e. $Y\coloneqq V(G)\setminus X$. Consider the procedure of listing all neighbours of each $x\in X$ with repetitions. We double-count the legnth of this list. 
1. Since $G$ is $r$-regular, each vertex in $X$ contributes $r$ entries of the list and since there are more than $n /2$ vertices in $X$, the length of the list is strictly greater than $\frac{nr}{2}$.
2. Since $G$ is $r$-regular, each vertex of $Y$ is counted $r$ times in the list, once for each of its $r$ neighbours, and there are less than $n /2$ vertices in $Y$, so the length of the list is strictly less than $\frac{nr}{2}$.
- So the length of the list is both less than and greater than $\frac{nr}{2}$. ($\rightarrow\leftarrow$)

Therefore the assumption is false and any independent set has at most $n/2$ vertices, so $$  \alpha(G) \leq \frac{n}{2}.  $$

---

### Problem 7

Prove that each of the $18$-vertex graphs in Figure 1.65 is $2$-connected, claw-free and nontraceable.

##### Solution

Some elaborate casebash will do.

---

### Problem 8

For any graph $G$, prove that the line graph $L(G)$ is claw-free.

##### Solution

Consider the claw as a subgraph of some $L(G)$, i.e. let $\hat{e}$, $\hat{e}_{1}$, $\hat{e}_{2}$, and $\hat{e}_{3}$ be four vertices with edges $\hat{e}\hat{e}_{1}$, $\hat{e}\hat{e}_{2}$, and $\hat{e}\hat{e}_{3}$ in the line graph, such that the vertices correspond to edges $e$, $e_{1}$, $e_{2}$, $e_3$ in the graph $G$. Let $e=uv$. Then $e$ is adjacent to $e_{1}$, $e_{2}$, $e_{3}$ at the vertices $u$ and $v$, i.e. $$  \left\{ e\cap e_{1}, e\cap e_{2}, e\cap e_3 \right\}\subseteq \left\{ u,v \right\}.  $$
By the pigeonhole principle we can say that at least two $e_{i}$ edges are adjacent to each other, without loss of generality, $e\cap e_{1}=e\cap e_{2}=u$. Therefore $\hat{e}_{1}\hat{e}_{2}$ is an edge in $L(G)$, so the subgraph induced by the claw is not the claw. Therefore $L(G)$ is claw-free.

---

### Problem 9

Let $G$ be a $K_3$-free graph. Prove that its complement $\overline{G}$ is claw-free.

##### Solution

We use the contrapositive. If $\overline{G}$ has the claw as an induced subgraph, say given by $v,v_{1},v_{2},v_{3}$ and edges $vv_{1}$, $vv_{2}$, $vv_{3}$, then we see that $\overline{G}$ does not contain the edges $v_{1}v_{2}$, $v_{2}v_{3}$, $v_{3}v_{1}$. Therefore $K_{3}=v_{1}v_{2}v_{3}$ is a subgraph of $G$, and since it is complete it is an induced subgraph of $G$.

---

### Problem 10

Let $G$ be a graph and let $S$ be a nonempty subset of $V (G)$.
1. Prove that if $G$ is Hamiltonian, then $G-S$ has at most $\lvert S \rvert$ connected components.
2. Prove that if $G$ is traceable, then $G-S$ has at most $\lvert S \rvert+ 1$ connected components.

##### Solution

1. Take the Hamiltonian cycle $C$ in $G$. Removing $1$ vertex gives us a path tracing all other vertices, so $G$ still has $1$ component. If we remove another vertex, then it would be a terminal vertex of the path, in which case the number of components does not change, or it could disconnect $C$. Similarly, at any stage, removing one vertex change increase the number of components of $C$ by at most $1$, so $C-S$ has at most $\lvert S \rvert$ components. Therefore $G-S$ can also have at most $\lvert S \rvert$ components, since edges of $C$ are present in $G$.
2. Consider the Hamiltonian path $P$ in $G$. By the same argument as before, removing $\lvert S \rvert$ vertices from this path results in at most $\lvert S \rvert+1$ components of $P-S$. Therefore $G-S$ also has at most $\lvert S \rvert+1$ components.

---

### Problem 11

Prove that if $G$ is Eulerian, then $L(G)$ is Hamiltonian.

##### Solution

Since a trail does not repeat its edges, mapping these edges to the line graph gives us a path in the line graph. Similarly, a closed trail, i.e. a circuit gives us a closed path, i.e. a cycle in the line graph. If the circuit is Eulerian, then it covers all edges in $G$, i.e. the corresponding cycle covers all vertices in $L(G)$, hencee is a Hamiltonian cycle. Therefore, if $G$ has an Eulerian circuit then $L(G)$ has a Hamiltonian cycle.

---

### Problem 12

Let $G=K_{n_{1},n_{2}}$.
1. Find conditions on $n_1$ and $n_2$ that characterize the traceability of $G$.
2. Find conditions that characterize the Hamiltonicity of $G$.

##### Solution

---

### Problem 13

Let $n$ be a positive energy.
1. Show that $K_{n,2n,3n}$ is Hamiltonian.
2. Show that $K_{n,2n,3n+1}$ is not Hamiltonian.

---
