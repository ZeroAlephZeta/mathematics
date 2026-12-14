---
prev: "[[Ru;PMA 9]]"
next: "[[Ru;PMA 11]]"
aliases:
  - Chapter 10
  - Integration on Differential Forms
---
### Problem 1
Let $H$ be a compact convex set in $\mathbb{R}^{k}$ with nonempty interior. Let $\mathbf{f}\in \mathcal{C}(\mathbf{H})$, put $\mathbf{f}(\mathbf{x}) = 0$ in the complement of $\mathbf{H}$, and define $\int_{\mathbf{H}}\mathbf{f}$ as in Definition 10.3. Prove that $\int_{\mathbf{H}}\mathbf{f}$ is independent of the order in which the $\mathbf{k}$ integrations are carried out.
Hint: Approximate $\mathbf{f}$ by functions that are continuous on $\mathbb{R}^{k}$ and whose supports are in $\mathbf{H}$, as was done in Example 10.4.

##### Solution

---

### Problem 2
For $\mathbf{i} = 1,2,3,\ldots$ let $\phi_{\mathrm{i}}\in \mathcal{C}(\mathbb{R}^{1})$ have support in $(2^{- \mathrm{i}},2^{1 - \mathrm{i}})$ and satisfy $\int \phi_{\mathrm{i}} = 1$. Put
$$
\mathbf{f}(\mathbf{x},\mathbf{y}) = \sum_{\mathbf{i} = 1}^{\infty}[\phi_{\mathbf{i}}(\mathbf{x}) - \phi_{\mathbf{i} + 1}(\mathbf{x})]\phi_{\mathbf{i}}(\mathbf{y}).
$$
Then $\mathbf{f}$ has compact support in $\mathbb{R}^{2}$, $\mathbf{f}$ is continuous except at $(0,0)$, and
$$
\int \mathrm{d}\mathbf{y}\int \mathbf{f}(\mathbf{x},\mathbf{y})\mathrm{d}\mathbf{x} = 0\quad \mathrm{but}\quad \int \mathrm{d}\mathbf{x}\int \mathbf{f}(\mathbf{x},\mathbf{y})\mathrm{d}\mathbf{y} = 1.
$$
Observe that $\mathbf{f}$ is unbounded in every neighborhood of $(0,0)$.

##### Solution

---

### Problem 3
(a) If $\mathbf{F}$ is as in Theorem 10.7, put $\mathbf{A} = \mathbf{F}^{\prime}(0)$, $\mathbf{F}_{1}(\mathbf{x}) = \mathbf{A}^{-1}\mathbf{F}(\mathbf{x})$. Then $\mathbf{F}_{1}^{\prime}(0) = \mathbf{I}$. Show that
$$
\mathbf{F}_{1}(\mathbf{x}) = \mathbf{G}_{\mathbf{n}}\circ \mathbf{G}_{\mathbf{n} - 1}\circ \dots \circ \mathbf{G}_{1}(\mathbf{x})
$$
in some neighborhood of $\mathbf{0}$, for certain primitive mappings $\mathbf{G}_{1},\ldots ,\mathbf{G}_{n}$. This gives another version of Theorem 10.7:
$$
\mathbf{F}(\mathbf{x}) = \mathbf{F}^{\prime}(0)\mathbf{G}_{\mathbf{n}}\circ \mathbf{G}_{\mathbf{n} - 1}\circ \dots \circ \mathbf{G}_{1}(\mathbf{x}).
$$
(b) Prove that the mapping $(\mathbf{x},\mathbf{y})\mapsto (\mathbf{y},\mathbf{x})$ of $\mathbb{R}^{2}$ onto $\mathbb{R}^{2}$ is not the composition of any two primitive mappings, in any neighborhood of the origin. (This shows that the flips $\mathbf{B}_{\mathrm{i}}$ cannot be omitted from the statement of Theorem 10.7.)

##### Solution

---

### Problem 4
For $(\mathbf{x},\mathbf{y})\in \mathbb{R}^{2}$, define
$$
\mathbf{F}(\mathbf{x},\mathbf{y}) = (\mathbf{e}^{\mathbf{x}}\cos \mathbf{y} - 1,\mathbf{e}^{\mathbf{x}}\sin \mathbf{y}).
$$
Prove that $\mathbf{F} = \mathbf{G}_{2}\circ \mathbf{G}_{1}$, where
$$
\mathbf{G}_{1}(\mathbf{x},\mathbf{y}) = (\mathbf{e}^{\mathbf{x}}\cos \mathbf{y} - 1,\mathbf{y}), \qquad
\mathbf{G}_{2}(\mathbf{u},\mathbf{v}) = (\mathbf{u},(1 + \mathbf{u})\tan \mathbf{v})
$$
are primitive in some neighborhood of $(0,0)$.
Compute the Jacobians of $\mathbf{G}_{1},\mathbf{G}_{2},\mathbf{F}$ at $(0,0)$. Define
$$
\mathbf{H}_{2}(\mathbf{x},\mathbf{y}) = (\mathbf{x},\mathbf{e}^{\mathbf{x}}\sin \mathbf{y}),
$$
and find
$$
\mathbf{H}_{1}(\mathbf{u},\mathbf{v}) = (\mathbf{h}(\mathbf{u},\mathbf{v}),\mathbf{v})
$$
so that $\mathbf{F} = \mathbf{H}_{1}\circ \mathbf{H}_{2}$ in some neighborhood of $(0,0)$.

##### Solution

---

### Problem 5
Formulate and prove an analogue of Theorem 10.8, in which $\mathbf{K}$ is a compact subset of an arbitrary metric space. (Replace the functions $\phi_{\mathrm{i}}$ that occur in the proof of Theorem 10.8 by functions of the type constructed in Exercise 4.22.)

##### Solution

---

### Problem 6
Strengthen the conclusion of Theorem 10.8 by showing that the functions $\psi_{\mathrm{i}}$ can be made differentiable, and even infinitely differentiable. (Use Exercise 8.1 in the construction of the auxiliary functions $\phi_{\mathrm{i}}$.)

##### Solution

---

