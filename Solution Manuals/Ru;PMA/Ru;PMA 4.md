---
prev: "[[Ru;PMA 3]]"
next: "[[Ru;PMA 5]]"
aliases:
  - Chapter 4
  - Continuity
---
### Problem 1
Suppose $f$ is a real function defined on $\mathbb{R}^{1}$ which satisfies
$$
\lim_{h\to 0}\left[\mathrm{f}(\mathrm{x} + \mathrm{h}) - \mathrm{f}(\mathrm{x} - \mathrm{h})\right] = 0
$$
for every $\mathbf{x}\in \mathbb{R}^{1}$. Does this imply that $f$ is continuous?

##### Solution

---

### Problem 2
If $f$ is a continuous mapping of a metric space $X$ into a metric space $Y$, prove that
$$
\mathrm{f}(\overline{\mathrm{E}})\subset \overline{\mathrm{f}(\mathrm{E})}
$$
for every set $\mathbb{E}\subset \mathbb{X}$. ($\overline{E}$ denotes the closure of $E$.) Show, by an example, that $\mathrm{f}(\overline{\mathrm{E}})$ can be a proper subset of $\overline{\mathrm{f}(\mathrm{E})}$.

##### Solution

---

### Problem 3
Let $f$ be a continuous real function on a metric space $X$. Let $Z(f)$ (the zero set of $f$) be the set of all $p \in X$ at which $f(p) = 0$. Prove that $Z(f)$ is closed.

##### Solution

---

### Problem 4
Let $f$ and $g$ be continuous mappings of a metric space $X$ into a metric space $Y$, and let $E$ be a dense subset of $X$. Prove that $f(E)$ is dense in $f(X)$. If $g(p) = f(p)$ for all $p \in E$, prove that $g(p) = f(p)$ for all $p \in X$. (In other words, a continuous function is determined by its values on a dense subset of its domain.)

##### Solution

---

### Problem 5
If $f$ is a real continuous function defined on a closed set $\mathrm{E}\subset \mathbb{R}^{1}$, prove that there exist continuous real functions on $\mathbb{R}^{1}$ such that $\mathrm{g}(\mathrm{x}) = \mathrm{f}(\mathrm{x})$ for all $\mathrm{x}\in \mathrm{E}$. (Such functions $g$ are called continuous extensions of $f$ from $\mathrm{E}$ to $\mathbb{R}^{1}$.) Show that the result becomes false if the word "closed" is omitted. Extend the result to vector-valued functions. Hint: Let the graph of $g$ be a straight line on each of the segments which constitute the complement of $E$ (compare Exercise 2.29). The result remains true if $\mathbb{R}^{1}$ is replaced by any metric space, but the proof is not so simple.

##### Solution

---

### Problem 6
If $f$ is defined on $E$, the graph of $f$ is the set of points $(\mathbf{x},\mathbf{f}(\mathbf{x}))$ for $\mathbf{x}\in \mathbb{E}$. In particular, if $E$ is a set of real numbers and $f$ is real-valued, the graph of $f$ is a subset of the plane.
Suppose $E$ is compact and prove that $f$ is continuous on $E$ if and only if its graph is compact.

##### Solution

---

### Problem 7
If $\mathrm{E}\subset \mathrm{X}$ and if $f$ is a function defined on $X$, the restriction of $f$ to $E$ is the function $g$ whose domain of definition is $E$, such that $\mathrm{g}(\mathrm{p}) = \mathrm{f}(\mathrm{p})$ for $\mathrm{p}\in \mathrm{E}$. Define $f$ and $g$ on $\mathbb{R}^{2}$ by: $\mathrm{f}(0,0) = \mathrm{g}(0,0) = 0$, $\mathrm{f}(\mathrm{x},\mathrm{y}) = \mathrm{xy}^{2} / (\mathrm{x}^{2} + \mathrm{y}^{4})$, $\mathrm{g}(\mathrm{x},\mathrm{y}) = \mathrm{xy}^{2} / (\mathrm{x}^{2} + \mathrm{y}^{6})$ if $(\mathrm{x},\mathrm{y})\neq (0,0)$. Prove that $f$ is bounded on $\mathbb{R}^{2}$, that $g$ is unbounded in every neighborhood of $(0,0)$, and that $f$ is not continuous at $(0,0)$; nevertheless, the restrictions of both $f$ and $g$ to every straight line in $\mathbb{R}^{2}$ are continuous!

