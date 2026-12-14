---
aliases:
  - Counting Trees
---
### Problem 1

Let $T$ be a labeled tree. Prove that the Prüfer sequence of $T$ will not contain any of the leaves’ labels. Also prove that each vertex $v$ will appear in the sequence exactly $\mathop{\operatorname{deg}}(v)−1$ times.

##### Solution

Each tree in Prüfer's algorithm is formed from the previous by removing a leaf. At each step the label added to the sequence is of a vertex which is not a leaf in the present tree, and therefore not a leaf in the original tree. The algorithm stops when all vertices are leaves, i.e. when we are left with $K_{2}$. Therefore the sequence does not contain the label of any leaf.

A vertex's label appears in the sequence only if one of its neighbours is a leaf of some tree obtained from pruning the leaves with the least label. Moreover its label is listed only at the steps where its degree is reduced. The vertex becomes a leaf, i.e. its degree is reduced to $1$ if and only if its label is not listed anymore. Therefore in reducing the degree of said vertex $v$ from $\mathop{\operatorname{deg}}(v)$ to $1$ it is listed $\mathop{\operatorname{deg}}(v)-1$ times in the sequence.

---

### Problem 2

Determine Prüfer sequence.

---

### Problem 3

Draw tree from Prüfer sequence.

---

### Problem 4

Which trees have constant Prüfer sequences?

##### Solution

Suppose a tree has a constant Prüfer sequence. Consider that vertex $v$. At each step, a leaf is removed from the tree, and that leaf is a neighbour of $v$. The process terminates when $v$ and only of of its neighbours remain. Therefore the only trees with a constant Prüfer sequence is a star.

---

### Problem 5

Which trees have Prüfer sequences with distinct terms?

##### Solution

---

### Problem 6

Let $e$ be an edge of $K_n$. Use Cayley’s Theorem to prove that $K_n-e$ has $(n−2)n^{n−3}$ spanning trees.

##### Solution

This proof is due to [EuYu on MSE](https://math.stackexchange.com/a/575178/1607483).

We want to show that the number of spanning trees of $K_{n}$ that contain the edge $e$ is $2n^{n-3}$. Let this number be $k$, which is the same for each edge of $K_{n}$, by symmetry. Each such spanning tree has $n-1$ edges and there are a total of $n^{n-2}$ spanning trees. Also, each edge is contained in $k$ spanning trees and there are $\binom{n}{2}$ edges in $K_{n}$. Therefore, $$  (n-1) n^{n-2} = \binom{n}{2}k,  $$
and therefore $k=2n^{n-3}$.

---

### Problem 7

Use the Matrix Tree Theorem to prove Cayley’s Theorem. \[**Hint:** Look back at the discussion prior to the statement of the Matrix Tree Theorem.\]

##### Solution

We want the determinant of the following $(n-1)\times(n-1)$ matrix: $$  \begin{bmatrix}  n-1 & -1 & \cdots  & -1 \\ -1 & n-1 & \cdots  & -1\\\vdots  & \vdots  & \ddots  & \vdots \\ -1 & -1 & \cdots  & n-1  \end{bmatrix} . $$
This matrix is $nI_{n-1}-\mathbb{1}_{n-1}$. The determinant is the characteristic polynomial of $\mathbb{1}_{n-1}$ evaluated at $n$.

Note that $\mathbb{1}_{n-1}$ is symmetric and has rank $1$, so $x^{n-2}$ divides $\chi_{\mathbb{1}_{n-1}}(x)$. Moreover, $n-1$ is also an eigenvalue corresponding to the vector $(1,\dots,1)$. Therefore we ahve $$  \chi_{\mathbb{1}_{n-1}}(x) = x^{n-2}(x-n+1) .  $$
Therefore the number of labelled spanning trees on $n$ vertices is $\chi_{\mathbb{1}_{n-1}}(n)=n^{n-2}$.

---