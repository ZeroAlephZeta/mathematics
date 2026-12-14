---
aliases:
  - Section 23
  - Connected spaces
---
### Problem 1

Let $\mathcal{T}$ and $\mathcal{T}'$ be two topologies on $X$, and let $\mathcal{T'}\supseteq \mathcal{T}$ be finer. What does the connectedness of one space imply about that of the other?

##### Solution

If $(X,\mathcal{T'})$ is connected then so is $(X,\mathcal{T})$. But the converse is not true. [[Mu;Topo 23#^71e207|Viz.]]
This is because if $(A,B)$ is a separation in $\mathcal{T}$ then $A,B\in \mathcal{T'}$ as well and similarly all other properties carry over to the finer topology, making it disconnected too.

---

### Problem 2

Let $\{ A_{n} \}$ be a sequence of connected subspaces of $X$ such that $A_{n}\cap A_{n+1}\ne \emptyset$ for all $n\in \mathbb{N}$. Show that $\bigcup_{n\in \mathbb{N}}A_{n}$ is connected.

##### Solution

Suppose for the sake of contradiction that there is a separation of $\bigcup_{n}A_{n}$, say $(U,V)$. Then let $m_{1},m_{2}\in \mathbb{N}$ be the least indices such that $A_{m_{1}}\subseteq U$ and $A_{m_{2}}\subseteq V$. These must exist because neither of $U$ or $V$ can be empty, and each connected subspace $A_{n}$ is contained in one of them. Therefore there is some $n\in \mathbb{N}$ with $m_{1}\le n<m_{2}$ such that $A_{n}\subseteq U$ and $A_{n+1}\subseteq V$. But $$  A_{n}\cap A_{n+1}\ne\emptyset \quad\text{whereas}\quad U\cap V=\emptyset,  $$
which is impossible. ($\rightarrow\leftarrow$)

---

### Problem 3

Let $\{ A_{\alpha} \}$ be a collection of connected subspaces of $X$, and let so be $A$, such that $A\cap A_{\alpha}\ne\emptyset$ for all $\alpha\in\Lambda$. Then show that $\bigcup_{\alpha}A_{\alpha}\cup A$ is connected.

##### Solution

Suppose for the sake of contradiction that there is a separation $(U,V)$. Without loss of generality, suppose $A\subseteq U$. Then since $V\ne\emptyset$, there is $\lambda\in\Lambda$ such that $A_{\lambda}\subseteq V$, but then $A\cap A_{\lambda}\ne\emptyset$ whereas $U\cap V=\emptyset$. ($\rightarrow\leftarrow$)

---

### Problem 4

Show that an infinite space $X$ is connected in the finite complement topology. 

##### Solution

In the finite complement topology, all non-trivial closed sets are necessarily finite and non-trivial open sets are necessarily infinite. Therefore there cannot be any non-trivial clopen set and the space is connected.

---

### Problem 5

A space is ***Totally disconnected*** if its only connected subspaces are singleton. Show that a space with discrete topology is totally disconnected. Is the converse true?

##### Solution

The discrete topology is totally disconnected since for any subset is open, any partition of any non-singleton subspace is formed by clopen sets, and the subspace is disconnected. 
A totally disconnected space need not have the discrete topology, e.g. $\mathbb{Q}$ in the subspace topology of $\mathbb{R}$.

---

### Problem 6

Let $A\subseteq X$, and let $C$ be a connected subspace of $X$ that intersects both $A$ and $X\setminus A$. Show that $C$ intersects $\partial A$.

##### Solution

(Partial contrapositive) Suppose $C$ does not intersect $\partial A$. Then $$  C=(C\cap A)\cup (C\cap A^\mathrm{c}) = (C\cap (\partial A)^\mathrm{c}\cap A)\cup (C\cap (\partial A^\mathrm{c})^\mathrm{c}\cap A^\mathrm{c}) = (C\cap A^{\circ})\cup (C\cap (A^\mathrm{c})^{\circ}), $$ both sets open in $C$, non-empty, and disjoint. Therefore $C$ is disconnected.

---

### Problem 7

^71e207

Is the space $\mathbb{R}_{\ell}$ connected? Justify.

##### Solution

The lower limit topology on $\mathbb{R}$ is not connected because $\mathbb{R}^{-}$ and $[0,\infty)$ are both open, and partition $\mathbb{R}$.

---

### Problem 8

Determine whether or not $\mathbb{R}^{\omega}$ is connected in the metric topology.

##### Solution



---

### Problem 9

Let $A\subset X$ and $B\subset Y$. If $X,Y$ are connected, show that $(X\times Y)\setminus(A\times B)$ is connected as well.

##### Solution



---

### Problem 10

Let $\{ X_{\alpha} \}$ be a family of connected spaces indexed by $\Lambda$. Define the product space $X:=\prod_{\alpha}X_{\alpha}$ and let $\mathbf{a}:=(a_{\alpha})$ be any fixed point in $X$.
1. Given any finite $J\subseteq\Lambda$, show that the subspace $X_{J}\subseteq X$ defined to have points $\mathbf{x}=(x_{\alpha})$ such that for all $\alpha\in J$, $x_{\alpha}=a_{\alpha}$. Show that $X_{J}$ is connected.
2. Show that the union $$  Y:= \bigcup_{J\subseteq \Lambda}X_{J}  $$
is connected. 
3. Show that $X=\overline{Y}$, and conclude that $X$ is connected.

##### Solution



---

### Problem 11

Let $\pi:X\to Y$ be a quotient map. Show that if $Y$ is connected and each $\pi ^{-1}\{ y \}$ is a connected subspace of $X$, then $X$ is connected.

##### Solution



---

### Problem 12

Let $Y\subseteq X$ and let both $X$, $Y$ be connected. If $(A,B)$ is a separation of $X\setminus Y$, then show that $Y\cup A$ and $Y\cup B$ are both connected.

##### Solution



---

