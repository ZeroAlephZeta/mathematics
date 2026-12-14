---
aliases:
  - Euler’s Formula and Beyond
---
### Problem 1

Suppose $G$ is a connected planar graph of order $24$, and it is regular of degree $3$. How many regions are in a planar representation of $G$?

##### Solution

There are $24$ vertices, and $\frac{24\times 3}{2}=36$ edges. So the number of faces must be $$  36-24+2= 14.  $$

---

### Problem 2

Let $G$ be a connected planar graph of order less than $12$. Prove $\delta(G) \leq4$.

##### Solution

The number of edges is bounded by $q \leq 3n-6$. On the other hand if every vertex has degree $5$ or more, then the number of edges would be $q\geq \frac{5n}{2}$.
For that to happen we need $$  \begin{flalign} &  & \frac{5n}{2} & \leq 3n-6 &  \\ & \implies & 5n & \leq 6n-12 &\\ & \implies & n & \geq 12,&  \end{flalign}  $$
which is contradictory to what is given. ($\rightarrow\leftarrow$)

---

### Problem 3

Prove that Euler’s formula fails for disconnected graphs.

##### Solution

Take the empty graph on two vertices. Two vertices, no edges and one face. Even worse, each connected component increases the residual $2$ by $1$.

---

### Problem 4

Let $G$ be a connected, planar, $K_3$-free graph of order $n \ge3$. Prove that $G$ has no more than $2n-4$ edges.

##### Solution

Given that $G$ is planar and $K_{3}$ is not a subgraph of $G$, we see that in any planar representation of $G$, the bounding number $b(R)$ is at least $4$ for any region $R$. Therefore we obtain the inequality $$  \begin{flalign} &  & 4r & \leq \sum_{R \text{ region}} b(R)   \leq 2q & \\ & \implies  &  q & \geq 2(q-n+2) &\\  & \implies  & q  & \leq 2n-4 . \end{flalign}   $$
So indeed there can be at most $2n-4$ edges.

---

### Problem 5

Prove that there is no bipartite planar graph with minimum degree at least $4$.

##### Solution

Since $\delta(G)\geq 4$, we can say that $$  2q = \sum_{v\in V(G) }\mathop{\operatorname{deg}}(v) \geq 4n.   $$
Since the graph is bipartite, there is no odd cycle, and as a result in any planar representation, $b(R)\geq 4$ for any region $R$. Therefore we have the inequality $$  \begin{flalign}  &  & 4r & \leq \sum_{R\text{ region}} b(R) \leq 2q & \\  & \implies  & q & \leq 2n-4  & \\  & \implies  & 2n & \leq q\leq 2n-4,  \end{flalign}    $$
which gives us the contradiction. ($\rightarrow\leftarrow$)


---

### Problem 6

Let $G$ be a planar graph with $k$ components. Prove that $$n-q + r = 1 + k.$$

##### Solution

We induct on $k$. This is the Euler formula when $k=1$. Suppose it holds for some $k\in \mathbb{N}$. We in particular note that since the formula holds for any planar representation, if it happens that one component is contained inside some region bounded by another component, we can bring the internal component out the exterior region without changing $r$, since the other quantities do not change and the equation remains valid. 

Consider a graph with $k+1$ components, and choose a planar representation. Let $n,q,r$ have usual meanings. Pick any component. Say it has the corresponding quantities $n_{1},q_{1},r_{1}$, and say the rest of the graph has $n_{2},q_{2},r_{2}$. Notice that $$  n_{1}+n_{2}=n\quad \text{and}\quad q_{1}+q_{2}=q.  $$
Since the graph is planar, the images of the edges and vertices cannot intersect, but it is possible that some components of $G$ are entirely contained inside some other component. In particular if there is some component whose image is contained in some region bounded by the component we chose, then isolate this system and bring that internal component out to the exterior region. This does not change $r_{1}$ or $r_{2}$. Do the same if the chosen component is contained in some region bounded by another component.

