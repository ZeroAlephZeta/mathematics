---
prev: "[[Ru;PMA 8]]"
next: "[[Ru;PMA 10]]"
aliases:
  - Chapter 9
  - Functions of Several Variables
---
### Problem 1
If $S$ is a nonempty subset of a vector space $X$, prove (as asserted in Definition 9.1) that the span of $S$ is a vector space.

##### Solution

---

### Problem 2
Prove (as asserted in Definition 9.6) that $BA$ is linear if $A$ and $B$ are linear transformations. Prove also that $\mathrm{A}^{-1}$ is linear and invertible.

##### Solution

---

### Problem 3
Assume $\mathrm{A}\in \mathrm{L}(\mathrm{X},\mathrm{Y})$ and $\mathrm{Ax} = 0$ only when $\mathbf{x} = \mathbf{0}$. Prove that $A$ is then 1-1.

##### Solution

---

### Problem 4
Prove (as asserted in Definition 9.30) that null spaces and ranges of linear transformations are vector spaces.

##### Solution

---

### Problem 5
Prove that to every $\mathrm{A}\in \mathrm{L}(\mathbb{R}^{n},\mathbb{R}^{1})$ corresponds a unique $\mathbf{y}\in \mathbb{R}^{n}$ such that $\mathrm{Ax} = \mathbf{x}\cdot \mathbf{y}$. Prove also that $\| \mathbf{A}\| = |\mathbf{y}|$. Hint: Under certain conditions, equality holds in the Schwarz inequality.

##### Solution

---

### Problem 6
If $\mathrm{f}(0,0) = 0$ and
$$
\mathrm{f}(\mathbf{x},\mathbf{y}) = \frac{\mathbf{x}\mathbf{y}}{\mathbf{x}^{2} + \mathbf{y}^{2}}\qquad \mathrm{if}(\mathbf{x},\mathbf{y})\neq (0,0),
$$
prove that $(\mathrm{D}_{1}\mathrm{f})(\mathrm{x},\mathrm{y})$ and $(\mathrm{D}_{2}\mathrm{f})(\mathrm{x},\mathrm{y})$ exist at every point of $\mathbb{R}^{2}$, although $f$ is not continuous at $(0,0)$.

##### Solution

---

### Problem 7
Suppose that $f$ is a real-valued function defined in an open set $\mathrm{E}\subset \mathbb{R}^{n}$ and that the partial derivatives $\mathrm{D}_{1}\mathrm{f},\ldots ,\mathrm{D}_{\mathrm{n}}\mathrm{f}$ are bounded in $E$. Prove that $f$ is continuous in $E$. Hint: Proceed as in the proof of Theorem 9.21.

##### Solution

---

### Problem 8
Suppose that $f$ is a differentiable real function in an open set $\mathrm{E}\subset \mathbb{R}^{n}$ into $\mathbb{R}^{m}$, and that $f$ has a local maximum at a point $\mathbf{x}\in \mathbb{E}$. Prove that $\mathrm{f}^{\prime}(\mathbf{x}) = 0$.

##### Solution

---

### Problem 9
If $f$ is a differentiable mapping of a connected open set $\mathrm{E}\subset \mathbb{R}^{n}$, and if $\mathbf{f}^{\prime}(\mathbf{x}) = 0$ for every $\mathbf{x}\in \mathbb{E}$, prove that $f$ is constant in $E$.

##### Solution

---

### Problem 10
If $f$ is a real function defined in a convex open set $\mathrm{E}\subset \mathbb{R}^{n}$, such that $(\mathrm{D}_{1}\mathrm{f})(\mathbf{x}) = 0$ for every $\mathbf{x}\in \mathbb{E}$, prove that $\mathrm{f}(\mathbf{x})$ depends only on $\mathbf{x}_{2},\ldots ,\mathbf{x}_{\mathrm{n}}$.
Show that the convexity of $E$ can be replaced by a weaker condition, but that some condition is required. For example, if $\mathrm{n} = 2$ and $E$ is shaped like a horseshoe, the statement may be false.

##### Solution

---

### Problem 11
If $f$ and $g$ are differentiable real functions in $\mathbb{R}^{n}$, prove that
$$
\nabla (\mathrm{f}\mathbf{g}) = \mathrm{f}\nabla \mathbf{g} + \mathbf{g}\nabla \mathrm{f}
$$
and that $\nabla (1 / \mathrm{f}) = -\mathrm{f}^{- 2}\nabla \mathrm{f}$ whenever $\mathrm{f}\neq 0$.

