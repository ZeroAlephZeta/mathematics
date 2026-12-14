---
aliases:
  - Sylvester's problem
---
### Problems 1-4

1. Exhibit an arrangement of six points in the plane that produce exactly three ordinary lines.
2. Exhibit an arrangement of seven points in the plane that produce exactly three ordinary lines.
3. Exhibit an arrangement of eight points in the plane that produce exactly four ordinary lines.
4. Exhibit an arrangement of nine points in the plane that produce exactly six ordinary lines.

---

### Problem 5

Suppose $n\geq 3$ points in the plane do not all lie on the same line. Show that if one joins each pair of points with a straight line, then one must obtain at least $n$ distinct lines.

##### Solution

Enumerate the points $p_{1},\dots,p_{n}$. Draw the line $\ell_{1}: p_{1}p_{2}$. Since not all points are collinear, there is $p_{k_{2}}\not\in \ell_{1}$. Draw $\ell_{2}:p_{2}p_{k_{2}}$. Proceeding accordingly, if we have $\ell_{m-1}$ joining $p_{m-1}$ and $p_{k_{m-1}}$, find $p_{k_{m}}\not\in \ell_{m-1}$ and join $\ell_{m}:p_{m}p_{k_{m}}$. This process terminates when $m=n$, and we see that we have $n$ distinct lines.

---

### Problem 6

We say a set of points $B$ is _separated_ if there exists a positive number $\delta$ such that the distance $d(P, Q)\geq \delta$ for every pair of points $P$ and $Q$ in $B$. Describe an infinite, separated set of points in the plane, not all on the same line, for which no ordinary line exists. What happens if you apply Dijkstra’s algorithm to this set of points?

##### Solution

---

### Problem 7

Repeat [[#Problem 6|problem 6]], if each of the points $(x, y)$ must in addition satisfy $\lvert y \rvert\leq 1$.

##### Solution

---

### Problem 8

Let the set $S$ consist of the point $(0, 0)$, together with all the points in the plane of the form $$  \left( \frac{1}{3k-1},  \frac{1}{3k-1} \right),\quad \left( \frac{-1}{3k-1}, \frac{1}{3k-1} \right) ,\quad \left( 0, \frac{2}{3k-1} \right) ,   $$
where $k$ is an arbitrary integer. Show that every line connecting two points of $S$ must intersect a third point of $S$.

##### Solution

---

### Problem 9

Consider the following collection $T$ of three-element subsets of the seven-element set $S=\left\{ a,b,c,d,e,f,g \right\}$: $$  T= \{\{a, b, c\}, \{a, d, e\}, \{a, f, g\}, \{b, d, f\}, \{b, e, g\}, \{c, d, g\}, \{c,e, f\}\}.  $$
1. Verify that each two-element subset of $S$ is in fact a subset of one of the members of $T$, and that any two distinct sets in $T$ have at most one element in common.
2. Explain how this example is germane to Sylvester’s problem. \[Hint: Try thinking of the elements of $S$ as points, and the elements of $T$ as lines.\]

##### Solution

---