---
prev: "[[Ru;PMA 4]]"
next: "[[Ru;PMA 6]]"
aliases:
  - Chapter 5
  - Differentiation
---
### Problem 1
Let $f$ be defined for all real $x$, and suppose that
$$
|\mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y})|\leq (\mathbf{x} - \mathbf{y})^{2}.
$$
for all real $\mathbf{x}$ and $\mathbf{y}$. Prove that $f$ is constant.

##### Solution

---

### Problem 2
Suppose $\mathbf{f}^{\prime}(\mathbf{x}) > 0$ in $(a,b)$. Prove that $f$ is strictly increasing on $(a,b)$, and let $g$ be its inverse function. Prove that $g$ is differentiable and that
$$
g^{\prime}(\mathbf{f}(\mathbf{x})) = \frac{1}{\mathbf{f}^{\prime}(\mathbf{x})}\qquad (\mathbf{a}< \mathbf{x}< \mathbf{b}).
$$

##### Solution

---

### Problem 3
Suppose $g$ is a real function on $\mathbb{R}^{1}$ with bounded derivative (say $|g^{\prime}|\leq M$). Fix $\epsilon >0$ and define $\mathbf{f}(\mathbf{x}) = \mathbf{x} + \epsilon \mathbf{g}(\mathbf{x})$. Prove that $f$ is one-to-one if $\epsilon$ is small enough. (A set of admissible values of $\epsilon$ can be determined which depends only on $M$.)

##### Solution

---

### Problem 4
If
$$
\mathrm{C}_{0} + \frac{\mathrm{C}_{1}}{2} +\dots +\frac{\mathrm{C}_{\mathrm{n} - 1}}{\mathrm{n}} +\frac{\mathrm{C}_{\mathrm{n}}}{\mathrm{n} + 1} = 0,
$$
where $\mathrm{C}_{0},\ldots ,\mathrm{C}_{\mathrm{n}}$ are real constants, prove that the equation
$$
\mathrm{C}_{0} + \mathrm{C}_{1}\mathbf{x} + \dots +\mathrm{C}_{\mathrm{n} - 1}\mathbf{x}^{\mathrm{n} - 1} + \mathrm{C}_{\mathrm{n}}\mathbf{x}^{\mathrm{n}} = 0
$$
has at least one real root between $0$ and $1$.

##### Solution

---

### Problem 5
Suppose $f$ is defined and differentiable for every $\mathbf{x} > 0$ and $\mathbf{f}^{\prime}(\mathbf{x})\to 0$ as $\mathbf{x}\to +\infty$. Put $\mathbf{g}(\mathbf{x}) = \mathbf{f}(\mathbf{x} + 1) - \mathbf{f}(\mathbf{x})$. Prove that $\mathbf{g}(\mathbf{x})\to 0$ as $\mathbf{x}\to +\infty$.

##### Solution

---

### Problem 6
Suppose
(a) $f$ is continuous for $\mathbf{x}\geq 0$,
(b) $\mathbf{f}^{\prime}(\mathbf{x})$ exists for $\mathbf{x} > 0$,
(c) $\mathbf{f}(0) = 0$,
(d) $\mathbf{f}^{\prime}$ is monotonically increasing.
Put
$$
\mathbf{g}(\mathbf{x}) = \frac{\mathbf{f}(\mathbf{x})}{\mathbf{x}}\qquad (\mathbf{x} > 0)
$$
and prove that $\mathbf{g}$ is monotonically increasing.

##### Solution

---

### Problem 7
Suppose $\mathbf{f}^{\prime}(\mathbf{x})$, $\mathbf{g}^{\prime}(\mathbf{x})$ exist, $\mathbf{g}^{\prime}(\mathbf{x})\neq 0$ and $\mathbf{f}(\mathbf{x}) = \mathbf{g}(\mathbf{x}) = 0$. Prove that
$$
\lim_{\mathbf{t}\to \mathbf{x}}\frac{\mathbf{f}(\mathbf{t})}{\mathbf{g}(\mathbf{t})} = \frac{\mathbf{f}^{\prime}(\mathbf{x})}{\mathbf{g}^{\prime}(\mathbf{x})}.
$$
(This also holds for complex functions.)