### Problem 7
(a) Show that the simplex $\mathbf{Q}^{\mathrm{k}}$ is the smallest convex subset of $\mathbb{R}^{\mathrm{k}}$ that contains $\mathbf{0},\mathbf{e}_{1},\ldots ,\mathbf{e}_{\mathrm{k}}$.
(b) Show that affine mappings take convex sets to convex sets.

##### Solution

---

### Problem 8
Let $H$ be the parallelogram in $\mathbb{R}^{2}$ whose vertices are $(1,1)$, $(3,2)$, $(4,5)$, $(2,4)$. Find the affine map $T$ which sends $(0,0)$ to $(1,1)$, $(1,0)$ to $(3,2)$, $(0,1)$ to $(2,4)$. Show that $\mathbf{J}_{\mathrm{T}} = 5$. Use $T$ to convert the integral
$$
\alpha = \int_{\mathrm{H}}\mathrm{e}^{\mathrm{x} - \mathrm{y}}\mathrm{d}x\mathrm{d}y
$$
to an integral over $\mathbf{I}^{2}$ and thus compute $\alpha$.

##### Solution

---

### Problem 9
Define $(\mathbf{x},\mathbf{y}) = \mathbf{T}(\mathbf{r},\theta)$ on the rectangle
$$
0\leq \mathrm{r}\leq \mathrm{a},\qquad 0\leq \theta \leq 2\pi
$$
by the equations
$$
\mathbf{x} = \mathbf{r}\cos \theta ,\qquad \mathbf{y} = \mathbf{r}\sin \theta .
$$
Show that $T$ maps this rectangle onto the closed disc $D$ with center at $(0,0)$ and radius $a$, that $T$ is one-to-one in the interior of the rectangle, and that $\mathbf{J}_{\mathrm{T}}(\mathbf{r},\theta) = \mathbf{r}$. If $\mathbf{f}\in \mathcal{C}(\mathbf{D})$, prove the formula for integration in polar coordinates:
$$
\int_{\mathrm{D}}\mathrm{f}(\mathbf{x},\mathbf{y})\mathrm{d}\mathbf{x}\mathrm{d}\mathbf{y} = \int_{\mathbf{0}}^{\mathbf{a}}\int_{\mathbf{0}}^{2\pi}\mathrm{f}(\mathbf{T}(\mathbf{r},\theta))\mathbf{r}\mathrm{d}\mathbf{r}\mathrm{d}\theta .
$$
Hint: Let $\mathbf{D}_{0}$ be the interior of $\mathbf{D}$ minus the interval from $(0,0)$ to $(0,a)$. As it stands, Theorem 10.9 applies to continuous functions $f$ whose support lies in $\mathbf{D}_{0}$. To remove this restriction, proceed as in Example 10.4.

##### Solution

---

### Problem 10
Let $\mathbf{a}\to \infty$ in Exercise 10.9 and prove that
$$
\int_{\mathbb{R}^{2}}\mathrm{f}(\mathbf{x},\mathbf{y})\mathrm{d}\mathbf{x}\mathrm{d}\mathbf{y} = \int_{0}^{\infty}\int_{0}^{2\pi}\mathrm{f}(\mathbf{T}(\mathbf{r},\theta))\mathbf{r}\mathrm{d}\mathbf{r}\mathrm{d}\theta
$$
for continuous functions $f$ that decrease sufficiently rapidly as $\left|\mathbf{x}\right| + \left|\mathbf{y}\right|\to \infty$. (Find a more precise formulation.) Apply this to
$$
\mathrm{f}(\mathbf{x},\mathbf{y}) = \exp (-{\mathbf{x}}^{2} - {\mathbf{y}}^{2})
$$
to derive formula (8.101).

##### Solution

---

### Problem 11
Define $(\mathbf{u},\mathbf{v}) = \mathbf{T}(\mathbf{s},\mathbf{t})$ on the strip
$$
0< s< \infty ,\qquad 0< t< 1
$$
by setting $\mathbf{u} = \mathbf{s} - \mathbf{s}\mathbf{t}$, $\mathbf{v} = \mathbf{s}\mathbf{t}$. Show that $T$ is a 1-1 mapping of the strip onto the positive quadrant $Q$ in $\mathbb{R}^{2}$. Show that $\mathbf{J}_{\mathrm{T}}(\mathbf{s},\mathbf{t}) = \mathbf{s}$.
For $\mathbf{x} > 0,\mathbf{y} > 0$, integrate
$$
\mathbf{u}^{\mathbf{x} - 1}\mathbf{e}^{-\mathbf{u}}\mathbf{v}^{\mathbf{y} - 1}\mathbf{e}^{-\mathbf{v}}
$$
over $Q$, use Theorem 10.9 to convert the integral to one over the strip, and derive formula (8.96) in this way.
(For this application, Theorem 10.9 has to be extended so as to cover certain improper integrals. Provide this extension.)

##### Solution

---

