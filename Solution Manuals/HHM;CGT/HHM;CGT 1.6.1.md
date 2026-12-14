---
aliases:
  - Definitions
---
### Problem 1

Find the chromatic number of each of the following graphs. Explain your answers completely.
1. Trees.
2. Bipartite graphs.
3. Complete multipartite graphs, $K_{r_1,r_2,\dots,r_t}$.
4. The Petersen Graph.
5. The graph in Figure 1.86, called the Birkhoff Diamond.
6. The graphs of the regular polyhedra in Figure 1.82.

##### Solution

1. Trees are bipartite therefore $2$-colourable.
2. Bipartite if and only if $2$-colourable.
3. If $t$ partite sets are there then $t$-colourable, and not $(t-1)$-colourable.

----

### Problem 2

### Problem 3

### Problem 4

Prove that adding an edge to a graph increases its chromatic number by at most one.

##### Solution

Suppose we add a new edge $e=uv$ to a graph $G$. If $u$ and $v$ had different colours then nothing needs to be changed and the chromatic number remains the same. Otherwise, we have to change the colour of one vertex. Choose the one with the lower degree. If $\mathop{\operatorname{deg}}(u)<\Delta(G)$ or $\mathop{\operatorname{deg}}(v)<\Delta(G)$ then the colour of $u$ can be changed to some colour already present in the graph while keeping the colouring proper. Otherwise if $\mathop{\operatorname{deg}}(u)=\mathop{\operatorname{deg}}(v)=\Delta(G)$ then we introduce a new colour, and the chromatic number is increased by $1$.

---

### Problem 5

Prove that a graph $G$ of order at least two is bipartite if and only if it is $2$-colorable.

##### Solution

($\quad\Longrightarrow\quad$) Suppose $G$ is bipartite. Colour one partite set $A$ and the other $B$. This is a proper colouring since no two vertices with the same colour i.e. in the same partite set have an edge connecting them in $G$.

($\quad\Longleftarrow\quad$) Suppose $G$ is $2$-colourable. Consider the set of vertices of each colour, and call them the partite sets. There is no edge between two vertices of the same colour, i.e. in the same partite set. Therefore $G$ is bipartite.

---

### Problem 6

A graph $G$ is called *$k$-critical* if $\chi(G) = k$ and $\chi(G-v) < k$ for each vertex $v$ of $G$.
1. Find all $1$-critical and $2$-critical graphs.
2. Give an example of a $3$-critical graph.
3. If $G$ is $k$-critical, then show that $G$ is connected.
4. If $G$ is $k$-critical, then show that $\delta(G) \geq k−1$.
5. Find all of the $3$-critical graphs. \[**Hint:** Use part (4).\]

##### Solution

1. Firstly, $1$-critical is easy. It has to be an empty graph to have $\chi(G)=1$ and $\chi(G-v)<1$ is not even possible. So the only such graph is $K_{1}$. Secondly, if the resulting graph $G-v$ is $1$-colourable then it is empty. If there is an edge ($K_{2}$) in $G$ and there are more vertices than two, then we can remove a vertex outside this $K_{2}$ and the graph would not be $1$-colourable. But if there are no edges in the graph (empty) then $\chi(G)=1\ne 2$. Therefore the only such $G$ is $K_{2}$.
2. Notice that $K_{n}$ is always $n$-critical.
3. We make an observation that if $H$ is any component of $G$ then $\chi(H)\leq \chi(G)$, so $$  \chi(G) = \max_{\underset{ \text{component} }{ H\subseteq G }} \chi(H) .  $$
   So if $G$ is critical and has two or more components then we consider a component with maximum chromatic number. Removing a vertex from any other component will not reduce the chromatic number of this particular component, so $\chi(G-v)=\chi(G)$ if $v$ is any vertex not in this maximally chromatic component. ($\rightarrow\leftarrow$) So $G$ must have only one component, i.e. has to be connected.
4. If $G$ is $k$-critical and has a vertex $v$ with $\mathop{\operatorname{deg}}(v)\leq k-2$ then consider a $(k-1)$-colouring of $G-v$. Now we add back $v$ and see that the neighbours of $v$ have used at most $k-2$ colours, so we can use at least one remaining colour for $v$ and get a $(k-1)$-colouring of $G$.
5. The proof is due to [Bob Krueger](https://math.stackexchange.com/a/2369771/1607483). If $G$ is $3$-critical then $G$ must contain an odd cycle, since it is not $2$-colourable. Consider an odd-cycle $C$ in $G$ of smallest length. Then $C$ is an induced subgraph of $G$, since otherwise any edge joining two vertices in $C$ would break $C$ into an even-cycle and a smaller odd-cycle. Notice that $\chi(C)=3$, so at least $3$ colours is needed for $C$ inside $G$. If $G$ has any vertex which is not on $C$, removing that vertex does not change the chromaticity of $C$. So $\chi(G-v)\geq \chi(C)=3$ since $C$ is still an induced subgraph of $G-v$. ($\rightarrow\leftarrow$)

---