##### Solution

---

### Problem 12
Fix two real numbers $a$ and $b$, $0< \mathbf{a}< \mathbf{b}$. Define a mapping $\mathbf{f} = (\mathbf{f}_{1},\mathbf{f}_{2},\mathbf{f}_{3})$ of $\mathbb{R}^{2}$ into $\mathbb{R}^{3}$ by
$$
\begin{aligned}
\mathbf{f}_{1}(\mathbf{s},\mathbf{t}) &= (\mathbf{b} + \mathbf{a}\cos \mathbf{s})\cos \mathbf{t},\\
\mathbf{f}_{2}(\mathbf{s},\mathbf{t}) &= (\mathbf{b} + \mathbf{a}\cos \mathbf{s})\sin \mathbf{t},\\
\mathbf{f}_{3}(\mathbf{s},\mathbf{t}) &= \mathbf{a}\sin \mathbf{s}.
\end{aligned}
$$
Describe the range $\mathbf{K}$ of $\mathbf{f}$. (It is a certain compact subset of $\mathbb{R}^{3}$.)
(a) Show that there are exactly $4$ points $\mathbf{p}\in \mathbf{K}$ such that
$$
(\nabla \mathbf{f}_{1})(\mathbf{f}^{-1}(\mathbf{p})) = \mathbf{0}.
$$
Find these points.
(b) Determine the set of all $\mathbf{q}\in \mathbf{K}$ such that
$$
(\nabla \mathbf{f}_{3})(\mathbf{f}^{-1}(\mathbf{q})) = \mathbf{0}.
$$
(c) Show that one of the points $\mathbf{p}$ found in part (a) corresponds to a local maximum of $\mathbf{f}_{1}$, one corresponds to a local minimum, and that the other two are neither (they are so-called "saddle points"). Which of the points $\mathbf{q}$ found in part (b) correspond to maxima or minima?
(d) Let $\lambda$ be an irrational real number and define $\mathbf{g}(t) = \mathbf{f}(t,\lambda t)$. Prove that $\mathbf{g}$ is a 1-1 mapping of $\mathbb{R}^{1}$ onto a dense subset of $\mathbf{K}$. Prove that
$$
\left|\mathbf{g}^{\prime}(t)\right|^{2} = \mathbf{a}^{2} + \lambda^{2}(\mathbf{b} + \mathbf{a}\cos t)^{2}.
$$

##### Solution

---

### Problem 13
Suppose $\mathbf{f}$ is a differentiable mapping of $\mathbb{R}^{1}$ into $\mathbb{R}^{3}$ such that $|\mathbf{f}(t)| = 1$ for every $\mathbf{t}$. Prove that $\mathbf{f}^{\prime}(t)\cdot \mathbf{f}(t) = 0$. Interpret this result geometrically.

##### Solution

---

### Problem 14
Define $\mathbf{f}(0,0) = 0$ and
$$
\mathbf{f}(\mathbf{x},\mathbf{y}) = \frac{\mathbf{x}^{3}}{\mathbf{x}^{2} + \mathbf{y}^{2}}\qquad \mathrm{if}(\mathbf{x},\mathbf{y})\neq (0,0).
$$
(a) Prove that $\mathbf{D}_{1}\mathbf{f}$ and $\mathbf{D}_{2}\mathbf{f}$ are bounded functions in $\mathbb{R}^{2}$. (Hence $\mathbf{f}$ is continuous.)
(b) Let $\mathbf{u}$ be any unit vector in $\mathbb{R}^{2}$. Show that the directional derivative $(\mathbf{D}_{\mathbf{u}}\mathbf{f})(0,0)$ exists and that its absolute value is at most 1.
(c) Let $\gamma$ be a differentiable mapping of $\mathbb{R}^{1}$ into $\mathbb{R}^{2}$ (in other words, $\gamma$ is a differentiable curve in $\mathbb{R}^{2}$) with $\gamma (0) = (0,0)$ and $|\gamma^{\prime}(0)| > 0$. Put $\mathbf{g}(t) = \mathbf{f}(\gamma (t))$ and prove that $\mathbf{g}$ is differentiable for every $t\in \mathbb{R}^{1}$. If $\gamma \in \mathcal{C}^{1}$, prove that $\mathbf{g}\in \mathcal{C}^{1}$.
(d) In spite of this, prove that $\mathbf{f}$ is not differentiable at $(0,0)$. Hint: Formula (9.40) fails.