##### Solution

---

### Problem 8
Suppose $\mathbf{f}^{\prime}$ is continuous on $[a,b]$ and $\epsilon >0$. Prove that there exists $\delta >0$ such that
$$
\left|\frac{\mathbf{f}(\mathbf{t}) - \mathbf{f}(\mathbf{x})}{\mathbf{t} - \mathbf{x}} -\mathbf{f}^{\prime}(\mathbf{x})\right|< \epsilon
$$
whenever $0< |\mathbf{t} - \mathbf{x}|< \delta$, $\mathbf{a}\leq \mathbf{x}\leq \mathbf{b}$, $\mathbf{a}\leq \mathbf{t}\leq \mathbf{b}$. (This could be expressed by saying that $f$ is uniformly differentiable on $[a,b]$ if $\mathbf{f}^{\prime}$ is continuous on $[a,b]$.) Does this hold for vector-valued functions too?

##### Solution

---

### Problem 9
Let $f$ be a continuous real function on $\mathbb{R}^{1}$, of which it is known that $\mathbf{f}^{\prime}(\mathbf{x})$ exists for all $\mathbf{x}\neq 0$ and that $\mathbf{f}^{\prime}(\mathbf{x})\to 3$ as $\mathbf{x}\to 0$. Does it follow that $\mathbf{f}^{\prime}(0)$ exists?

##### Solution

---

### Problem 10
Suppose $f$ and $g$ are complex differentiable functions on $(0,1)$, $\mathbf{f}(\mathbf{x})\to 0$, $\mathbf{g}(\mathbf{x})\to 0$, $\mathbf{f}^{\prime}(\mathbf{x})\to \mathbf{A}$, $\mathbf{g}^{\prime}(\mathbf{x})\to \mathbf{B}$ as $\mathbf{x}\to 0$, where $A$ and $B$ are complex numbers and $\mathbf{B}\neq 0$. Prove that
$$
\lim_{\mathbf{x}\to 0}\frac{\mathbf{f}(\mathbf{x})}{\mathbf{g}(\mathbf{x})} = \frac{\mathbf{A}}{\mathbf{B}}.
$$
Compare with Example 5.18. Hint:
$$
\frac{\mathbf{f}(\mathbf{x})}{\mathbf{g}(\mathbf{x})} = \left\{\frac{\mathbf{f}(\mathbf{x})}{\mathbf{x}} -\mathbf{A}\right\} \cdot \frac{\mathbf{x}}{\mathbf{g}(\mathbf{x})} +\mathbf{A}\cdot \frac{\mathbf{x}}{\mathbf{g}(\mathbf{x})}.
$$
Apply Theorem 5.13 to the real and imaginary parts of $\mathbf{f}(\mathbf{x}) / \mathbf{x}$ and $\mathbf{g}(\mathbf{x}) / \mathbf{x}$.

##### Solution

---

### Problem 11
Suppose $f$ is defined in a neighborhood of $\mathbf{x}$, and suppose $\mathbf{f}^{\prime}(\mathbf{x})$ exists. Show that
$$
\lim_{\mathbf{h}\to 0}\frac{\mathbf{f}(\mathbf{x} + \mathbf{h}) + \mathbf{f}(\mathbf{x} - \mathbf{h}) - 2\mathbf{f}(\mathbf{x})}{\mathbf{h}^{2}} = \mathbf{f}^{\prime \prime}(\mathbf{x}).
$$
Show by example that the limit may exist even if $\mathbf{f}^{\prime \prime}(\mathbf{x})$ does not. Hint: Use Theorem 5.13.

##### Solution

---