### Problem 12
Let $\mathbf{I}^{\mathrm{k}}$ be the set of all $\mathbf{u} = (\mathbf{u}_{1},\ldots ,\mathbf{u}_{\mathbf{k}})\in \mathbb{R}^{\mathbf{k}}$ with $0\leq \mathbf{u}_{\mathrm{i}}\leq 1$ for all $i$; let $\mathbf{Q}^{\mathrm{k}}$ be the set of all $\mathbf{x} = (\mathbf{x}_{1},\ldots ,\mathbf{x}_{\mathbf{k}})\in \mathbb{R}^{\mathbf{k}}$ with $\mathbf{x}_{\mathrm{i}}\geq 0$, $\Sigma \mathbf{x}_{\mathrm{i}}\leq 1$. ($\mathbf{I}^{\mathrm{k}}$ is the unit cube; $\mathbf{Q}^{\mathrm{k}}$ is the standard simplex in $\mathbb{R}^{k}$.) Define $\mathbf{x} = \mathbf{T}(\mathbf{u})$ by
$$
\begin{aligned}
\mathbf{x}_{1} &= \mathbf{u}_{1},\\
\mathbf{x}_{2} &= (1 - \mathbf{u}_{1})\mathbf{u}_{2},\\
&\vdots \\
\mathbf{x}_{k} &= (1 - \mathbf{u}_{1})\cdots (1 - \mathbf{u}_{k - 1})\mathbf{u}_{k}.
\end{aligned}
$$
Show that
$$
\sum_{i = 1}^{k}\mathbf{x}_{i} = 1 - \prod_{i = 1}^{k}(1 - \mathbf{u}_{i}).
$$
Show that $\mathbb{T}$ maps $\mathbb{I}^{k}$ onto $\mathbb{Q}^{k}$, that $\mathbb{T}$ is 1-1 in the interior of $\mathbb{I}^{k}$, and that its inverse $S$ is defined in the interior of $\mathbb{Q}^{k}$ by $\mathbf{u}_{1} = \mathbf{x}_{1}$ and
$$
\mathbf{u}_{i} = \frac{\mathbf{x}_{i}}{1 - \mathbf{x}_{1} - \dots - \mathbf{x}_{i - 1}} \quad \text{for } \mathbf{i} = 2,\ldots ,\mathbf{k}.
$$
Show that
$$
\mathrm{J}_{\mathrm{T}}(\mathbf{u}) = (1 - \mathbf{u}_{1})^{k - 1}(1 - \mathbf{u}_{2})^{k - 2}\cdots (1 - \mathbf{u}_{k - 1}),
$$
and
$$
\mathrm{J}_{\mathrm{S}}(\mathbf{x}) = [(1 - \mathbf{x}_{1})(1 - \mathbf{x}_{1} - \mathbf{x}_{2})\cdots (1 - \mathbf{x}_{1} - \cdots - \mathbf{x}_{k - 1})]^{-1}.
$$

##### Solution

---

### Problem 13
Let $\mathbf{r}_{1},\ldots ,\mathbf{r}_{k}$ be nonnegative integers and prove that
$$
\int_{\mathbb{Q}^{k}}\mathbf{x}_{1}^{\mathbf{r}_{1}}\cdots \mathbf{x}_{k}^{\mathbf{r}_{k}}\mathrm{d}\mathbf{x} = \frac{\mathbf{r}_{1}!\cdots \mathbf{r}_{k}!}{(\mathbf{k} + \mathbf{r}_{1} + \cdots + \mathbf{r}_{k})!}.
$$
Hint: Use Exercise 10.12, Theorems 10.9 and 8.20. Note that the special case $\mathbf{r}_{1} = \dots = \mathbf{r}_{k} = 0$ shows that the volume of $\mathbb{Q}^{k}$ is $1 / k!$.

##### Solution

---

### Problem 14
Prove formula (10.46).

##### Solution

---

### Problem 15
If $\omega$ and $\lambda$ are $\mathbf{k}$- and $\mathbf{m}$-forms, respectively, prove that
$$
\omega \wedge \lambda = (-1)^{\mathrm{k}\mathrm{m}}\lambda \wedge \omega .
$$

##### Solution

---

### Problem 16
If $\mathbf{k}\geq 2$ and $\sigma = [\mathbf{p}_{0},\mathbf{p}_{1},\ldots ,\mathbf{p}_{k}]$ is an oriented affine $\mathbf{k}$-simplex, prove that $\partial^{2}\sigma = 0$ directly from the definition of the boundary operator $\partial$. Deduce from this that $\partial^{2}\Psi = 0$ for every chain $\Psi$.
Hint: For orientation, do it first for $\mathbf{k} = 2,\mathbf{k} = 3$. In general, if $\mathbf{i}< \mathbf{j}$, let $\sigma_{\mathrm{ij}}$ be the $(\mathbf{k} - 2)$-simplex obtained by deleting $\mathbf{p}_{\mathrm{i}}$ and $\mathbf{p}_{\mathrm{j}}$ from $\sigma$. Show that each $\sigma_{\mathrm{ij}}$ occurs twice in $\partial^{2}\sigma$ with opposite sign.

##### Solution

---

### Problem 17
Put $\mathbf{J}^{2} = \tau_{1} + \tau_{2}$, where
$$
\tau_{1} = [0,\mathbf{e}_{1},\mathbf{e}_{1} + \mathbf{e}_{2}],\qquad \tau_{2} = -[0,\mathbf{e}_{2},\mathbf{e}_{2} + \mathbf{e}_{1}].
$$
Explain why it is reasonable to call $\mathbf{J}^{2}$ the positively oriented unit square in $\mathbb{R}^{2}$. Show that $\partial \mathbf{J}^{2}$ is the sum of $4$ oriented affine $1$-simplexes. Find these. What is $\partial (\tau_{1} - \tau_{2})$?

##### Solution

---

### Problem 18
Consider the oriented affine $3$-simplex
$$
\sigma_{1} = [0,\mathbf{e}_{1},\mathbf{e}_{1} + \mathbf{e}_{2},\mathbf{e}_{1} + \mathbf{e}_{2} + \mathbf{e}_{3}]
$$
in $\mathbb{R}^{3}$. Show that $\sigma_{1}$ (regarded as a linear transformation) has determinant $1$. Thus $\sigma_{1}$ is positively oriented.
Let $\sigma_{2},\ldots ,\sigma_{6}$ be five other oriented $3$-simplexes, obtained as follows: There are five permutations $(\mathrm{i}_{1},\mathrm{i}_{2},\mathrm{i}_{3})$ of $(1,2,3)$, distinct from $(1,2,3)$. Associate with each $(\mathrm{i}_{1},\mathrm{i}_{2},\mathrm{i}_{3})$ the simplex
$$
\mathrm{s}(\mathrm{i}_{1},\mathrm{i}_{2},\mathrm{i}_{3})[0,\mathbf{e}_{\mathrm{i}_{1}},\mathbf{e}_{\mathrm{i}_{1}} + \mathbf{e}_{\mathrm{i}_{2}},\mathbf{e}_{\mathrm{i}_{1}} + \mathbf{e}_{\mathrm{i}_{2}} + \mathbf{e}_{\mathrm{i}_{3}}]
$$
where $s$ is the sign that occurs in the definition of the determinant. (This is how $\tau_{2}$ was obtained from $\tau_{1}$ in Exercise 10.17.) Show that $\sigma_{2},\ldots ,\sigma_{6}$ are positively oriented.
Put $\mathbf{J}^{3} = \sigma_{1} + \dots +\sigma_{6}$. Then $\mathbf{J}^{3}$ may be called the positively oriented unit cube in $\mathbb{R}^{3}$. Show that $\partial \mathbf{J}^{3}$ is the sum of $12$ oriented affine $2$-simplexes. (These $12$ triangles cover the surface of the unit cube $\mathbf{I}^{3}$.)
Show that $\mathbf{x} = (\mathbf{x}_{1},\mathbf{x}_{2},\mathbf{x}_{3})$ is in the range of $\sigma_{1}$ if and only if $0\leq \mathbf{x}_{3}\leq \mathbf{x}_{2}\leq \mathbf{x}_{1}\leq 1$. Show that the ranges of $\sigma_{1},\ldots ,\sigma_{6}$ have disjoint interiors and that their union covers $\mathbf{I}^{3}$. (Compare with Exercise 10.13; note that $\mathbf{3!} = 6$.)

