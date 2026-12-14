---
prev: "[[Ru;PMA 1]]"
next: "[[Ru;PMA 3]]"
aliases:
  - Chapter 2
  - Basic Topology
---
### Problem 1
Prove that the empty set is a subset of every set.

##### Solution

---

### Problem 2
A complex number $z$ is said to be algebraic if there are integers $a_{0},\ldots ,a_{n}$, not all zero, such that
$$
a_{0}z^{n} + a_{1}z^{n - 1} + \dots +a_{n - 1}z + a_{n} = 0.
$$
Prove that the set of all algebraic numbers is countable. Hint: For every positive integer $N$ there are only finitely many equations with
$$
n + |a_0| + |a_1| + \dots +|a_n| = N.
$$

##### Solution

---

### Problem 3
Prove that there exist real numbers which are not algebraic.

##### Solution

---

### Problem 4
Is the set of all irrational real numbers countable?

##### Solution

---

### Problem 5
Construct a bounded set of real numbers with exactly three limit points.

##### Solution

---

### Problem 6
Let $\mathbb{E}^{\prime}$ be the set of all limit points of a set $\mathbb{E}$. Prove that $\mathbb{E}^{\prime}$ is closed. Prove that $\mathbb{E}$ and $\overline{\mathbb{E}}$ have the same limit points. (Recall that $\overline{\mathbb{E}} = \mathbb{E}\cup \mathbb{E}^{\prime}$.) Do $\mathbb{E}$ and $\mathbb{E}^{\prime}$ always have the same limit points?

##### Solution

---

### Problem 7
Let $\mathbf{A}_1,\mathbf{A}_2,\mathbf{A}_3,\ldots$ be subsets of a metric space.
(a) If $\mathbf{B}_{\mathrm{n}} = \bigcup_{\mathrm{i} = 1}^{\mathrm{n}}\mathbf{A}_{\mathrm{i}}$ prove that $\overline{\mathbf{B}}_{\mathrm{n}} = \bigcup_{\mathrm{i} = 1}^{\mathrm{n}}\overline{\mathbf{A}}_{\mathrm{i}}$ for $\mathrm{n} = 1,2,3,\ldots$
(b) If $\mathbf{B} = \bigcup_{\mathrm{i} = 1}^{\infty}\mathbf{A}_{\mathrm{i}}$ prove that $\overline{\mathbf{B}}\supset \bigcup_{\mathrm{i} = 1}^{\infty}\overline{\mathbf{A}}_{\mathrm{i}}$.
Show, by an example, that this inclusion can be proper.

##### Solution

---

### Problem 8
Is every point of every open set $\mathrm{E}\subset \mathbb{R}^{2}$ a limit point of $\mathrm{E}$? Answer the same question for closed sets in $\mathbb{R}^{2}$.

##### Solution

---

### Problem 9
Let $\mathrm{E}^{\circ}$ denote the set of all interior points of a set $\mathrm{E}$. [See Definition 2.18(e); $\mathrm{E}^{\circ}$ is called the interior of $\mathrm{E}$.]
(a) Prove that $\mathrm{E}^{\circ}$ is always open.
(b) Prove that $\mathrm{E}$ is open if and only if $\mathrm{E}^{\circ} = \mathrm{E}$.
(c) If $\mathrm{G}\subset \mathrm{E}$ and $\mathrm{G}$ is open, prove that $\mathrm{G}\subset \mathrm{E}^{\circ}$.
(d) Prove that the complement of $\mathrm{E}^{\circ}$ is the closure of the complement of $\mathrm{E}$.
(e) Do $\mathrm{E}$ and $\overline{\mathrm{E}}$ always have the same interiors?
(f) Do $\mathrm{E}$ and $\mathrm{E}^{\circ}$ always have the same closures?

##### Solution

---

### Problem 10
Let $\mathbf{X}$ be an infinite set. For $\mathrm{p}\in \mathrm{X}$ and $\mathrm{q}\in \mathrm{X}$, define
[CODE BLOCK BEGIN]
(Equation placeholder from PDF: equation[[393, 379, 598, 421]])
[CODE BLOCK END]

Prove that this is a metric. Which subsets of the resulting metric space are open? Which are closed? Which are compact?

##### Solution

---