### Problem 12
If $\mathbf{f}(\mathbf{x}) = |\mathbf{x}|^{3}$, compute $\mathbf{f}^{\prime}(\mathbf{x})$, $\mathbf{f}^{\prime \prime}(\mathbf{x})$ for all real $\mathbf{x}$, and show that $\mathbf{f}^{(3)}(0)$ does not exist.

##### Solution

---

### Problem 13
Suppose $a$ and $c$ are real numbers, $c > 0$, and $f$ is defined on $[- 1,1]$ by
[CODE BLOCK BEGIN]
(Equation placeholder from PDF: equation[[357, 760, 635, 802]])
[CODE BLOCK END]

Prove the following statements:
(a) $f$ is continuous if and only if $\mathbf{a} > 0$.
(b) $\mathbf{f}^{\prime}(0)$ exists if and only if $\mathbf{a} > 1$.
(c) $\mathbf{f}^{\prime}$ is bounded if and only if $\mathbf{a}\geq 1 + \mathbf{c}$.
(d) $\mathbf{f}^{\prime}$ is continuous if and only if $\mathbf{a} > 1 + \mathbf{c}$.
(e) $f^{\prime \prime}(0)$ exists if and only if $\alpha >2 + c$.
(f) $f^{\prime \prime}$ is bounded if and only if $\alpha \geq 2 + 2c$.
(g) $f^{\prime \prime}$ is continuous if and only if $\alpha >2 + 2c$.

##### Solution

---

### Problem 14
Let $f$ be a differentiable real function defined on $(a,b)$. Prove that $f$ is convex if and only if $f^{\prime}$ is monotonically increasing. Assume next that $f^{\prime \prime}(x)$ exists for every $x\in (a,b)$ and prove that $f$ is convex if and only if $f^{\prime \prime}(x)\geq 0$ for all $x\in (a,b)$.

##### Solution

---

### Problem 15
Suppose $\alpha \in \mathbb{R}^{1}$, $f$ is a twice-differentiable real function on $(a,\infty)$, and $M_0,M_1,M_2$ are the least upper bounds of $|f(x)|,|f^{\prime}(x)|,|f^{\prime \prime}(x)|$ respectively, on $(a,\infty)$. Prove that
$$
M_1^2\leq 4M_0M_2.
$$
Hint: If $\mathrm{h} > 0$, Taylor's theorem shows that
$$
f^{\prime}(x) = \frac{1}{2\mathrm{h}}\left[\mathrm{f}(\mathrm{x} + 2\mathrm{h}) - \mathrm{f}(\mathrm{x})\right] - \mathrm{h}\mathrm{f}^{\prime \prime}(\xi)
$$
for some $\xi \in (x,x + 2h)$. Hence
$$
|f^{\prime}(x)|\leq \mathrm{h}M_2 + \frac{M_0}{\mathrm{h}}.
$$
To show that $M_1^2 = 4M_0M_2$ can actually happen, take $\alpha = - 1$, define
[CODE BLOCK BEGIN]
(Equation placeholder from PDF: equation[[364, 411, 630, 470]])
[CODE BLOCK END]
and show that $M_0 = 1,M_1 = 4$ and $M_2 = 4$.
Does $M_1^2\leq 4M_0M_2$ hold for vector-valued functions too?

##### Solution

---

### Problem 16
Suppose $f$ is twice-differentiable on $(0,\infty)$, $f^{\prime \prime}$ is bounded on $(0,\infty)$, and $f(x)\to 0$ as $x\to \infty$. Prove that $f^{\prime}(x)\to 0$ as $x\to \infty$. Hint: Let $\alpha \to \infty$ in Exercise 5.15.

##### Solution

---