##### Solution

---

### Problem 19
Let $\mathbf{J}^{2}$ and $\mathbf{J}^{3}$ be as in Exercise 10.17 and 10.18. Define
$$
\begin{array}{rl}
\mathrm{B}_{01}(\mathbf{u},\mathbf{v}) = (0,\mathbf{u},\mathbf{v}), & \mathrm{B}_{11}(\mathbf{u},\mathbf{v}) = (1,\mathbf{u},\mathbf{v}),\\
\mathrm{B}_{02}(\mathbf{u},\mathbf{v}) = (\mathbf{u},0,\mathbf{v}), & \mathrm{B}_{12}(\mathbf{u},\mathbf{v}) = (\mathbf{u},1,\mathbf{v}),\\
\mathrm{B}_{03}(\mathbf{u},\mathbf{v}) = (\mathbf{u},\mathbf{v},0), & \mathrm{B}_{13}(\mathbf{u},\mathbf{v}) = (\mathbf{u},\mathbf{v},1).
\end{array}
$$
These are affine, and map $\mathbb{R}^{2}$ into $\mathbb{R}^{3}$.
Put $\beta_{\mathrm{ri}} = \mathrm{B}_{\mathrm{ri}}(\mathrm{J}^{2})$, for $\mathbf{r} = 0,1$, $\mathbf{i} = 1,2,3$. Each $\beta_{\mathrm{ri}}$ is an affine-oriented $2$-chain. (See Sec. 10.30.) Verify that
$$
\partial \mathbf{J}^{3} = \sum_{\mathbf{i} = 1}^{3}(-1)^{\mathbf{i}}(\beta_{0\mathbf{i}} - \beta_{1\mathbf{i}}),
$$
in agreement with Exercise 10.18.

##### Solution

---

### Problem 20
State conditions under which the formula
$$
\int_{\Phi}\mathrm{d}\omega = \int_{\partial \Phi}\mathrm{f}\omega -\int_{\Phi}(\mathrm{d}\mathrm{f})\wedge \omega
$$
is valid, and show that it generalizes the formula for integration by parts.
Hint: $\mathrm{d}(\mathrm{f}\omega) = (\mathrm{d}\mathrm{f})\wedge \omega +\mathrm{f}\mathrm{d}\omega$.

##### Solution

---

### Problem 21
As in Example 10.36, consider the $1$-form
$$
\eta = \frac{\mathbf{x}\mathrm{d}\mathbf{y} - \mathbf{y}\mathrm{d}\mathbf{x}}{\mathbf{x}^{2} + \mathbf{y}^{2}}
$$
in $\mathbb{R}^{2} - \{0\}$.
(a) Carry out the computation that leads to formula (10.113) and prove that $\mathrm{d}\eta = 0$.
(b) Let $\gamma (\mathbf{t}) = (\mathbf{r}\cos \mathbf{t},\mathbf{r}\sin \mathbf{t})$, for some $\mathbf{r} > 0$, and let $\Gamma$ be a $\mathcal{C}^{2}$-curve in $\mathbb{R}^{2} - \{0\}$, with parameter interval $[0,2\pi]$, with $\Gamma (0) = \Gamma (2\pi)$, such that the intervals $[\gamma (\mathbf{t}),\Gamma (\mathbf{t})]$ do not contain $\mathbf{0}$ for any $\mathbf{t}\in [0,2\pi]$. Prove that
$$
\int_{\Gamma}\eta = 2\pi .
$$
Hint: For $0\leq \mathbf{t}\leq 2\pi$, $0\leq \mathbf{u}\leq 1$, define
$$
\Phi (\mathbf{t},\mathbf{u}) = (1 - \mathbf{u})\Gamma (\mathbf{t}) + \mathbf{u}\gamma (\mathbf{t}).
$$
Then $\Phi$ is a $2$-surface in $\mathbb{R}^{2} - \{0\}$ whose parameter domain is the indicated rectangle. Because of cancellations (as in Example 10.32),
$$
\partial \Phi = \Gamma -\gamma .
$$
Use Stokes' theorem to deduce that
$$
\int_{\Gamma}\eta = \int_{\gamma}\eta
$$
because $\mathrm{d}\eta = 0$.
(c) Take $\Gamma (\mathrm{t}) = (\mathrm{a}\cos \mathrm{t},\mathrm{b}\sin \mathrm{t})$ where $\mathrm{a} > 0$, $\mathrm{b} > 0$ are fixed. Use part (b) to show that
$$
\int_{0}^{2\pi}\frac{\mathrm{ab}}{\mathrm{a}^{2}\cos^{2}\mathrm{t} + \mathrm{b}^{2}\sin^{2}\mathrm{t}}\mathrm{d}\mathrm{t} = 2\pi .
$$
(d) Show that
$$
\eta = \mathrm{d}\left(\arctan \frac{\mathrm{y}}{\mathrm{x}}\right)
$$
in any convex open set in which $\mathrm{x}\neq 0$ and that
$$
\eta = \mathrm{d}\left(-\arctan \frac{\mathrm{x}}{\mathrm{y}}\right)
$$
in any convex open set in which $\mathrm{y}\neq 0$.
Explain why this justifies the notation $\eta = \mathrm{d}\theta$ in spite of the fact that $\eta$ is not exact in $\mathbb{R}^{2} - \{0\}$.
(e) Show that (b) can be derived from (d).
(f) If $\Gamma$ is any closed $\mathcal{C}^{1}$-curve in $\mathbb{R}^{2} - \{0\}$, prove that
$$
\frac{1}{2\pi}\int_{\Gamma}\eta = \mathrm{Ind}(\Gamma).
$$
(See Exercise 8.23 for the definition of the index of a curve.)