### Problem 11
For $\mathbf{x}\in \mathbb{R}^{1}$ and $\mathbf{y}\in \mathbb{R}^{1}$, define
$$
\mathrm{d}_{1}(\mathbf{x},\mathbf{y}) = (\mathbf{x} - \mathbf{y})^{2},
$$
$$
\mathrm{d}_{2}(\mathbf{x},\mathbf{y}) = \sqrt{|\mathbf{x} - \mathbf{y}|},
$$
$$
\mathrm{d}_{3}(\mathbf{x},\mathbf{y}) = |\mathbf{x}^{2} - \mathbf{y}^{2}|,
$$
$$
\mathrm{d}_{4}(\mathbf{x},\mathbf{y}) = |\mathbf{x} - 2\mathbf{y}|,
$$
$$
\mathrm{d}_{5}(\mathbf{x},\mathbf{y}) = \frac{|\mathbf{x} - \mathbf{y}|}{1 + |\mathbf{x} - \mathbf{y}|}.
$$
Determine, for each of these, whether it is a metric or not.

##### Solution

---

### Problem 12
Let $\mathrm{K}\subset \mathbb{R}^{1}$ consist of $0$ and the numbers $1 / \mathrm{n}$ for $\mathrm{n} = 1,2,3,\ldots$ Prove that $\mathrm{K}$ is compact directly from the definition (without using the Heine-Borel theorem).

##### Solution

---

### Problem 13
Construct a compact set of real numbers whose limit points form a countable set.

##### Solution

---

### Problem 14
Give an example of an open cover of the segment $(0,1)$ which has no finite subcover.

##### Solution

---

### Problem 15
Show that Theorem 2.36 and its Corollary become false (in $\mathbb{R}^{1}$, for example) if the word "compact" is replaced by "closed" or by "bounded".

##### Solution

---

### Problem 16
Regard $\mathrm{Q}$, the set of all rational numbers, as a metric space, with $\mathrm{d}(\mathrm{p},\mathrm{q}) = |\mathrm{p} - \mathrm{q}|$. Let $\mathrm{E}$ be the set of all $\mathrm{p}\in \mathrm{Q}$ such that $2< \mathrm{p}^{2}< 3$. Show that $\mathrm{E}$ is closed and bounded in $\mathrm{Q}$, but that $\mathrm{E}$ is not compact. Is $\mathrm{E}$ open in $\mathrm{Q}$?

##### Solution

---

### Problem 17
Let $\mathrm{E}$ be the set of all $\mathbf{x}\in [0,1]$ whose decimal expansion contains only the digits $4$ and $7$. Is $\mathrm{E}$ countable? Is $\mathrm{E}$ dense in $[0,1]$? Is $\mathrm{E}$ compact? Is $\mathrm{E}$ perfect?

##### Solution

---

### Problem 18
Is there a nonempty perfect set in $\mathbb{R}^{1}$ which contains no rational number?

##### Solution

---

### Problem 19
(a) If $A$ and $B$ are disjoint closed sets in some metric space $X$, prove that they are separated.
(b) Prove the same for disjoint open sets.
(c) Fix $\mathfrak{p}\in \mathbb{X},\delta >0,$ define $A$ to be the set of all $\mathfrak{q}\in \mathbb{X}$ for which $\mathrm{d}(\mathfrak{p},\mathfrak{q})< \delta$, define $B$ similarly, with $>$ in place of $<$. Prove that $A$ and $B$ are separated.
(d) Prove that every connected metric space with at least two points is uncountable. Hint: Use (c).

##### Solution

---

### Problem 20
Are closures and interiors of connected sets always connected? (Look at subsets of $\mathbb{R}^{2}$.)

##### Solution

---

### Problem 21
Let $A$ and $B$ be separated subsets of some $\mathbb{R}^{k}$, suppose $\mathbf{a}\in \mathbf{A},\mathbf{b}\in \mathbf{B}$, and define
$$
\mathbf{p}(\mathbf{t}) = (1 - \mathbf{t})\mathbf{a} + \mathbf{t}\mathbf{b}
$$
for $\mathbf{t}\in \mathbb{R}^{1}$. Put $\mathbf{A}_{0} = \mathbf{p}^{- 1}(\mathbf{A})$, $\mathbf{B}_{0} = \mathbf{p}^{- 1}(\mathbf{B})$. [Thus $\mathbf{t}\in \mathbf{A}_{0}$ if and only if $\mathbf{p}(\mathbf{t})\in \mathbf{A}$.]
(a) Prove that $\mathbf{A}_{0}$ and $\mathbf{B}_{0}$ are separated subsets of $\mathbb{R}^{1}$.
(b) Prove that there exists $\mathbf{t}_{0}\in (0,1)$ such that $\mathbf{p}(\mathbf{t}_{0})\notin \mathbf{A}\cup \mathbf{B}$.
(c) Prove that every convex subset of $\mathbb{R}^{k}$ is connected.

##### Solution

---

### Problem 22
A metric space is called separable if it contains a countable dense subset. Show that $\mathbb{R}^{k}$ is separable. Hint: Consider the set of points which have only rational coordinates.

##### Solution

---