##### Solution

---

### Problem 8
Let $f$ be a real uniformly continuous function on the bounded set $E$ in $\mathbb{R}^{1}$. Prove that $f$ is bounded on $E$. Show that the conclusion is false if the boundedness of $E$ is omitted from the hypothesis.

##### Solution

---

### Problem 9
Show that the requirement in the definition of uniform continuity can be rephrased as follows, in terms of diameters of sets: To every $\epsilon >0$, there exists a $\delta >0$ such that $\mathrm{diam}\mathrm{f}(\mathrm{E})< \epsilon$ for all $\mathrm{E}\subset \mathrm{X}$ with $\mathrm{diam}\mathrm{E}< \delta$.

##### Solution

---

### Problem 10
Complete the details of the following alternative proof of Theorem 4.19: If $f$ is not uniformly continuous, then for some $\epsilon >0$ there are sequences $(\mathrm{p}_{\mathrm{n}})$, $(\mathrm{q}_{\mathrm{n}})$ in $X$ such that $\mathrm{d}_{\mathrm{X}}(\mathrm{p}_{\mathrm{n}},\mathrm{q}_{\mathrm{n}})\to 0$ but $\mathrm{d}_{\mathrm{Y}}(\mathrm{f}(\mathrm{p}_{\mathrm{n}}),\mathrm{f}(\mathrm{q}_{\mathrm{n}})) > \epsilon$. Use Theorem 2.37 to obtain a contradiction.

##### Solution

---

### Problem 11
Suppose $f$ is a uniformly continuous mapping of a metric space $X$ into a metric space $Y$ and prove that $(\mathrm{f}(\mathrm{x}_{\mathrm{n}}))$ is a Cauchy sequence in $Y$ for every Cauchy sequence $(\mathrm{x}_{\mathrm{n}})$ in $X$. Use this result to give an alternative proof of the theorem stated in Exercise 4.13.

##### Solution

---

### Problem 12
A uniformly continuous function of a uniformly continuous function is uniformly continuous. State this more precisely and prove it.

##### Solution

---

### Problem 13
Let $E$ be a dense subset of a metric space $X$, and let $f$ be a uniformly continuous real function defined on $E$. Prove that $f$ has a continuous extension from $E$ to $X$ (see Exercise 4.5 for terminology). (Uniqueness follows from Exercise 4.4.) Hint: For each $\mathrm{p}\in \mathrm{X}$ and each positive integer $n$, let $\mathrm{V}_{\mathrm{n}}(\mathrm{p})$ be the set of all $\mathrm{q}\in \mathrm{E}$ with $\mathrm{d}(\mathrm{p},\mathrm{q})< 1 / \mathrm{n}$. Use Exercise 4.9 to show that the intersection of the closures of the sets $\mathrm{f}(\mathrm{V}_{1}(\mathrm{p})), \mathrm{f}(\mathrm{V}_{2}(\mathrm{p})), \ldots$ consists of a single point, say $\mathrm{g}(\mathrm{p})$, of $\mathbb{R}^{1}$. Prove that the function $g$ so defined on $X$ is the desired extension of $f$.
Could the range space $\mathbb{R}^{1}$ be replaced by $\mathbb{R}^{k}$? By any compact metric space? By any complete metric space? By any metric space?

##### Solution

---

### Problem 14
Let $\mathrm{I} = [0,1]$ be the closed unit interval. Suppose $f$ is a continuous mapping of $I$ into $I$. Prove that $\mathrm{f}(\mathrm{x}) = \mathrm{x}$ for at least one $\mathrm{x}\in \mathrm{I}$.