##### Solution

---

### Problem 22
As in Example 10.37, define $\zeta$ in $\mathbb{R}^{3} - \{0\}$ by
$$
\zeta = \frac{\mathrm{x}\mathrm{d}\mathrm{y}\wedge\mathrm{d}\mathrm{z} + \mathrm{y}\mathrm{d}\mathrm{z}\wedge\mathrm{d}\mathrm{x} + \mathrm{z}\mathrm{d}\mathrm{x}\wedge\mathrm{d}\mathrm{y}}{\mathrm{r}^{3}}
$$
where $\mathrm{r} = (\mathrm{x}^{2} + \mathrm{y}^{2} + \mathrm{z}^{2})^{1 / 2}$; let $D$ be the rectangle given by $0\leq \mathrm{u}\leq \pi$, $0\leq \mathrm{v}\leq 2\pi$, and let $\Sigma$ be the $2$-surface in $\mathbb{R}^{3}$ with parameter domain $D$, given by
$$
\mathrm{x} = \sin \mathrm{u}\cos \mathrm{v},\qquad \mathrm{y} = \sin \mathrm{u}\sin \mathrm{v},\qquad \mathrm{z} = \cos \mathrm{u}.
$$
(a) Prove that $\mathrm{d}\zeta = 0$ in $\mathbb{R}^{3} - \{0\}$.
(b) Let $S$ denote the restriction of $\Sigma$ to a parameter domain $\mathbb{E}\subset \mathbb{D}$. Prove that
$$
\int_{S}\zeta = \int_{\mathbb{E}}\sin \mathrm{u}\,\mathrm{d}\mathrm{u}\mathrm{d}\mathrm{v} = \mathrm{A}(\mathrm{S}),
$$
where $A$ denotes area, as in Theorem 10.43. Note that this contains (10.115) as a special case.
(c) Suppose $\mathrm{g},\mathrm{h}_{1},\mathrm{h}_{2},\mathrm{h}_{3}$ are $\mathcal{C}^{2}$-functions on $[0,1]$, $\mathrm{g} > 0$. Let $(\mathrm{x},\mathrm{y},\mathrm{z}) = \Phi (\mathrm{s},\mathrm{t})$ define a $2$-surface $\Phi$ with parameter domain $\mathrm{I}^{2}$, by
$$
\mathrm{x} = \mathrm{g}(\mathrm{t})\mathrm{h}_{1}(\mathrm{s}),\qquad \mathrm{y} = \mathrm{g}(\mathrm{t})\mathrm{h}_{2}(\mathrm{s}),\qquad \mathrm{z} = \mathrm{g}(\mathrm{t})\mathrm{h}_{3}(\mathrm{s}).
$$
Prove that
$$
\int_{\Phi}\zeta = 0,
$$
directly from (10.35).
Note the shape of range $\Phi$: For fixed $\mathrm{s}$, $\Phi (\mathrm{s},\mathrm{t})$ runs over an interval on a line through $0$. The range of $\Phi$ thus lies in a "cone" with vertex at the origin.
(d) Let $E$ be a closed rectangle in $D$ with edges parallel to those of $D$. Suppose $f \in C^{2}(D)$, $f > 0$. Let $\Omega$ be the $2$-surface with parameter domain $E$, defined by
$$
\Omega (\mathbf{u},\mathbf{v}) = \mathbf{f}(\mathbf{u},\mathbf{v})\Sigma (\mathbf{u},\mathbf{v}).
$$
Define $S$ as in (b) and prove that
$$
\int_{\Omega}\zeta = \int_{S}\zeta = A(S).
$$
(Since $S$ is the "radial projection" of $\Omega$ into the unit sphere, this result makes it reasonable to call $\int_{\Omega}\zeta$ the "solid angle" subtended by the range of $\Omega$ at the origin.)
Hint: Consider the $3$-surface $\Psi$ given by
$$
\Psi (\mathbf{t},\mathbf{u},\mathbf{v}) = [1 - \mathbf{t} + \mathbf{t}\mathbf{f}(\mathbf{u},\mathbf{v})]\Sigma (\mathbf{u},\mathbf{v}),
$$
where $(\mathbf{u},\mathbf{v})\in \mathbb{E}$, $0\leq \mathbf{t}\leq 1$. For fixed $\mathbf{v}$, the mapping $(\mathbf{t},\mathbf{u})\to \Psi (\mathbf{t},\mathbf{u},\mathbf{v})$ is a $2$-surface $\Phi$ to which (c) can be applied to show that $\int_{\Phi}\zeta = 0$. The same thing holds when $u$ is fixed. By (a) and Stokes' theorem,
$$
\int_{\partial \Psi}\zeta = \int_{\Psi}\mathrm{d}\zeta = 0.
$$
(e) Put $\lambda = -(\mathbf{z} / r)\eta$, where
$$
\eta = \frac{\mathbf{x}\mathrm{d}\mathbf{y} - \mathbf{y}\mathrm{d}\mathbf{x}}{\mathbf{x}^{2} + \mathbf{y}^{2}},
$$
as in Exercise 10.21. Then $\lambda$ is a $1$-form in the open set $V\subset \mathbb{R}^{3}$ in which $\mathbf{x}^{2} + \mathbf{y}^{2} > 0$. Show that $\zeta$ is exact in $V$ by showing that
$$
\zeta = \mathrm{d}\lambda .
$$
(f) Derive (d) from (e), without using (c).
Hint: To begin with, assume $0< \mathbf{u}< \pi$ on $E$. By (e),
$$
\int_{\Omega}\zeta = \int_{\partial \Omega}\lambda \quad \mathrm{and}\quad \int_{S}\zeta = \int_{\partial S}\lambda .
$$
Show that the two integrals of $\lambda$ are equal, by using part (d) of Exercise 10.21, and by noting that $\mathbf{z} / r$ is the same at $\Sigma (\mathbf{u},\mathbf{v})$ as at $\Omega (\mathbf{u},\mathbf{v})$.
(g) Is $\zeta$ exact in the complement of every line through the origin?