##### Solution

---

### Problem 15
Define $\mathbf{f}(0,0) = 0$ and put
$$
\mathbf{f}(\mathbf{x},\mathbf{y}) = \mathbf{x}^{2} + \mathbf{y}^{2} - 2\mathbf{x}^{2}\mathbf{y} - \frac{4\mathbf{x}^{6}\mathbf{y}^{2}}{(\mathbf{x}^{4} + \mathbf{y}^{2})^{2}}
$$
if $(\mathbf{x},\mathbf{y})\neq (0,0)$.
(a) Prove, for all $(\mathbf{x},\mathbf{y})\in \mathbb{R}^{2}$, that
$$
4\mathbf{x}^{4}\mathbf{y}^{2}\leq (\mathbf{x}^{4} + \mathbf{y}^{2})^{2}.
$$
Conclude that $\mathbf{f}$ is continuous.
(b) For $0\leq \theta \leq 2\pi$, $- \infty < t< \infty$, define
$$
\mathbf{g}_{\theta}(\mathbf{t}) = \mathbf{f}(\mathbf{t}\cos \theta ,\mathbf{t}\sin \theta).
$$

##### Solution

---

### Problem 16
Show that the continuity of $\mathbf{f}^{\prime}$ at the point $a$ is needed in the inverse function theorem, even in the case $\mathbf{n} = 1$: If
$$
\mathrm{f(t) = t + 2t^2\sin\left(\frac{1}{t}\right)}
$$
for $\mathbf{t}\neq 0$ and $\mathbf{f}(0) = 0$, then $\mathbf{f}^{\prime}(0) = 1$, $\mathbf{f}^{\prime}$ is bounded in $(-1,1)$, but $f$ is not one-to-one in any neighborhood of $0$.

##### Solution

---

### Problem 17
Let $\mathbf{f} = (\mathbf{f}_1,\mathbf{f}_2)$ be the mapping of $\mathbb{R}^2$ into $\mathbb{R}^2$ given by
$$
\mathbf{f}_1(\mathbf{x},\mathbf{y}) = \mathbf{e}^{\mathbf{x}}\cos \mathbf{y},\qquad \mathbf{f}_2(\mathbf{x},\mathbf{y}) = \mathbf{e}^{\mathbf{x}}\sin \mathbf{y}.
$$
(a) What is the range of $\mathbf{f}$?
(b) Show that the Jacobian of $\mathbf{f}$ is not zero at any point of $\mathbb{R}^2$. Thus every point of $\mathbb{R}^2$ has a neighborhood in which $\mathbf{f}$ is one-to-one. Nevertheless, $\mathbf{f}$ is not one-to-one on $\mathbb{R}^2$.
(c) Put $\mathbf{a} = (0,\pi /3)$, $\mathbf{b} = \mathbf{f}(\mathbf{a})$, and let $\mathbf{g}$ be the continuous inverse of $\mathbf{f}$ defined in a neighborhood of $\mathbf{b}$ such that $\mathbf{g}(\mathbf{b}) = \mathbf{a}$. Find an explicit formula for $\mathbf{g}$, compute $\mathbf{f}^{\prime}(\mathbf{a})$ and $\mathbf{g}^{\prime}(\mathbf{b})$, and verify the formula (9.52).
(d) What are the images under $\mathbf{f}$ of lines parallel to the coordinate axes?

##### Solution

---

### Problem 18
Answer analogous questions for the mapping defined by
$$
\mathbf{u} = \mathbf{x}^2 -\mathbf{y}^2,\qquad \mathbf{v} = 2\mathbf{x}\mathbf{y}.
$$

##### Solution

---

### Problem 19
Show that the system of equations
$$
\begin{aligned}
3x + y - z + u^2 &= 0,\\
x - y + 2z + u &= 0,\\
2x + 2y - 3z + 2u &= 0
\end{aligned}
$$
can be solved for $x,y,u$ in terms of $z$; for $x,z,u$ in terms of $y$; for $y,z,u$ in terms of $x$; but not for $x,y,z$ in terms of $u$.

##### Solution

---

### Problem 20
Take $\mathbf{n} = \mathbf{m} = 1$ in the implicit function theorem, and interpret the theorem (as well as its proof) graphically.

##### Solution

---