##### Solution

---

### Problem 15
Call a mapping of $X$ into $Y$ open if $\mathrm{f}(\mathrm{V})$ is an open set in $Y$ whenever $V$ is an open set in $X$. Prove that every continuous open mapping of $\mathbb{R}^{1}$ into $\mathbb{R}^{1}$ is monotonic.

##### Solution

---

### Problem 16
Let $[x]$ denote the largest integer contained in $x$, that is, $[x]$ is the integer such that $\mathrm{x} - 1<$ $[x]$ $\leq \mathrm{x}$ and let $(\mathrm{x}) = \mathrm{x} - [\mathrm{x}]$ denote the fractional part of $x$. What discontinuities do the functions $[x]$ and $(x)$ have?

##### Solution

---

### Problem 17
Let $f$ be a real function defined on $(a,b)$. Prove that the set of points at which $f$ has a simple discontinuity is at most countable. Hint: Let $E$ be the set on which $f(x-)< f(x+)$. With each point $x$ of $E$, associate a triple $(p,q,r)$ of rational numbers such that
(a) $\mathrm{f}(\mathbf{x} - )< \mathrm{p}< \mathrm{f}(\mathbf{x} + ),$
(b) $\mathbf{a}< \mathbf{q}< \mathbf{t}< \mathbf{x}$ implies $\mathrm{f}(\mathrm{t})< \mathrm{p}$
(c) $\mathbf{x}< \mathbf{t}< \mathbf{r}< \mathbf{b}$ implies $\mathrm{f}(\mathrm{t}) > \mathrm{p}$
The set of all such triples is countable. Show that each triple is associated with at most one point of $E$. Deal similarly with the other possible types of simple discontinuities.

##### Solution

---

### Problem 18
Every rational $\mathbf{x}$ can be written in the form $\mathbf{x} = \mathbf{m} / \mathbf{n}$ where $\mathbf{n} > 0$ and $m$ and $n$ are integers without any common divisors. When $\mathbf{x} = 0$ we take $\mathbf{n} = 1$. Consider the function $f$ defined on $\mathbb{R}^{1}$ by
[CODE BLOCK BEGIN]
(Equation placeholder from PDF: equation[[384, 280, 609, 340]])
[CODE BLOCK END]

Prove that $f$ is continuous at every irrational point, and that $f$ has a simple discontinuity at every rational point.

##### Solution

---

### Problem 19
Suppose $f$ is a real function with domain $\mathbb{R}^{1}$ which has the intermediate value property: If $\mathrm{f}(\mathbf{a})< \mathbf{c}< \mathrm{f}(\mathbf{b})$, then $\mathrm{f}(\mathbf{x}) = \mathbf{c}$ for some $\mathbf{x}$ between $a$ and $b$. Suppose also, for every rational $r$, that the set of all $\mathbf{x}$ with $\mathrm{f}(\mathbf{x}) = \mathbf{r}$ is closed. Prove that $f$ is continuous.
Hint: If $\mathbf{x}_{\mathrm{n}}\to \mathbf{x}_{0}$ but $\mathrm{f}(\mathbf{x}_{\mathrm{n}}) > \mathbf{r} > \mathrm{f}(\mathbf{x}_{0})$ for some $r$ and all $\mathbf{n}$ then $\mathrm{f}(\mathbf{t}_{\mathrm{n}}) = \mathbf{r}$ for some $\mathbf{t}_{\mathrm{n}}$ between $\mathbf{x}_{0}$ and $\mathbf{x}_{\mathrm{n}}$; thus $\mathbf{t}_{\mathrm{n}}\to \mathbf{x}_{0}$. Find a contradiction. (N.J. Fine, Ameri. Math. Monthly, vol. 73, 1966, p.782 [GF66]).

##### Solution

---

