---
aliases:
  - Bounds on Chromatic Number
---
### Problem 1

Recall that $\mathop{\mathrm{avgde g}}(G)$ denotes the average degree of vertices in $G$. Prove or give a counterexample to the following statement. $$\chi(G) \leq 1 + \mathop{\mathrm{avgde g}}(G).$$

##### Solution

We construct a counterexample.
Consider a $K_{m}$ with $n$ rays going out from each vertex. Call this graph $G$. Then $$  \mathop{\mathrm{avgde g}}(G) = \frac{m\overbrace{ (n+m-1) }^{ \text{each vertex in }K_{m} } +\overbrace{ mn }^{ \text{rays} }}{mn+m} = \frac{2n+m-1}{n+1}= 2+ \frac{m-3}{n+1}.  $$
Note that $\chi(G)=m$ and if $m>3$ then $n$ can be made arbitrarily large such that $m-3<n+1$, which implies that $$  \chi(G) =m\geq 4 > 3 + \frac{m-3}{n+1} = 1+ \mathop{\mathrm{avgde g}}(G) .  $$

----

### Problem 2

If $G$ is the graph in Figure 1.92, prove that $\chi(G) = 6$ and $\omega(G) = 5$.

##### Solution

---

### Problem 3

Determine a necessary and sufficient condition for a graph to have a $2$-colorable line graph.

##### Solution

We show that $L(G)$ is $2$-colourable if and only if every component of $G$ is a path or an even-cycle.