### Problem 17
Suppose $f$ is a real, three times differentiable function on $[- 1,1]$, such that
$$
\mathrm{f}(-1) = 0,\qquad \mathrm{f}(0) = 0,\qquad \mathrm{f}(1) = 1,\qquad \mathrm{f}^{\prime}(0) = 0.
$$
Prove that $f^{(3)}(x)\geq 3$ for some $x\in (- 1,1)$. Note that equality holds for $(x^{3} + x^{2}) / 2$.
Hint: Use Theorem 5.15, with $\alpha = 0$ and $\beta = \pm 1$, to show that there exist $s\in (0,1)$ and $t\in (- 1,0)$ such that
$$
f^{(3)}(s) + f^{(3)}(t) = 6.
$$

##### Solution

---

### Problem 18
Suppose $f$ is a real function on $[a,b]$, $n$ is a positive integer, and $f^{(n - 1)}$ exists for every $t\in [a,b]$. Let $\alpha ,\beta$ , and $P$ be as in Taylor's theorem (Theorem 5.15). Define
$$
Q(t) = \frac{f(t) - f(\beta)}{t - \beta}
$$
for $t\in [a,b]$, $t\neq \beta$, differentiate
$$
f(t) - f(\beta) = (t - \beta)Q(t)
$$
$n - 1$ times at $t = \alpha$, and derive the following version of Taylor's theorem:
$$
f(\beta) = \mathrm{P}(\beta) + \frac{Q^{(n - 1)}(\alpha)}{(n - 1)!} (\beta -\alpha)^{n}.
$$

##### Solution

---

### Problem 19
Suppose $f$ is defined in $(- 1,1)$ and $f^{\prime}(0)$ exists. Suppose $- 1< \alpha_{n}< \beta_{n}< 1$, $\alpha_{n}\to 0$ and $\beta_{n}\to 0$ as $n\to \infty$. Define the difference quotients
$$
\mathrm{D}_{\mathrm{n}} = \frac{\mathrm{f}(\beta_{\mathrm{n}}) - \mathrm{f}(\alpha_{\mathrm{n}})}{\beta_{\mathrm{n}} - \alpha_{\mathrm{n}}}.
$$
Prove the following statements:
(a) If $\alpha_{\mathrm{n}}< 0< \beta_{\mathrm{n}}$, then $\lim \mathrm{D}_{\mathrm{n}} = f^{\prime}(0)$.
(b) If $0< \alpha_{\mathrm{n}}< \beta_{\mathrm{n}}$ and $(\beta_{\mathrm{n}} / (\beta_{\mathrm{n}} - \alpha_{\mathrm{n}}))_{\mathrm{n} = 1}^{\infty}$ is bounded, then $\lim \mathrm{D}_{\mathrm{n}} = f^{\prime}(0)$.
(c) If $f^{\prime}$ is continuous in $(-1,1)$, then $\lim \mathrm{D}_{\mathrm{n}} = f^{\prime}(0)$.
Give an example in which $f$ is differentiable in $(- 1,1)$ (but $f^{\prime}$ is not continuous at $0$) and in which $\alpha_{\mathrm{n}}$, $\beta_{\mathrm{n}}$ tend to $0$ in such a way that $\lim \mathrm{D}_{\mathrm{n}}$ exists but is different from $f^{\prime}(0)$.

##### Solution

---

### Problem 20
Formulate and prove an inequality which follows from Taylor's theorem and which remains valid for vector-valued functions.

##### Solution

---

### Problem 21
Let $E$ be a closed subset of $\mathbb{R}^{1}$. We saw in Exercise 4.22 that there is a real continuous function $f$ on $\mathbb{R}^{1}$ whose zero set is $E$. Is it possible, for each closed set $E$, to find such an $f$ which is differentiable on $\mathbb{R}^{1}$, or one which is $n$ times differentiable, or even one which has derivatives of all orders on $\mathbb{R}^{1}$?

##### Solution

---