### Problem 21
Define $\mathbf{f}$ in $\mathbb{R}^2$ by
$$
\mathbf{f}(\mathbf{x},\mathbf{y}) = 2\mathbf{x}^3 -3\mathbf{x}^2 +2\mathbf{y}^3 +3\mathbf{y}^2.
$$
(a) Find the four points in $\mathbb{R}^2$ at which the gradient of $\mathbf{f}$ is zero. Show that $\mathbf{f}$ has exactly one local maximum and one local minimum in $\mathbb{R}^2$.
(b) Let $S$ be the set of all $(\mathbf{x},\mathbf{y})\in \mathbb{R}^2$ at which $\mathbf{f}(\mathbf{x},\mathbf{y}) = 0$. Find the points of $S$ that have no neighborhoods in which the equation $\mathbf{f}(\mathbf{x},\mathbf{y}) = 0$ can be solved for $\mathbf{y}$ in terms of $\mathbf{x}$ (or for $\mathbf{x}$ in terms of $\mathbf{y}$). Describe $S$ as precisely as you can.

##### Solution

---

### Problem 22
Give a similar discussion for
$$
\mathbf{f}(\mathbf{x},\mathbf{y}) = 2\mathbf{x}^3 +6\mathbf{x}\mathbf{y}^2 -3\mathbf{x}^2 +3\mathbf{y}^2.
$$

##### Solution

---

### Problem 23
Define $\mathbf{f}$ in $\mathbb{R}^3$ by
$$
\mathbf{f}(\mathbf{x},\mathbf{y}_1,\mathbf{y}_2) = \mathbf{x}^2\mathbf{y}_1 + \mathbf{e}^\mathbf{x} + \mathbf{y}_2.
$$
Show that $\mathbf{f}(0,1, - 1) = 0$, $\mathrm{(D_1f)(0,1, - 1)}\neq 0$, and that there exists therefore a differentiable function $\mathbf{g}$ in some neighborhood of $(1, - 1)$ in $\mathbb{R}^2$ such that $\mathbf{g}(1, - 1) = 0$ and
$$
\mathbf{f}(\mathbf{g}(\mathbf{y}_1,\mathbf{y}_2),\mathbf{y}_1,\mathbf{y}_2) = 0.
$$

##### Solution

---

### Problem 24
For $(x,y)\neq (0,0)$, define $\mathbf{f} = (\mathbf{f}_{1},\mathbf{f}_{2})$ by
$$
\mathbf{f}_{1}(\mathbf{x},\mathbf{y}) = \frac{\mathbf{x}^{2} - \mathbf{y}^{2}}{\mathbf{x}^{2} + \mathbf{y}^{2}},\qquad \mathbf{f}_{2}(\mathbf{x},\mathbf{y}) = \frac{\mathbf{x}\mathbf{y}}{\mathbf{x}^{2} + \mathbf{y}^{2}}.
$$
Compute the rank of $\mathbf{f}^{\prime}(\mathbf{x},\mathbf{y})$ and find the range of $\mathbf{f}$.

##### Solution

---

### Problem 25
Suppose $A\in \mathbb{L}(\mathbb{R}^{n},\mathbb{R}^{m})$; let $\mathbf{r}$ be the rank of $A$.
(a) Define $S$ as in the proof of Theorem 9.32. Show that $SA$ is a projection in $\mathbb{R}^{n}$ whose null space is $\mathcal{N}(A)$ and whose range is $\mathcal{R}(S)$. Hint: By (9.68) $SAS = SA$.
(b) Use (a) to show that
$$
\dim \mathcal{N}(A) + \dim \mathcal{R}(A) = \mathfrak{n}.
$$

##### Solution

---

### Problem 26
Show that the existence (and even the continuity) of $\mathbf{D}_{12}\mathbf{f}$ does not imply the existence of $\mathbf{D}_{1}\mathbf{f}$. For example, let $\mathbf{f}(\mathbf{x},\mathbf{y}) = \mathbf{g}(\mathbf{x})$, where $\mathbf{g}$ is nowhere differentiable.

##### Solution

---