($\quad\Longrightarrow\quad$) Suppose the line graph $L(G)$ is $2$-colourable, i.e. bipartite and, for the sake of contradiction, that $G$ has a component $G'$ which is not a path or an even-cycle. If $\Delta(G')\geq 3$ then to the vertex $v\in V(G')$ witnessing $\Delta(G')$ let edges be $e_{1},\dots,e_{3}$ be incident. The corresponding vertices $\hat{e}_{1}$, $\hat{e}_{2}$, and $\hat{e}_{3}$ form a $K_{3}$ in $L(G)$, since all three $e_{i}$ are adjacent to each other. ($\rightarrow\leftarrow$) So $\Delta(G')\leq 2$. If $G'$ contains a cycle $C$ and another vertex $v$ not on this cycle $C$ then there cannot be any path from $v$ to $C$ because that would force a vertex $u$ on $C$ to have degree $3$. ($\rightarrow\leftarrow$) So if $G'$ has a cycle then it is a cycle itself. If $G'$ is an odd cycle then its line graph $L(G')$ is also an odd-cycle which is not bipartite. ($\rightarrow\leftarrow$) If $G'$ is acyclic then having $\Delta(G')\leq 2$ implies that $G'$ is a path. So $G'$ is either an even-cycle or a path. That is to say that every component of $G$ is an even-cycle or a path.

($\quad\Longleftarrow\quad$) Suppose every component of $G$ is either an even-cycle or a path. The line graph of a path $P_{n}$ is another path $P_{n-1}$. The line graph of every cycle is itself. Moreover the line graphs of the components of $G$ form the components of $L(G)$. Therefore the components of $L(G)$ are even-cycles or paths, i.e. bipartite, making $L(G)$ bipartite, i.e. $2$-colourable.

---

### Problem 4

Recall that $\tau(G)$ denotes the number of vertices in a detour path (a longest path) of $G$, prove that $\chi(G)\leq \tau(G)$.

##### Solution

---

### Problem 5

Prove that the only graph $G$ of order $n$ for which $\chi(G) = n$ is $K_n$.

##### Solution

This lovely proof is due to [Paddling Ghost](https://math.stackexchange.com/a/1135725/1607483).

Given that $\chi(G)=n$, there is no $(n-1)$-colouring of $G$. Choose an $n$-colouring of $G$. Let $C_{i}$ be the set of vertices of $G$ of the $i$-th colour. We form a graph $\mathcal{G}$ with $V(\mathcal{G})=\left\{ C_{1},\dots,C_{n} \right\}$, and say that $C_{i}C_{j}\in E(\mathcal{G})$ (with $i\ne j$) is an edge in $\mathcal{G}$ if and only if there are $u\in C_i$ and $v\in C_{j}$ such that $uv\in E(G)$.

If $\mathcal{G}$ is not complete, and there is no edge between $C_{p}$ and $C_{q}$ then consider a new colouring of $G$ where every vertex of $C_{i}$ has the $i$-th colour if $i\ne p$ and every vertex of $C_{p}$ has the colour $q$. Clearly this is a proper colouring of $G$, since if there is any edge $uv$ in $G$ where $u$ and $v$ are of the same colour, then their colour has to be $q$, and since it is not possible that $u,v\in C_{p}$ and $u,v\in C_{q}$ then it is necessary that $u\in C_{p}$ and $v\in C_{q}$ (or the other way), but that would result in the edge $C_{p}C_{q}$ in $\mathcal{G}$. ($\rightarrow\leftarrow$) So we have a new colouring of $G$, and notice that this colouring does not use the colour $p$, so it is an $(n-1)$-colouring of $G$. ($\rightarrow\leftarrow$)

This gives us the final contradiction, and therefore $\mathcal{G}$ has to be complete. Each edge of $G$ results in a unique edge of $\mathcal{G}$, so $G$ has to least as many edges as $\mathcal{G}$, so $\lvert E(G) \rvert\geq \binom{n}{2}$.

On this we apply the data that $G$ has order $n$, and conclude that $G$ is complete.

---

### Problem 6

Prove that for any graph $G$ of order $n$ we have $$  \frac{n}{\alpha(G) }\leq \chi(G) \leq n+1-\alpha(G) .  $$
\[ Note that $\alpha$ is the *independence number* of $G$. \]

##### Solution

Given any $k$-colouring of $G$, let $C_{i}\subseteq V(G)$ be the vertices with the $i$-th colour. Notice that $$  V(G) = \coprod_{i=1} ^{k}C_{i}. $$
Now notice that for any $C_{i}$, between any two vertices in $C_{i}$ there is no edge, so each $C_{i}$ is an independent set, so $\lvert C_{i} \rvert\leq\alpha(G)$. Therefore we see that $$  n = \sum_{i=1}^{k} \lvert C_{i} \rvert \leq  \sum_{i=1}^{k} \alpha(G) = k\alpha(G) .  $$
This is true for every colouring, so is definitely true for the colouring witnessing $\chi(G)$. Therefore $$  \chi(G) \geq \frac{n}{\alpha(G) }.  $$
For the other inequality, choose any set $S\subseteq V(G)$ witnessing $\alpha(G)$. Give it one colour, since there are no edges between vertices in $S$. To each of the remaining $n-\alpha(G)$ vertices, give a different colour. This gives us a proper colouring of $G$ and we have used $1+(n-\alpha(G))$ colours. Therefore $$  \chi(G) \leq n+1-\alpha(G) .  $$

---

### Problem 7

If $G$ is bipartite, prove that $\omega(\overline{G})=\chi(\overline{G})$.

##### Solution

---

### Problem 8

Prove that for any graph $G$ of order $n$ we have $$  \begin{flalign}  & (1)  & \chi(G) \chi(\overline{G})  & \geq n, & \\ & (2)& \chi(G) +\chi(\overline{G}) &\geq 2\sqrt{ n }. &      \end{flalign}  $$

##### Solution

1. Let $p\coloneqq\chi(G)$ and $q\coloneqq\chi(\overline{G})$. Take a $p$-colouring of $G$ and $q$-colouring of $\overline{G}$. These are two functions $f:V(G)\to \left\{ 1,\dots,p \right\}$ and $g:V(\overline{G})\to \left\{ 1,\dots,q \right\}$. Since $V(G)=V(\overline{G})$, we obtain from these a function $$  h: V(G) \to \left\{ 1,\dots ,p  \right\}\times \left\{ 1,\dots ,q \right\}\cong \left\{ 1,\dots ,pq \right\}, $$
   by the universal property of products. This function $h$ gives us a $pq$ colouring of $K_{n}$, because if we have $x\ne y$ with $h(x)=h(y)$ then $f(x)=f(y)$ so $xy\not\in G$ but also $g(x)=g(y)$ so $xy\not\in \overline{G}$. ($\rightarrow\leftarrow$) Now we conclude that $$  n = \chi(K_{n}) \leq pq= \chi(G) \chi(\overline{G}) .  $$
2. We apply the AM-GM inequality to get that $$  \chi(G) +\chi(\overline{G}) \geq 2\sqrt{ \chi(G) \chi(\overline{G})  }\geq 2\sqrt{ n }.  $$

---