### Problem 20
If $E$ is a nonempty subset of a metric space $X$, define the distance from $\mathbf{x}\in \mathbf{X}$ to $E$ by
$$
\rho_{\mathrm{E}}(\mathbf{x}) = \inf_{\mathbf{z}\in \mathbf{E}}\mathrm{d}(\mathbf{x},\mathbf{z}).
$$
(a) Prove that $\rho_{\mathrm{E}}(\mathbf{x}) = 0$ if and only if $\mathbf{x}\in \overline{\mathbf{E}}$.
(b) Prove that $\rho_{\mathrm{E}}$ is a uniformly continuous function on $\mathbf{X}$ by showing that
$$
|\rho_{\mathrm{E}}(\mathbf{x}) - \rho_{\mathrm{E}}(\mathbf{y})|\leq \mathrm{d}(\mathbf{x},\mathbf{y})
$$
for all $\mathbf{x}\in \mathbf{X}$, $\mathbf{y}\in \mathbf{X}$.
Hint: $\rho_{\mathrm{E}}(\mathbf{x})\leq \mathrm{d}(\mathbf{x},\mathbf{z})\leq \mathrm{d}(\mathbf{x},\mathbf{y}) + \mathrm{d}(\mathbf{y},\mathbf{z})$ so that
$$
\rho_{\mathrm{E}}(\mathbf{x})\leq \mathrm{d}(\mathbf{x},\mathbf{y}) + \rho_{\mathrm{E}}(\mathbf{y}).
$$

##### Solution

---

### Problem 21
Suppose $K$ and $F$ are disjoint sets in a metric space $X$, $K$ is compact, $F$ is closed. Prove that there exists $\delta >0$ such that $\mathrm{d}(\mathrm{p},\mathrm{q}) > \delta$ if $\mathrm{p}\in \mathbb{K}$, $\mathbf{q}\in \mathbb{F}$. Hint: $\mathrm{\rho}_{\mathrm{F}}$ is a continuous positive function on $K$.
Show that the conclusion may fail for two disjoint closed sets if neither is compact.

##### Solution

---

### Problem 22
Let $A$ and $B$ be disjoint nonempty closed sets in a metric space $X$, and define
$$
\mathrm{f}(\mathrm{p}) = \frac{\rho_{\mathrm{A}}(\mathrm{p})}{\rho_{\mathrm{A}}(\mathrm{p}) + \rho_{\mathrm{B}}(\mathrm{p})}\qquad (\mathrm{p}\in \mathrm{X}).
$$
Show that $f$ is a continuous function on $X$ whose range lies in $[0, 1]$, that $\mathrm{f}(\mathrm{p}) = 0$ precisely on $A$ and $\mathrm{f}(\mathrm{p}) = 1$ precisely on $B$. This establishes a converse of Exercise 4.3: Every closed set $A \subset \mathbf{X}$ is $\mathbf{Z}(\mathbf{f})$ for some continuous real $f$ on $X$. Setting
$$
\mathbf{V} = \mathbf{f}^{-1}\left([0,1 / 2)\right),\qquad \mathbf{W} = \mathbf{f}^{-1}\left((1 / 2,1)\right),
$$
show that $V$ and $W$ are open and disjoint, and that $A \subset \mathbf{V}$, $\mathbf{B}\subset \mathbf{W}$. (Thus pairs of disjoint closed sets in metric spaces can be covered by pairs of disjoint open sets. This property of metric spaces is called normality.)

##### Solution

---