### Problem 22
Suppose $f$ is a real function on $(- \infty ,\infty)$. Call $x$ a fixed point of $f$ if $\mathrm{f}(\mathrm{x}) = \mathrm{x}$.
(a) If $f$ is differentiable and $f^{\prime}(t)\neq 1$ for every real $t$, prove that $f$ has at most one fixed point.
(b) Show that the function $f$ defined by
$$
f(t) = t + (1 + \mathrm{e}^{t})^{-1}
$$
has no fixed point, although $0< f^{\prime}(t)< 1$ for all real $t$.
(c) However, if there is a constant $A< 1$ such that $|f^{\prime}(t)|\leq A$ for all real $t$, prove that a fixed point of $f$ exists, and that $\mathbf{x} = \lim \mathbf{x}_{\mathrm{n}}$, where $\mathbf{x}_{1}$ is an arbitrary real number and
$$
\mathbf{x}_{\mathrm{n} + 1} = \mathrm{f}(\mathbf{x}_{\mathrm{n}})
$$
for $\mathrm{n} = 1,2,3,\ldots$
(d) Show that the process described in (c) can be visualized by the zig-zag path
$$
(\mathbf{x}_{1},\mathbf{x}_{2})\to (\mathbf{x}_{2},\mathbf{x}_{2})\to (\mathbf{x}_{2},\mathbf{x}_{3})\to (\mathbf{x}_{3},\mathbf{x}_{3})\to (\mathbf{x}_{3},\mathbf{x}_{4})\to \dots .
$$

##### Solution

---

### Problem 23
The function $f$ defined by
$$
\mathrm{f}(\mathbf{x}) = \frac{\mathbf{x}^{3} + 1}{3}
$$
has three fixed points, say $\alpha$, $\beta$, $\gamma$, where
$$
-2< \alpha < -1,\qquad 0< \beta < 1,\qquad 1< \gamma < 2.
$$
For arbitrarily chosen $\mathbf{x}_{1}$, define $(\mathbf{x}_{\mathrm{n}})$ by setting $\mathbf{x}_{\mathrm{n} + 1} = \mathrm{f}(\mathbf{x}_{\mathrm{n}})$.
(a) If $\mathbf{x}_{1}< \alpha$, prove that $\mathbf{x}_{\mathrm{n}}\to - \infty$ as $\mathrm{n}\to \infty$.
(b) If $\alpha < \mathbf{x}_{1}< \gamma$, prove that $\mathbf{x}_{\mathrm{n}}\to \beta$ as $\mathrm{n}\to \infty$.
(c) If $\gamma < \mathbf{x}_{1}$, prove that $\mathbf{x}_{\mathrm{n}}\to +\infty$ as $\mathrm{n}\to \infty$.
Thus $\beta$ can be located by this method, but $\alpha$ and $\gamma$ cannot.

##### Solution

---

### Problem 24
The process described in part (c) of Exercise 5.22 can of course also be applied to functions that map $(0,\infty)$ to $(0,\infty)$.
Fix some $\alpha >1$ and put
$$
\mathrm{f}(\mathbf{x}) = \frac{1}{2}\left(\mathbf{x} + \frac{\alpha}{\mathbf{x}}\right),\qquad \mathrm{g}(\mathbf{x}) = \frac{\alpha + \mathbf{x}}{1 + \mathbf{x}}.
$$

##### Solution

---