### Problem 23
A collection $\{V_{\alpha}\}$ of open subsets of $X$ is said to be a base for $X$ if the following is true: For every $\mathbf{x}\in \mathbf{X}$ and every open set $G\subset X$ such that $\mathbf{x}\in \mathbf{G}$ we have $\mathbf{x}\in V_{\alpha}\subset G$ for some $\alpha$. In other words, every open set in $X$ is the union of a subcollection of $\{V_{\alpha}\}$.
Prove that every separable metric space has a countable base. Hint: Take all neighborhoods with rational radius and center in some countable dense subset of $X$.

##### Solution

---

### Problem 24
Let $X$ be a metric space in which every infinite subset has a limit point. Prove that $X$ is separable. Hint: Fix $\delta >0$ and pick $\mathbf{x}_{1}\in X$. Having chosen $\mathbf{x}_{1},\ldots ,\mathbf{x}_{j}\in X$ choose $\mathbf{x}_{j + 1}\in X$ if possible, so that $\mathrm{d}(\mathbf{x}_{i},\mathbf{x}_{j + 1})\geq \delta$ for $\mathbf{i} = 1,\ldots ,\mathbf{j}$. Show that this process must stop after a finite number of steps, and that $X$ can therefore be covered by finitely many neighborhoods of radius $\delta$. Take $\delta = 1 / \mathfrak{n}$ ($\mathfrak{n} = 1,2,3,\ldots$), and consider the centers of the corresponding neighborhoods.

##### Solution

---

### Problem 25
Prove that every compact metric space $K$ has a countable base, and that $K$ is therefore separable. Hint: For every positive integer $\mathfrak{n}$, there are finitely many neighborhoods of radius $1 / \mathfrak{n}$ whose union covers $K$.

##### Solution

---

### Problem 26
Let $X$ be a metric space in which every infinite subset has a limit point. Prove that $X$ is compact. Hint: By Exercises 2.23 and 2.24, $X$ has a countable base. It follows that every open cover of $X$ has a countable subcover $\{G_{\mathfrak{n}}\}, \mathfrak{n} = 1,2,3,\ldots$ If no finite subcollection of the $\{G_{\mathfrak{n}}\}$ covers $X$, then the complement $\mathbb{F}_{\mathfrak{n}}$ of $G_{1}\cup \dots \cup G_{\mathfrak{n}}$ is nonempty for each $\mathfrak{n}$, but $\bigcap_{n = 1}^{\infty}\mathbb{F}_{\mathfrak{n}}$ is empty. If $E$ is a set which contains a point from each $\mathbb{F}_{\mathfrak{n}}$, consider a limit point of $E$, and obtain a contradiction.

##### Solution

---

### Problem 27
Define a point $\mathfrak{p}$ in a metric space $X$ to be a condensation point of a set $E\subset X$ if every neighborhood of $\mathfrak{p}$ contains uncountably many points of $E$.
Suppose $E\subset \mathbb{R}^{k}$, $E$ is uncountable, and let $\mathbb{P}$ be the set of all condensation points of $E$. Prove that $\mathbb{P}$ is perfect and that at most countably many points of $E$ are not in $\mathbb{P}$. In other words, show that $\mathbb{P}^{\mathrm{c}}\cap E$ is at most countable. Hint: Let $\{V_{\mathfrak{n}}\}$ be a countable base of $\mathbb{R}^{k}$, let $W$ be the union of those $V_{\mathfrak{n}}$ for which $E\cap V_{\mathfrak{n}}$ is at most countable, and show that $\mathbb{P} = W^{\mathrm{c}}$.

##### Solution

---

### Problem 28
Prove that every closed set in a separable metric space is the union of a (possibly empty) perfect set and a set which is at most countable. (Corollary: Every countable closed set in $\mathbb{R}^{k}$ has isolated points.) Hint: Use Exercise 2.27.

##### Solution

---

### Problem 29
Prove that every open set in $\mathbb{R}^{1}$ is the union of an at most countable collection of disjoint segments. Hint: Use Exercise 2.22.

##### Solution

---

### Problem 30
Imitate the proof of Theorem 2.43 to obtain the following result: If $\mathbb{R}^{k} = \bigcup_{n = 1}^{\infty}\mathbb{F}_{n}$, where each $\mathbb{F}_{n}$ is a closed subset of $\mathbb{R}^{k}$, then at least one $\mathbb{F}_{n}$ has a nonempty interior. Equivalent statement: If $\mathbb{G}_{n}$ is a dense open subset of $\mathbb{R}^{k}$ for $n = 1,2,3,\ldots$, then $\bigcap_{n = 1}^{\infty}\mathbb{G}_{n}$ is not empty (in fact, it is dense in $\mathbb{R}^{k}$). (This is a special case of Baire's theorem; see Exercise 3.22 for the general case.)

##### Solution

---