##### Solution

---

### Problem 23
Fix $n$. Define $\mathbf{r}_{\mathbf{k}} = (\mathbf{x}_{1}^{2} + \dots +\mathbf{x}_{\mathbf{k}}^{2})^{1 / 2}$ for $1\leq \mathbf{k}\leq \mathbf{n}$, let $\mathbf{E}_{\mathbf{k}}$ be the set of all $\mathbf{x}\in \mathbb{R}^{n}$ at which $\mathbf{r}_{\mathbf{k}} > 0$, and let $\omega_{\mathbf{k}}$ be the $(\mathbf{k} - 1)$-form defined in $\mathbf{E}_{\mathbf{k}}$ by
$$
\omega_{\mathbf{k}} = (\mathbf{r}_{\mathbf{k}})^{- \mathbf{k}}\sum_{\mathbf{i} = 1}^{\mathbf{k}}(-1)^{\mathbf{i} - 1}\mathbf{x}_{\mathbf{i}}\,\mathrm{d}\mathbf{x}_{1}\wedge \dots \wedge \mathrm{d}\mathbf{x}_{\mathbf{i} - 1}\wedge \mathrm{d}\mathbf{x}_{\mathbf{i} + 1}\wedge \dots \wedge \mathrm{d}\mathbf{x}_{\mathbf{k}}.
$$
Note that $\omega_{2} = \eta$, $\omega_{3} = \zeta$, in the terminology of Exercises 10.21 and 10.22. Note also that
$$
\mathbf{E}_{1}\subset \mathbf{E}_{2}\subset \dots \subset \mathbf{E}_{n} = \mathbb{R}^{n} - \{0\}.
$$
(a) Prove that $\mathrm{d}\omega_{\mathbf{k}} = 0$ in $\mathbf{E}_{\mathbf{k}}$.
(b) For $\mathbf{k} = 2,\ldots ,\mathbf{n}$, prove that $\omega_{\mathbf{k}}$ is exact in $\mathbf{E}_{\mathbf{k} - 1}$ by showing that
$$
\omega_{\mathbf{k}} = \mathrm{d}(f_{\mathbf{k}}\omega_{\mathbf{k} - 1}) = (\mathrm{d}f_{\mathbf{k}})\wedge \omega_{\mathbf{k} - 1},
$$
where $\mathbf{f}_{\mathbf{k}}(\mathbf{x}) = (- 1)^{\mathbf{k}}\mathbf{g}_{\mathbf{k}}(\mathbf{x}_{\mathbf{k}} / \mathbf{r}_{\mathbf{k}})$ and
$$
\mathbf{g}_{\mathbf{k}}(\mathbf{t}) = \int_{-1}^{\mathbf{t}}(1 - \mathbf{s}^{2})^{(k - 3) / 2}\mathrm{d}\mathbf{s}\qquad (-1< \mathbf{t}< 1).
$$
Hint: $\mathbf{f}_{\mathbf{k}}$ satisfies the differential equations
$$
\mathbf{x}\cdot (\nabla \mathbf{f}_{\mathbf{k}})(\mathbf{x}) = 0
$$
and
$$
(\mathrm{D}_{\mathrm{k}}\mathrm{f}_{\mathrm{k}})(\mathbf{x}) = \frac{(-1)^{\mathrm{k}}(\mathrm{r}_{\mathrm{k} - 1})^{\mathrm{k} - 1}}{(\mathrm{r}_{\mathrm{k}})^{\mathrm{k}}}.
$$
(c) Is $\omega_{\mathrm{n}}$ exact in $\mathbf{E}_{\mathrm{n}}$?
(d) Note that (b) is a generalization of part (e) of Exercise 10.22. Try to extend some of the other assertions of Exercises 10.21 and 10.22 to $\omega_{\mathrm{n}}$, for arbitrary $\mathbf{n}$.

##### Solution

---

### Problem 24
Let $\omega = \Sigma \mathbf{a}_{\mathrm{i}}(\mathbf{x})\mathrm{d}\mathbf{x}_{\mathrm{i}}$ be a $1$-form of class $\mathcal{C}^{2}$ in a convex open set $\mathbf{E}\subset \mathbb{R}^{\mathrm{n}}$. Assume $\mathrm{d}\omega = 0$ and prove that $\omega$ is exact in $\mathbf{E}$, by completing the following outline:
Fix $\mathbf{p}\in \mathbf{E}$. Define
$$
\mathbf{f}(\mathbf{x}) = \int_{[\mathbf{p},\mathbf{x}]}\omega \qquad (\mathbf{x}\in \mathbf{E}).
$$
Apply Stokes' theorem to affine-oriented $2$-simplexes $[\mathbf{p},\mathbf{x},\mathbf{y}]$ in $\mathbf{E}$. Deduce that
$$
\mathbf{f}(\mathbf{y}) - \mathbf{f}(\mathbf{x}) = \sum_{\mathbf{i} = 1}^{\mathbf{n}}(\mathbf{y}_{\mathbf{i}} - \mathbf{x}_{\mathbf{i}})\int_{0}^{1}\mathbf{a}_{\mathbf{i}}((1 - \mathbf{t})\mathbf{x} + \mathbf{t}\mathbf{y})\mathrm{d}\mathbf{t}
$$
for $\mathbf{x}\in \mathbf{E},\mathbf{y}\in \mathbf{E}$. Hence $(\mathrm{D}_{\mathrm{i}}\mathrm{f})(\mathbf{x}) = \mathbf{a}_{\mathrm{i}}(\mathbf{x})$.

##### Solution

---