### Problem 23
A real-valued function $f$ defined in $(a,b)$ is said to be convex if
$$
\mathrm{f}(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y})\leq \lambda \mathrm{f}(\mathbf{x}) + (1 - \lambda)\mathrm{f}(\mathbf{y})
$$
whenever $\mathbf{a}< \mathbf{x}< \mathbf{b}$, $\mathbf{a}< \mathbf{y}< \mathbf{b}$ and $0< \lambda < 1$. Prove that every convex function is continuous. Prove that every increasing convex function of a convex function is convex. (For example, if $f$ is convex, so is $\mathbf{e}^{\mathrm{f}}$.)
If $f$ is convex in $(a,b)$ and if $\mathbf{a}< \mathbf{s}< \mathbf{t}< \mathbf{u}< \mathbf{b}$, show that
$$
\frac{\mathrm{f}(\mathrm{t}) - \mathrm{f}(\mathrm{s})}{\mathrm{t} - \mathrm{s}}\leq \frac{\mathrm{f}(\mathrm{u}) - \mathrm{f}(\mathrm{s})}{\mathrm{u} - \mathrm{s}}\leq \frac{\mathrm{f}(\mathrm{u}) - \mathrm{f}(\mathrm{t})}{\mathrm{u} - \mathrm{t}}.
$$

##### Solution

---

### Problem 24
Assume that $f$ is a continuous real function defined in $(a,b)$ such that
$$
\mathrm{f}\left(\frac{\mathrm{x} + \mathrm{y}}{2}\right)\leq \frac{\mathrm{f}(\mathrm{x}) + \mathrm{f}(\mathrm{y})}{2}
$$
for all $\mathbf{x},\mathbf{y}\in (\mathbf{a},\mathbf{b})$. Prove that $f$ is convex.

##### Solution

---

### Problem 25
If $\mathbf{A}\subset \mathbb{R}^{\mathbf{k}}$ and $\mathbf{B}\subset \mathbb{R}^{\mathbf{k}}$ define $\mathbf{A} + \mathbf{B}$ to be the set of all sums $\mathbf{x} + \mathbf{y}$ with $\mathbf{x}\in \mathbf{A},\mathbf{y}\in \mathbf{B}$.
(a) If $K$ is compact and $C$ is closed in $\mathbb{R}^{\mathbf{k}}$, prove that $\mathbf{K} + \mathbf{C}$ is closed.
Hint: Take $\mathbf{z}\notin \mathbf{K} + \mathbf{C}$, put $\mathbf{F} = \mathbf{z} - \mathbf{C}$, the set of all $\mathbf{z} - \mathbf{y}$ with $\mathbf{y}\in \mathbf{C}$. Then $K$ and $F$ are disjoint. Choose $\delta$ as in Exercise 4.21. Show that the open ball with center $\mathbf{z}$ and radius $\delta$ does not intersect $\mathbf{K} + \mathbf{C}$.
(b) Let $\alpha$ be an irrational real number. Let $\mathbf{C}_1$ be the set of all integers, let $\mathbf{C}_2$ be the set of all $\mathbf{n}\alpha$ with $\mathbf{n}\in \mathbf{C}_1$. Show that $\mathbf{C}_1$ and $\mathbf{C}_2$ are closed subsets of $\mathbb{R}^1$ whose sum $\mathbf{C}_1 + \mathbf{C}_2$ is not closed, by showing that $\mathbf{C}_1 + \mathbf{C}_2$ is a countable dense subset of $\mathbb{R}^1$.

##### Solution

---

### Problem 26
Suppose $X, Y, Z$ are metric spaces, and $Y$ is compact. Let $f$ map $X$ into $Y$, let $g$ be a continuous one-to-one mapping of $Y$ into $Z$, and put $\mathbf{h}(\mathbf{x}) = \mathbf{g}(\mathbf{f}(\mathbf{x}))$ for $\mathbf{x}\in \mathbf{X}$. Prove that $f$ is uniformly continuous if $h$ is uniformly continuous. Hint: $\mathbf{g}^{- 1}$ has compact domain $\mathbf{g}(\mathbf{Y})$, and $\mathbf{f}(\mathbf{x}) = \mathbf{g}^{- 1}(\mathbf{h}(\mathbf{x}))$.
Prove also that $f$ is continuous if $h$ is continuous. Show (by modifying Example 4.21, or by finding a different example) that the compactness of $Y$ cannot be omitted from the hypotheses, even when $X$ and $Z$ are compact.

##### Solution

---