Now that all no components are inside each other, notice that the chosen component and the rest of the graph share the exterior region. Therefore $$  r_{1}+r_{2} = r+1.  $$
Now we use the induction hypothesis to get that $$  \begin{cases}  n_{1}-q_{1}+r_{1}=2 & \\ n_{2}-q_{2}+r_{2}=1+k  \end{cases}  $$
So we have $$  \underbrace{ (n_{1}+n_{2}) }_{ n } - \underbrace{ (q_{1}+q_{2}) }_{ q } + \underbrace{ (r_{1}+r_{2}) }_{ r+1 } = 3+k,  $$
and therefore $$  n-q+r = 1+ (k+1) .  $$

---

### Problem 7

Let $G$ be of order $n \ge11$. Show that at least one of $G$ and $\overline{G}$ is nonplanar.

##### Solution

We use the contrapositive. If both are planar then $$  \binom{n}{2} = q_{1}+q_{2}\leq 2(3n-6) = 6n-12.  $$
This implies that $n^{2}-13n+24\leq 0$. Then $n$ can be at most the greatest root of this quadratic, $$  n\leq n_{\mathrm{max}}= \frac{13+\sqrt{ 169-4\times 24 }}{2} < \frac{13+\sqrt{ 169- 88 }}{2} = 11.  $$

---

### Problem 8

Show that the average degree ([[HHM;CGT 1.3.2#Problem 11|see]] Exercise 11 in Section 1.3.2) of a planar graph is less than six.

##### Solution

If the graph $G$ is planar then $$  \mathop{\mathrm{avgde g}}(G) = \frac{1}{\lvert V(G)  \rvert }\sum_{v\in V(G) }\mathop{\operatorname{deg}}(v ) = \frac{2\lvert E(G)  \rvert}{\lvert V(G)   \rvert  } = 2 \left( \frac{3n-6}{n} \right) < 6.    $$

---

### Problem 9

Prove that the converse of Theorem 1.33 is not true.

*If $G$ is a planar graph with $n \ge 3$ vertices and $q$ edges, then $q \le 3n−6$. Furthermore, if equality holds, then every region is bounded by three edges.*

##### Solution

We know that $K_{3,3}$ is not planar. But $$  9= \lvert E(K_{3,3})  \rvert \leq 3\lvert V(K_{3,3})  \rvert -6 = 12.  $$

---

### Problem 10

Find a $4$-regular planar graph [with triangular regions](https://math.stackexchange.com/a/3723721/1607483), and prove that it is unique.

##### Solution

Since the regions are triangular we immediately see the equations $$  q=3n-6\quad \text{and}\quad 2q=4n.  $$
This gives us that $n=6$ and $q=12$. Now we can say that there is a unique graph like this, since there is a unique $1$-regular graph on $6$ vertices, namely three disjoint $K_{2}$'s. Since the complement of this graph is unique and exists, this graph also exists. The proof is due to [Sophie Swett](https://math.stackexchange.com/a/3328232/1607483).

---

### Problem 11

A planar graph $G$ is called _maximal planar_ if the addition of any edge to $G$ creates a nonplanar graph.
1. Show that every region of a maximal planar graph is a triangle.
2. If a maximal planar graph has order $n$, how many edges and regions does it have?

##### Solution

1. If there is no bound region then the graph is a tree. Nothing to be done if it is $K_{2}$. Otherwise, adding any suitable edge is very easy. If the graph is not a tree, and there is some region which is not triangular, then we can add any diagonal and triangulate it, while still keeping the graph planar. In either case, the graph was not maximally planar to begin with.
2. If a maximal planar graph has order $n$ then the number of edges is $q=3n-6$ and the number of regions is $3n-6-n+2=2n-4$. $$  q= 3(n-2) \quad \text{and}\quad r=2(n-2) .  $$

---