### Problem 27
Put $\mathbf{f}(0,0) = 0$ and
$$
\mathbf{f}(\mathbf{x},\mathbf{y}) = \frac{\mathbf{x}\mathbf{y}(\mathbf{x}^{2} - \mathbf{y}^{2})}{\mathbf{x}^{2} + \mathbf{y}^{2}}
$$
if $(x,y)\neq (0,0)$. Prove that
(a) $\mathbf{f},\mathbf{D}_{1}\mathbf{f},\mathbf{D}_{2}\mathbf{f}$ are continuous in $\mathbb{R}^{2}$;
(b) $\mathbf{D}_{12}\mathbf{f}$ and $\mathbf{D}_{21}\mathbf{f}$ exist at every point of $\mathbb{R}^{2}$ and are continuous except at $(0,0)$;
(c) $(\mathbf{D}_{12}\mathbf{f})(0,0) = 1$ and $(\mathbf{D}_{21}\mathbf{f})(0,0) = -1$.

##### Solution

---

### Problem 28
For $\mathbf{t}\geq 0$ put
[Note: The PDF has an equation placeholder here: equation[[331, 490, 662, 548]]]
and put $\phi (\mathbf{x},\mathbf{t}) = - \phi (\mathbf{x},|\mathbf{t}|)$ if $\mathbf{t}< 0$.
Show that $\phi$ is continuous on $\mathbb{R}^{2}$ and
$$
(\mathbf{D}_{2}\phi)(\mathbf{x},0) = 0
$$
for all $\mathbf{x}$. Define
$$
\mathbf{f}(\mathbf{t}) = \int_{-1}^{1}\phi (\mathbf{x},\mathbf{t})\mathrm{d}\mathbf{x}.
$$
Show that $\mathbf{f}(\mathbf{t}) = \mathbf{t}$ if $|\mathbf{t}|< 1 / 4$. Hence
$$
\mathbf{f}^{\prime}(0)\neq \int_{-1}^{1}(\mathbf{D}_{2}\phi)(\mathbf{x},0)\mathrm{d}\mathbf{x}.
$$

##### Solution

---

### Problem 29
Let $\mathbf{E}$ be an open set in $\mathbb{R}^{n}$. The classes $\mathcal{C}^{1}(\mathbf{E})$ and $\mathcal{C}^{2}(\mathbf{E})$ are defined in the text. By induction, $\mathcal{C}^{k}(\mathbf{E})$ can be defined as follows, for all positive integers $\mathbf{k}$: To say that $\mathbf{f}\in \mathcal{C}^{k}(\mathbf{E})$ means that the partial derivatives $\mathbf{D}_{1}\mathbf{f},\ldots ,\mathbf{D}_{n}\mathbf{f}$ belong to $\mathcal{C}^{k - 1}(\mathbf{E})$.
Assume $\mathbf{f}\in \mathcal{C}^{k}(\mathbf{E})$ and show (by repeated application of Theorem 9.41) that the $k$th-order derivative
$$
\mathbf{D}_{i_{1}i_{2}\ldots i_{k}}\mathbf{f} = \mathbf{D}_{i_{1}}\mathbf{D}_{i_{2}}\ldots \mathbf{D}_{i_{k}}\mathbf{f}
$$
is unchanged if the subscripts $\mathbf{i}_{1},\ldots ,\mathbf{i}_{k}$ are permuted.
For instance, if $\mathfrak{n}\geq 3$, then
$$
\mathbf{D}_{1213}\mathbf{f} = \mathbf{D}_{3112}\mathbf{f}
$$
for every $\mathbf{f}\in \mathcal{C}^{4}$.

##### Solution

---