### Problem 25
Assume that $\omega$ is a $1$-form in an open set $\mathbf{E}\subset \mathbb{R}^{\mathrm{n}}$ such that
$$
\int_{\gamma}\omega = 0
$$
for every closed curve $\gamma$ in $\mathbf{E}$ of class $\mathcal{C}^{1}$. Prove that $\omega$ is exact in $\mathbf{E}$, by imitating part of the argument sketched in Exercise 10.24.

##### Solution

---

### Problem 26
Assume $\omega$ is a $1$-form in $\mathbb{R}^{3} - \{0\}$ of class $\mathcal{C}^{1}$ such that $\mathrm{d}\omega = 0$. Prove that $\omega$ is exact in $\mathbb{R}^{3} - \{0\}$. Hint: Every closed continuously differentiable curve in $\mathbb{R}^{3} - \{0\}$ is the boundary of a $2$-surface in $\mathbb{R}^{3} - \{0\}$. Apply Stokes' theorem and Exercise 10.25.

##### Solution

---

### Problem 27
Let $\mathbf{E}$ be an open $3$-cell in $\mathbb{R}^{3}$ with edges parallel to the coordinate axes. Suppose $(\mathbf{a},\mathbf{b},\mathbf{c})\in \mathbf{E}$, $\mathbf{f}_{\mathrm{i}}\in \mathcal{C}^{1}(\mathbf{E})$ for $\mathbf{i} = 1,2,3$,
$$
\omega = \mathbf{f}_{1}\mathrm{d}\mathbf{y}\wedge \mathrm{d}z + \mathbf{f}_{2}\mathrm{d}z\wedge \mathrm{d}x + \mathbf{f}_{3}\mathrm{d}x\wedge \mathrm{d}y,
$$
and assume that $\mathrm{d}\omega = 0$ in $\mathbf{E}$. Define
$$
\lambda = g_{1}\mathrm{d}x + g_{2}\mathrm{d}y
$$
where
$$
\begin{aligned}
g_{1}(\mathbf{x},\mathbf{y},\mathbf{z}) &= \int_{\mathbf{c}}^{\mathbf{z}}f_{2}(\mathbf{x},\mathbf{y},\mathbf{s})\mathrm{d}\mathbf{s} - \int_{\mathbf{b}}^{\mathbf{y}}f_{3}(\mathbf{x},\mathbf{t},\mathbf{c})\mathrm{d}\mathbf{t},\\
g_{2}(\mathbf{x},\mathbf{y},\mathbf{z}) &= -\int_{\mathbf{c}}^{\mathbf{z}}f_{1}(\mathbf{x},\mathbf{y},\mathbf{s})\mathrm{d}\mathbf{s},
\end{aligned}
$$
for $(\mathbf{x},\mathbf{y},\mathbf{z})\in \mathbf{E}$. Prove that $\mathrm{d}\lambda = \omega$ in $\mathbf{E}$.
Evaluate these integrals when $\omega = \zeta$ and thus find the form $\lambda$ that occurs in part (e) of Exercise 10.22.

##### Solution

---

### Problem 28
Fix $\mathbf{b} > \mathbf{a} > 0$, define
$$
\Phi (\mathbf{r},\theta) = (\mathbf{r}\cos \theta ,\mathbf{r}\sin \theta)
$$
for $\mathbf{a}\leq \mathbf{r}\leq \mathbf{b}$, $0\leq \theta \leq 2\pi$. (The range of $\Phi$ is an annulus in $\mathbb{R}^{2}$.) Put $\omega = \mathbf{x}^{3}\,\mathrm{d}\mathbf{y}$, and compute both
$$
\int_{\Phi}\mathrm{d}\omega \quad \mathrm{and}\quad \int_{\partial \Phi}\omega
$$
to verify that they are equal.

##### Solution

---

### Problem 29
Prove the existence of a function $\alpha$ with the properties needed in the proof of Theorem 10.38, and prove that the resulting function $\mathbf{F}$ is of class $\mathcal{C}^{1}$. (Both assertions become trivial if $\mathbf{E}$ is an open cell or an open ball, since $\alpha$ can then be taken to be a constant. Refer to Theorem 9.42.)

##### Solution

---

### Problem 30
If $\mathbf{N}$ is the vector given by (10.135), prove that
$$
\mathrm{det}\begin{pmatrix}
\frac{\partial y}{\partial u} & \frac{\partial y}{\partial v}\\
\frac{\partial z}{\partial u} & \frac{\partial z}{\partial v}
\end{pmatrix}^{2} + \mathrm{det}\begin{pmatrix}
\frac{\partial z}{\partial u} & \frac{\partial z}{\partial v}\\
\frac{\partial x}{\partial u} & \frac{\partial x}{\partial v}
\end{pmatrix}^{2} + \mathrm{det}\begin{pmatrix}
\frac{\partial x}{\partial u} & \frac{\partial x}{\partial v}\\
\frac{\partial y}{\partial u} & \frac{\partial y}{\partial v}
\end{pmatrix}^{2} = |\mathbf{N}|^{2}.
$$
Also, verify Eq. (10.137).

##### Solution

---

