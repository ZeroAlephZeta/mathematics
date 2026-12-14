---
aliases:
  - The Bridges of Königsberg
---
### Problem 1

In the context of Euler’s letter sequences, prove that
1. if a land mass L is connected to $5$ bridges, then L will occur $3$ times in any representation of a route that crosses all of the bridges once;
2. if a land mass L is connected to $n$ bridges, where $n$ is odd, then L will occur $\frac{n+1}{2}$ times in any representation of a route that crosses all of the bridges once.

##### Solution

Proving part (2) is sufficient. Indeed that vertex appears only when we are traversing some edges incident to it. When traversing, since there are an odd number of edges to cover, we either start at this vertex and do not come back to it in the end, or we do not start at this vertex, but end the walk by visiting it. In the middle, every time we enter the vertex by one edge, we leave via another edge. That counts $\frac{n-1}{2}$ occurrences and one extra initial or terminal occurrence, so a total of $\frac{n+1}{2}$.

---

### Problem 2

An eighth bridge was built in Königsberg — an additional bridge joining land masses B and C. Did this addition make the desired route possible? Prove your answer.

##### Solution

Yes. $$  \boxed{ \text{DCABACBDA}  } $$

----

### Problem 3

### Problem 4