### Problem 30
Let $\mathbf{f} \in \mathcal{C}^{\mathrm{m}}(\mathbb{E})$, where $\mathbb{E}$ is an open subset of $\mathbb{R}^{\mathrm{n}}$. Fix $\mathbf{a} \in \mathbb{E}$ and suppose $\mathbf{x} \in \mathbb{R}^{\mathrm{n}}$ is so close to $0$ that the points
$$
\mathbf{p}(\mathbf{t}) = \mathbf{a} + \mathbf{t}\mathbf{x}
$$
lie in $\mathbb{E}$ whenever $0 \leq \mathbf{t} \leq 1$. Define
$$
\mathbf{h}(\mathbf{t}) = \mathbf{f}(\mathbf{p}(\mathbf{t}))
$$
for all $\mathbf{t} \in \mathbb{R}^{1}$ for which $\mathbf{p}(\mathbf{t}) \in \mathbb{E}$.
(a) For $1 \leq \mathbf{k} \leq \mathbf{m}$, show (by repeated application of the chain rule) that
$$
\mathbf{h}^{(\mathbf{k})}(\mathbf{t}) = \sum (\mathbf{D}_{\mathbf{i}_{1}\dots \mathbf{i}_{\mathbf{k}}} \mathbf{f})(\mathbf{p}(\mathbf{t}))\mathbf{x}_{\mathbf{i}_{1}} \dots \mathbf{x}_{\mathbf{i}_{\mathbf{k}}}.
$$
The sum extends over all ordered $\mathbf{k}$-tuples $(\mathbf{i}_{1}, \ldots , \mathbf{i}_{\mathbf{k}})$ in which each $\mathbf{i}_{j}$ is one of the integers $1, \ldots , n$.
(b) By Taylor's theorem (Theorem 5.15),
$$
\mathbf{h}(\mathbf{t}) = \sum_{\mathbf{k} = 0}^{\mathbf{m} - 1} \frac{\mathbf{h}^{(\mathbf{k})}(\mathbf{0})}{\mathbf{k}!} + \frac{\mathbf{h}^{(\mathbf{m})}(\mathbf{t})}{\mathbf{m}!}
$$
for some $\mathbf{t} \in (0, 1)$. Use this to prove Taylor's theorem in $\mathbf{n}$ variables by showing that the formula
$$
\mathbf{f}(\mathbf{a} + \mathbf{x}) = \sum_{\mathbf{k} = 0}^{\mathbf{m} - 1} \frac{1}{\mathbf{k}!} \sum (\mathbf{D}_{\mathbf{i}_{1}\dots \mathbf{i}_{\mathbf{k}}} \mathbf{f})(\mathbf{a}) \mathbf{x}_{\mathbf{i}_{1}} \dots \mathbf{x}_{\mathbf{i}_{\mathbf{k}}} + \mathbf{r}(\mathbf{x})
$$
represents $\mathbf{f}(\mathbf{a} + \mathbf{x})$ as the sum of its so-called "Taylor polynomial of degree $\mathbf{m} - 1$" plus a remainder that satisfies
$$
\lim_{\mathbf{x}\to \mathbf{0}} \frac{\mathbf{r}(\mathbf{x})}{|\mathbf{x}|^{\mathbf{m} - 1}} = 0.
$$
Each of the inner sums extends over all ordered $\mathbf{k}$-tuples $(\mathbf{i}_{1}, \ldots , \mathbf{i}_{\mathbf{k}})$, as in part (a); as usual, the zero-order derivative of $\mathbf{f}$ is simply $\mathbf{f}$, so that the constant term of the Taylor polynomial of $\mathbf{f}$ at $\mathbf{a}$ is $\mathbf{f}(\mathbf{a})$.
(c) Exercise 9.29 shows that repetition occurs in the Taylor polynomial as written in part (b). For instance, $\mathbf{D}_{113}$ occurs three times, as $\mathbf{D}_{113}$, $\mathbf{D}_{131}$, $\mathbf{D}_{311}$. The sum of the corresponding three terms can be written in the form
$$
3(\mathbf{D}_{1}^{2}\mathbf{D}_{3}\mathbf{f})(\mathbf{a})\mathbf{x}_{1}^{2}\mathbf{x}_{3}.
$$
Prove (by calculating how often each derivative occurs) that the Taylor polynomial in (b) can be written in the form
$$
\sum \frac{(\mathbf{D}_{1}^{s_{1}} \dots \mathbf{D}_{n}^{s_{n}} \mathbf{f})(\mathbf{a})}{\mathbf{s}_{1}! \dots \mathbf{s}_{n}!} \mathbf{x}_{1}^{s_{1}} \dots \mathbf{x}_{n}^{s_{n}}.
$$
Here the summation extends over all ordered $\mathbf{n}$-tuples $(s_{1}, \ldots , s_{n})$ such that each $s_{i}$ is a nonnegative integer and $s_{1} + \dots + s_{n} \leq \mathbf{m} - 1$.

##### Solution

---

### Problem 31
Suppose $\mathbf{f} \in \mathcal{C}^{3}$ in some neighborhood of a point $\mathbf{a} \in \mathbb{R}^{2}$, the gradient of $\mathbf{f}$ is $0$ at $\mathbf{a}$ but not all second-order derivatives of $\mathbf{f}$ are $0$ at $\mathbf{a}$. Show how one can then determine from the Taylor polynomial of $\mathbf{f}$ at $\mathbf{a}$ (of degree $2$) whether $\mathbf{f}$ has a local maximum, or a local minimum, or neither, at the point $\mathbf{a}$. Extend this to $\mathbb{R}^{n}$ in place of $\mathbb{R}^{2}$.

##### Solution

---