### Problem 31
Let $\mathbf{E}\subset \mathbb{R}^{3}$ be open, suppose $g\in \mathcal{C}^{2}(\mathbb{E})$, $\mathbf{h}\in \mathcal{C}^{2}(\mathbb{E})$, and consider the vector field
$$
\mathbf{F} = g\nabla \mathbf{h}.
$$
(a) Prove that
$$
\nabla \cdot \mathbf{F} = g\nabla^{2}\mathbf{h} + (\nabla g)\cdot (\nabla \mathbf{h})
$$
where $\nabla^{2}\mathbf{h} = \nabla \cdot (\nabla \mathbf{h}) = \Sigma \partial^{2}\mathbf{h} / \partial \mathbf{x}_{1}^{2}$ is the so-called "Laplacian" of $\mathbf{h}$.
(b) If $\Omega$ is a closed subset of $\mathbf{E}$ with positively oriented boundary $\partial \Omega$ (as in Theorem 10.51), prove that
$$
\int_{\Omega}\left[g\nabla^{2}\mathbf{h} + (\nabla g)\cdot (\nabla \mathbf{h})\right]\mathrm{d}V = \int_{\partial \Omega}g\frac{\partial\mathbf{h}}{\partial\mathbf{n}}\mathrm{d}A
$$
where (as is customary) we have written $\partial \mathbf{h} / \partial \mathbf{n}$ in place of $(\nabla \mathbf{h})\cdot \mathbf{n}$. (Thus $\partial \mathbf{h} / \partial \mathbf{n}$ is the directional derivative of $\mathbf{h}$ in the direction of the outward normal to $\partial \Omega$, the so-called normal derivative of $\mathbf{h}$.) Interchange $g$ and $\mathbf{h}$ and subtract the resulting formula from the first one to obtain
$$
\int_{\Omega}(g\nabla^{2}\mathbf{h} - \mathbf{h}\nabla^{2}g)\mathrm{d}V = \int_{\partial \Omega}\left(g\frac{\partial\mathbf{h}}{\partial\mathbf{n}} -\mathbf{h}\frac{\partial g}{\partial\mathbf{n}}\right)\mathrm{d}A.
$$
These two formulas are usually called Green's identities.
(c) Assume that $\mathbf{h}$ is harmonic in $\mathbf{E}$; this means that $\nabla^{2}\mathbf{h} = 0$. Take $g = 1$ and conclude that
$$
\int_{\partial \Omega}\frac{\partial\mathbf{h}}{\partial\mathbf{n}}\mathrm{d}A = 0.
$$
Take $g = \mathbf{h}$ and conclude that $\mathbf{h} = 0$ in $\Omega$ if $\mathbf{h} = 0$ on $\partial \Omega$.
(d) Show that Green's identities are also valid in $\mathbb{R}^{2}$.

##### Solution

---

### Problem 32
Fix $\delta$, $0< \delta < 1$. Let $\mathbf{D}$ be the set of all $(\theta ,\mathbf{t})\in \mathbb{R}^{2}$ such that $0\leq \theta \leq \pi$, $- \delta \leq \mathbf{t}\leq \delta$. Let $\Phi$ be the $2$-surface in $\mathbb{R}^{3}$, with parameter domain $\mathbf{D}$, given by
$$
\begin{aligned}
\mathbf{x} &= (1 - \mathrm{t}\sin \theta)\cos 2\theta,\\
\mathbf{y} &= (1 - \mathrm{t}\sin \theta)\sin 2\theta,\\
\mathbf{z} &= \mathrm{t}\cos \theta,
\end{aligned}
$$
where $(\mathbf{x},\mathbf{y},\mathbf{z}) = \Phi (\theta ,\mathbf{t})$. Note that $\Phi (\pi ,\mathbf{t}) = \Phi (0, - \mathbf{t})$, and that $\Phi$ is one-to-one on the rest of $\mathbf{D}$.
The range $M = \Phi (\mathrm{D})$ of $\Phi$ is known as a Möbius band. It is the simplest example of a nonorientable surface.
Prove the various assertions made in the following description: Put $\mathbf{p}_1 = (0, - \delta)$, $\mathbf{p}_2 = (\pi , - \delta)$, $\mathbf{p}_3 = (\pi ,\delta)$, $\mathbf{p}_4 = (0,\delta)$, $\mathbf{p}_5 = \mathbf{p}_1$. Put $\gamma_{\mathrm{i}} = [\mathbf{p}_{\mathrm{i}},\mathbf{p}_{\mathrm{i} + 1}]$, $\mathrm{i} = 1,\ldots ,4$, and put $\Gamma_{\mathrm{i}} = \Phi \circ \gamma_{\mathrm{i}}$. Then
$$
\partial \Phi = \Gamma_{1} + \Gamma_{2} + \Gamma_{3} + \Gamma_{4}.
$$
Put $\mathbf{a} = (1,0, - \delta)$, $\mathbf{b} = (1,0,\delta)$. Then
$$
\Phi (\mathbf{p}_1) = \Phi (\mathbf{p}_3) = \mathbf{a},\qquad \Phi (\mathbf{p}_2) = \Phi (\mathbf{p}_4) = \mathbf{b},
$$
and $\partial \Phi$ can be described as follows.
$\Gamma_{1}$ spirals up from $\mathbf{a}$ to $\mathbf{b}$; its projection into the $(\mathbf{x},\mathbf{y})$-plane has winding number $+1$ around the origin. (See Exercise 8.23.)
$\Gamma_{2} = [\mathbf{b},\mathbf{a}]$.
$\Gamma_{3}$ spirals up from $\mathbf{a}$ to $\mathbf{b}$; its projection into the $(\mathbf{x},\mathbf{y})$-plane has winding number $-1$ around the origin.
$\Gamma_{4} = [\mathbf{b},\mathbf{a}]$.
Thus $\partial \Phi = \Gamma_{1} + \Gamma_{3} + 2\Gamma_{2}$.
If we go from $\mathbf{a}$ to $\mathbf{b}$ along $\Gamma_{1}$ and continue along the "edge" of $M$ until we return to $\mathbf{a}$, the curve traced out is
$$
\Gamma = \Gamma_{1} - \Gamma_{3},
$$
which may also be represented on the parameter interval $[0,2\pi]$ by the equations
$$
\begin{aligned}
\mathbf{x} &= (1+\delta\sin\theta)\cos2\theta,\\
\mathbf{y} &= (1+\delta\sin\theta)\sin2\theta,\\
\mathbf{z} &= -\delta\cos\theta.
\end{aligned}
$$
It should be emphasized that $\Gamma \neq \partial \Phi$: Let $\eta$ be the $1$-form discussed in Exercises 10.21 and 10.22. Since $\mathrm{d}\eta = 0$, Stokes' theorem shows that
$$
\int_{\partial \Phi}\eta = 0.
$$
But although $\Gamma$ is the "geometric" boundary of $M$, we have
$$
\int_{\Gamma}\eta = 4\pi .
$$
In order to avoid this possible source of confusion, Stokes' formula (Theorem 10.50) is frequently stated only for orientable surfaces $\Phi$.

##### Solution

---