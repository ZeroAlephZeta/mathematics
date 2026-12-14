---
aliases:
  - Kuratowski’s Theorem
---
### Problem 1

Prove that a graph $G$ is planar if and only if every subdivision of $G$ is planar.

##### Solution

**Lemma.**

($\quad\Longrightarrow\quad$) If $G$ is planar, then any subdivision involves replacing an edge with a path. But we can place the image of the path exactly on the image of the edge. This can be proven by induction. The resulting graph remains planar since we construct one planar representation from another.

($\quad\Longleftarrow\quad$) Suppose every subdivision of $G$ is planar. We retrieve one edge at a time. Identify the path corresponding to that edge, and *remove all the images of the vertices from the path's image*.

---

### Problem 2

Use Kuratowski’s Theorem to prove that the Petersen graph (Figure 1.63) is nonplanar.

##### Solution

Contains a subdivision of $K_{3,3}$ somehow. idk i cant see

---

### Problem 3

### Problem 4

Determine all multipartite graphs that are planar.

##### Solution

Take the multipartite graph $K_{r_{1},\dots,r_{n}}$. If $n\geq 5$, then it contains $K_{1,1,1,1,1}\cong K_{5}$ as a subgraph, hence is not planar. If there are $r_{i},r_{j}\geq 3$ then $K_{r_{1},\dots,r_{n}}$ contains $K_{3,3}$ as a subgraph, hence is not planar. Therefore we see that it must be of the form $$  K_{r_{1},r_{2},r_{3},r_{4}}  $$
with a bunch of other restrictions. Reduces to a case bash. See the rest of it throught [here](https://math.stackexchange.com/a/564125/1607483).

---