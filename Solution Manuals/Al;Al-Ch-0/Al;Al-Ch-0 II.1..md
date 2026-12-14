---
aliases:
  - Section 1
---
### Problem 1

Write a careful proof that every group is the group of isomorphisms of a groupoid. In particular, every group is the group of automorphisms of some object in some category. 

##### Solution

---

### Problem 2

Consider the 'sets of numbers' listed in §1.1, and decide which are made into groups by conventional operations such as $+$ and $\cdot$. Even if the answer is negative (for example, $(\mathbb{R}, \cdot)$ is not a group), see if variations on the definition of these sets lead to groups (for example, $(\mathbb{R}^*, \cdot)$ is a group; cf. §1.4). 

##### Solution

---

### Problem 3

Prove that $(gh)^{-1}=h^{-1}g^{-1}$ for all elements $g, h$ of a group $G$. 

##### Solution

---

### Problem 4

Suppose that $g^{2}=e$ for all elements $g$ of a group $G$; prove that $G$ is commutative. 

##### Solution

---

### Problem 5

The 'multiplication table' of a group is an array compiling the results of all multiplications $g \bullet h$:

| | $e$ | $h$ |
|---|---|---|
| **$e$** | $e$ | $h$ |
| **$g$** | $g$ | $g \bullet h$ |

(Here $e$ is the identity element. Of course the table depends on the order in which the elements are listed in the top row and leftmost column.) Prove that every row and every column of the multiplication table of a group contains all elements of the group exactly once (like Sudoku diagrams!). 

##### Solution

---

### Problem 6

Prove that there is only one possible multiplication table for $G$ if $G$ has exactly 1, 2, or 3 elements. Analyze the possible multiplication tables for groups with exactly 4 elements, and show that there are two distinct tables, up to re-ordering the elements of $G$. Use these tables to prove that all groups with $\le 4$ elements are commutative.

(You are welcome to analyze groups with 5 elements using the same technique, but you will soon know enough about groups to be able to avoid such brute-force approaches.) 

##### Solution

---

### Problem 7

Prove Corollary 1.11. 

##### Solution

---

### Problem 8

Let $G$ be a finite group, with exactly one element $f$ of order 2. Prove that $\prod_{g\in G}g=f$. 

##### Solution

---

### Problem 9

Let $G$ be a finite group, of order $n$, and let $m$ be the number of elements $g\in G$ of order exactly 2. Prove that $n-m$ is odd. Deduce that if $n$ is even, then $G$ necessarily contains elements of order 2. 

##### Solution

---

### Problem 10

Suppose the order of $g$ is odd. What can you say about the order of $g^{2}$? 

##### Solution

---

### Problem 11

Prove that for all $g, h$ in a group $G$, $|gh|=|hg|$. (Hint: Prove that $|aga^{-1}|=|g|$ for all $a, g$ in $G$.) 

##### Solution

---

### Problem 12

In the group of invertible $2 \times 2$ matrices, consider

$$ g=\begin{pmatrix}0&-1\\ 1&0\end{pmatrix} , \quad h=\begin{pmatrix}0&1\\ -1&-1\end{pmatrix} . $$

Verify that $|g|=4$, $|h|=3$, and $|gh|=\infty$. 

##### Solution

---

### Problem 13

Give an example showing that $|gh|$ is not necessarily equal to $\text{lcm}(|g|,|h|)$, even if $g$ and $h$ commute. 

##### Solution

---

### Problem 14

As a counterpoint to Exercise 1.13, prove that if $g$ and $h$ commute and $\text{gcd}(|g|,|h|)=1$, then $|gh|=|g||h|$. (Hint: Let $N=|gh|$; then $g^{N}=(h^{-1})^{N}$. What can you say about this element?) 

##### Solution

---

### Problem 15

Let $G$ be a commutative group, and let $g\in G$ be an element of maximal finite order, that is, such that if $h\in G$ has finite order, then $|h|\le|g|$. Prove that in fact if $h$ has finite order in $G$, then $|h|$ divides $|g|$. (Hint: Argue by contradiction. If $|h|$ is finite but does not divide $|g|$, then there is a prime integer $p$ such that $|g|=p^{m}r$, $|h|=p^{n}s$, with $r$ and $s$ relatively prime to $p$ and $m<n$. Use Exercise 1.14 to compute the order of $g^{p^{m}}h^{s}$.) 

##### Solution

---