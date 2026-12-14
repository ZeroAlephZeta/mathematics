---
aliases:
  - Spanning Trees
---
### Problem 1

Prove that every connected graph contains at least one spanning tree.

##### Solution

We induct on the size given a fixed order. If the connected graph $G$ is acyclic, then it is its own spanning tree. Otherwise $G$ contains a cycle $C$. Let $e$ be an edge in $C$. Clearly, $G-e$ is still connected with same order but smaller size, so it has a spanning tree $T$. Since $T$ and $G$ have the same order, we conclude that $T$ is a spanning tree of $G$ as well.

---

### Problem 2

Prove that a graph is a tree if and only if it is connected and has exactly one spanning tree.

##### Solution

($\quad\Longrightarrow\quad$) Suppose $G$ is a tree of order $n$. Then it is connected and acyclic. Clearly, $G$ is a spanning tree of itself. For another spanning tree $T$ of $G$ then since $T$ has the same order $n$, it also has $n-1$ edges, and since $E(T)\subseteq E(G)$, and $\lvert E(T) \rvert=\lvert E(G) \rvert=n$, we conclude that $E(T)=E(G)$, i.e. $T=G$.

($\quad\Longleftarrow\quad$) Suppose $G$ is connected and has only one spanning tree. If $G$ contains cycles, then remove edges until exactly one cycle remains. This cycle has at least three edges, and removing any one of them gives us a spanning tree. That means $G$ has at least three distinct spanning trees. ($\rightarrow\leftarrow$) So $G$ has to be acyclic as well, hence a tree.

---

### Problem 3

Let $G$ be a connected graph with $n$ vertices and at least $n$ edges. Let $C$ be a cycle of $G$. Prove that if $T$ is a spanning tree of $G$, then $\overline{T}$, the complement of $T$, contains at least one edge of $C$.

##### Solution

If $\overline{T}$ contains none of the edges of $C$ then $T$ contains all edges of $C$, and therefore $T$ contains the cycle $C$. ($\rightarrow\leftarrow$)

---

### Problem 4

Let $G$ be connected, and let $e$ be an edge of $G$. Prove that $e$ is a bridge if and only if it is in every spanning tree of $G$.

##### Solution

($\quad\Longrightarrow\quad$) Suppose $e=uv$ is a bridge in $G$, and let $T$ be a spanning tree of $G$. Clearly, the edge $e$ is the only $u$-$v$ path in $G$, and since $T$ is connected there is a $u$-$v$ path in $T$, which is also a $u$-$v$ path in $G$, so that path is necessarily the edge $e$, so $T$ contains the edge $e$.

($\quad\Longleftarrow\quad$) Suppose every spanning tree of $G$ contains the edge $e$. If $e$ is not a bridge then $G-e$ is still connected and $V(G-e)=V(G)$. Therefore any spanning tree of $G-e$ is also a spanning tree of $G$, but no spanning tree of $G-e$ contains $e$, so there is some spanning tree of $G$ that does not contains $e$.

----

### Problem 5

Using Kruskal’s algorithm, find a minimum weight spanning tree of the graphs in Figure 1.44. In each case, determine (with proof) whether the minimum weight spanning tree is unique.

---

### Problem 6

Prim’s algorithm provides another method for finding minimum weight spanning trees.

**Prim’s Algorithm**

Given: A connected, weighted graph $G$.
1. Choose a vertex v, and mark it.
2. From among all edges that have one marked end vertex and one unmarked end vertex, choose an edge e of minimum weight. Mark the edge e, and also mark its unmarked end vertex.
3. If every vertex of G is marked, then the set of marked edges forms a minimum weight spanning tree. If not, repeat step (2).

Use Prim’s algorithm to find minimum weight spanning trees for the graphs in Figure 1.44. As you work, compare the stages to those of Kruskal’s algorithm.

##### Solution

---

### Problem 7

Give an example of a connected, weighted graph $G$ having 
1. a cycle with two identical weights, which is neither the smallest nor the largest weight in the graph, and
2. a unique minimum weight spanning tree which contains exactly one of these two identical weights.

##### Solution

---