### Problem 25
Suppose $f$ is twice-differentiable on $[a,b]$, $f(a) < 0$, $f(b) > 0$, $f'(x) \geq \delta > 0$, and $0 \leq f''(x) \leq M$ for all $x \in [a, b]$. Let $\xi$ be the unique point in $(a, b)$ at which $f(\xi) = 0$. Complete the details of the following outline of Newton's method for computing $\xi$.
(a) Choose $\mathbf{x}_1\in (\xi ,\mathbf{b})$ and define $\left(\mathbf{x}_{\mathrm{n}}\right)$ by
$$
\mathbf{x}_{\mathrm{n} + 1} = \mathbf{x}_{\mathrm{n}} - \frac{\mathbf{f}(\mathbf{x}_{\mathrm{n}})}{\mathbf{f}'(\mathbf{x}_{\mathrm{n}})}.
$$
Interpret this geometrically, in terms of a tangent to the graph of $f$.
(b) Prove that $\mathbf{x}_{\mathrm{n} + 1}< \mathbf{x}_{\mathrm{n}}$, and that
$$
\lim_{n\to \infty}\mathbf{x}_{\mathrm{n}} = \xi .
$$
(c) Use Taylor's theorem to show that
$$
\mathbf{x}_{\mathrm{n} + 1} - \xi = \frac{\mathbf{f}''(\mathbf{t}_{\mathrm{n}})}{2\mathbf{f}'(\mathbf{x}_{\mathrm{n}})} (\mathbf{x}_{\mathrm{n}} - \xi)^{2}
$$
for some $\mathbf{t}_{\mathrm{n}}\in (\xi ,\mathbf{x}_{\mathrm{n}})$.
(d) If $A = M / 2\delta$, deduce that
$$
0\leq \mathbf{x}_{\mathrm{n} + 1} - \xi \leq \frac{1}{A} [A(\mathbf{x}_1 - \xi)]^{2n}.
$$
Compare with Exercises 3.16 and 3.18.
(e) Show that Newton's method amounts to finding a fixed point of the function $g$ defined by
$$
\mathbf{g}(\mathbf{x}) = \mathbf{x} - \frac{\mathbf{f}(\mathbf{x})}{\mathbf{f}'(\mathbf{x})}.
$$
How does $\mathbf{g}'(\mathbf{x})$ behave for $\mathbf{x}$ near $\xi$?
(f) Put $\mathbf{f}(\mathbf{x}) = \mathbf{x}^{1 / 3}$ on $(- \infty ,\infty)$ and try Newton's method. What happens?

##### Solution

---

### Problem 26
Suppose $f$ is differentiable on $[a, b]$, $f(a) = 0$, and there is a real number $A$ such that $\left|f^{\prime}(\mathbf{x})\right|\leq \mathbf{A}\left|f(\mathbf{x})\right|$ on $[a, b]$. Prove that $\mathbf{f}(\mathbf{x}) = 0$ for all $\mathbf{x}\in [\mathbf{a},\mathbf{b}]$. Hint: Fix $\mathbf{x}_0\in [\mathbf{a},\mathbf{b}]$, let
$$
\mathbf{M}_0 = \sup |\mathbf{f}(\mathbf{x})|,\qquad \mathbf{M}_1 = \sup |\mathbf{f}'(\mathbf{x})|
$$
for $\mathbf{a}\leq \mathbf{x}\leq \mathbf{x}_0$. For any such $\mathbf{x}$
$$
|\mathbf{f}(\mathbf{x})|\leq \mathbf{M}_1(\mathbf{x}_0 - \mathbf{a})\leq \mathbf{A}(\mathbf{x}_0 - \mathbf{a})\mathbf{M}_0.
$$
Hence $\mathbf{M}_0 = 0$ if $\mathbf{A}(\mathbf{x}_0 - \mathbf{a})< 1$. That is, $\mathbf{f} = 0$ on $[\mathbf{a},\mathbf{x}_0]$. Proceed.

##### Solution

---

### Problem 27
Let $\phi$ be a real function defined on a rectangle $R$ in the plane given by $\mathbf{a}\leq \mathbf{x}\leq \mathbf{b}$, $\alpha \leq \mathbf{y}\leq \beta$. A solution of the initial-value problem
$$
\mathbf{y}' = \phi (\mathbf{x},\mathbf{y}),\qquad \mathbf{y}(\mathbf{a}) = \mathbf{c}\qquad (\alpha \leq \mathbf{c}\leq \beta)
$$
is, by definition, a differentiable function $f$ on $[a, b]$ such that $f(a) = c$, $\alpha \leq f(x) \leq \beta$, and
$$
\mathbf{f}'(\mathbf{x}) = \phi (\mathbf{x},\mathbf{f}(\mathbf{x}))\qquad (\mathbf{a}\leq \mathbf{x}\leq \mathbf{b}).
$$
Prove that such a problem has at most one solution if there is a constant $A$ such that
$$
|\phi (\mathbf{x},\mathbf{y}_2) - \phi (\mathbf{x},\mathbf{y}_1)|\leq \mathbf{A}|\mathbf{y}_2 - \mathbf{y}_1|
$$
whenever $(\mathbf{x},\mathbf{y}_1)\in \mathbb{R}$ and $(\mathbf{x},\mathbf{y}_2)\in \mathbb{R}$.
Hint: Apply Exercise 5.26 to the difference of two solutions. Note that this uniqueness theorem does not hold for the initial-value problem
$$
\mathbf{y}^{\prime} = \mathbf{y}^{1 / 2},\qquad \mathbf{y}(0) = 0,
$$
which has two solutions: $\mathbf{f}(\mathbf{x}) = 0$ and $\mathbf{f}(\mathbf{x}) = \mathbf{x}^{2} / 4$. Find all other solutions.

##### Solution

---

### Problem 28
Formulate and prove an analogous uniqueness theorem for systems of differentiable equations of the form
$$
\mathbf{y}_{j}^{\prime} = \Phi_{j}(\mathbf{x},\mathbf{y}_{1},\ldots ,\mathbf{y}_{k}),\qquad \mathbf{y}_{j}(\mathbf{a}) = \mathbf{c}_{j}\qquad (\mathbf{j} = 1,\ldots ,\mathbf{k}).
$$
Note that this can be rewritten in the form
$$
\mathbf{y}^{\prime} = \Phi (\mathbf{x},\mathbf{y}),\qquad \mathbf{y}(\mathbf{a}) = \mathbf{c}
$$
where $\mathbf{y} = (\mathbf{y}_{1},\ldots ,\mathbf{y}_{k})$ ranges over a $k$-cell, $\Phi$ is the mapping of a $(\mathbf{k} + 1)$-cell into the euclidean $k$-space whose components are the functions $\Phi_{1},\ldots ,\Phi_{k}$, and $c$ is the vector $(\mathbf{c}_{1},\ldots ,\mathbf{c}_{k})$. Use Exercise 5.26, for vector-valued functions.

##### Solution

---

### Problem 29
Specialize Exercise 5.28 by considering the system
$$
\mathbf{y}_{j}^{\prime} = \mathbf{y}_{j + 1}\qquad (\mathbf{j} = 1,\ldots ,\mathbf{k} - 1),
$$
$$
\mathbf{y}_{k}^{\prime} = \mathbf{f}(\mathbf{x}) - \sum_{j = 1}^{k}\mathbf{g}_{j}(\mathbf{x})\mathbf{y}_{j},
$$
where $\mathbf{f},\mathbf{g}_{1},\ldots ,\mathbf{g}_{k}$ are continuous real functions on $[a,b]$, and derive a uniqueness theorem for solutions of the equation
$$
\mathbf{y}^{(\mathbf{k})} + \mathbf{g}_{\mathbf{k}}(\mathbf{x})\mathbf{y}^{(\mathbf{k} - 1)} + \dots +\mathbf{g}_{2}(\mathbf{x})\mathbf{y}^{\prime} + \mathbf{g}_{1}(\mathbf{x})\mathbf{y} = \mathbf{f}(\mathbf{x}),
$$
subject to initial conditions
$$
\mathbf{y}(\mathbf{a}) = \mathbf{c}_{1},\qquad \mathbf{y}^{\prime}(\mathbf{a}) = \mathbf{c}_{2},\qquad \dots ,\qquad \mathbf{y}^{(\mathbf{k} - 1)}(\mathbf{a}) = \mathbf{c}_{\mathbf{k}}.
$$

##### Solution

---