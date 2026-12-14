---
aliases:
  - Definitions and Examples
---
### Problem 1

### Problem 2

### Problem 3

Explain why embedding a graph in a plane is essentially the same as embedding a graph on a sphere.

##### Solution

Since we are dealing with only finite simple graphs, in any embedding of a graph in a plane, the image of the graph can be bounded in a disc, which can be projected (reverse stereographic) up to the surface of a sphere.

Given any embedding of a graph on a sphere, find a point on the sphere not in the image of the graph. The image is compact hence closed, so there is an open disc around this point disjoint from the graph's image. Use stereographic projection from this point. The exterior of said disc is now a closed disc in the plane containing the graph's image.

---

### Problem 4

Write a nice proof of the fact that every tree is planar.

##### Solution

*Every angle can be subdivided into any number of equal angles.*

Time issue. Would write later.

---

### Problem 5

Draw a planar graph in which every vertex has degree exactly $5$.

##### Solution

----

### Problem 6

Suppose that $e$ is a bridge of a planar graph $G$. Prove that $e$ does not bound a region in any planar representation of $G$.

##### Solution

We only focus on the component of $G$ containing $e$. Choose any planar representation of $G$. Let $G-e$ have the representation inherited from $G$. Since $e$ is a bridge, $G-e$ has two components, that can be enclosed by separate discs, which can be sufficiently deformed to have the image of $e$ outside both discs. The exterior of these discs is contained in the exterior region of the graph $G-e$. The edge $e$ being in this region implies that this region is on both sides of $e$ locally, and therefore $e$ does not bound any region.

---

### Problem 7

### Problem 8

If planar graphs $G_{1}$ and $G_{2}$ each have $n$ vertices, $q$ edges, and $r$ regions, must the graphs be isomorphic? Justify your answer with a proof or a counterexample.

##### Solution

Let $G_{1}$ be the $5$-cycle $C_{5}$. Let $G_{2}$ be $K_{3}$ with a tail of two vertices.

---