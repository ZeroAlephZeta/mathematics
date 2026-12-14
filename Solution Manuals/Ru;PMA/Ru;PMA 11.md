---
prev: "[[Ru;PMA 10]]"
next: NONE
aliases:
  - Chapter 11
  - The Lebesgue Theory
---
### Problem 1

If $f\geq 0$ and $\int_{\mathrm{E}}f\mathrm{d}\mu = 0$ prove that $\operatorname {f}(\mathbf{x}) = 0$ almost everywhere on E. Hint: Let $\operatorname {E}_{\mathrm{n}}$ be the subset of $\mathrm{E}$ on which $\operatorname {f}(\mathbf{x}) > 1 / \mathbf{n}$ .Write $A = \bigcup \operatorname {E}_{\mathrm{n}}$ .Then $\mu (A) = 0$ if and only if $\mu (\operatorname {E}_{\mathrm{n}}) = 0$ for every n.

##### Solution

---

### Problem 2

If $\int_{\mathrm{A}}f\mathrm{d}\mu = 0$ for every measurable subset A of a measurable set E, then $\operatorname {f}(\mathbf{x}) = 0$ almost everywhere on E.

##### Solution

---

### Problem 3

If $(\mathrm{f}_{\mathrm{n}})$ is a sequence of measurable functions, prove that the set of points $\mathbf{x}$ at which $(\mathrm{f}_{\mathrm{n}}(\mathbf{x}))$ converges is measurable.

##### Solution

---

### Problem 4

If $f\in \mathcal{L}(\mu)$ on E and $\mathbf{g}$ is bounded and measurable on E, prove that $\operatorname {fg}\in \mathcal{L}(\mu)$ on E.

##### Solution

---

### Problem 5

Put

equation[[352, 462, 642, 547]]

Show that

$$\lim_{n\to \infty}\inf_{\mathrm{f}_{\mathrm{n}}(\mathbf{x}) = 0}\quad (0\leq \mathbf{x}\leq 1),$$

but

$$\int_{0}^{1}\mathrm{f}_{\mathrm{n}}(\mathbf{x})\mathrm{d}\mathbf{x} = \frac{1}{2}.$$

[Compare with (11.77).]

##### Solution

---

### Problem 6

Let

equation[[396, 669, 597, 711]]

Then $\operatorname {f}_{\mathrm{n}}(\mathbf{x})\to 0$ uniformly on $\mathbb{R}^{1}$ ,but

$$\int_{-\infty}^{\infty}f_{\mathrm{n}}\mathrm{d}x = 2\qquad (\mathrm{n} = 1,2,3,\ldots).$$

(We write $\int_{-\infty}^{\infty}$ in place of $\int_{\mathbb{R}^{1}}$ .) Thus uniform convergence does not imply dominated convergence in the sense of Theorem 11.32. However, on sets of finite measure, uniformly convergent sequences of bounded functions do satisfy Theorem 11.32.

##### Solution

---

### Problem 7

Find a necessary and sufficient condition that $f\in \mathcal{R}(\alpha)$ on $[a,b]$ . Hint: Consider Example 11.6(b) and Theorem 11.33.

##### Solution

---

### Problem 8

If $f\in \mathcal{R}$ on $[a,b]$ and if $\operatorname {F}(\mathbf{x}) = \int_{\mathbf{a}}^{\mathbf{x}}\operatorname {f}(\mathbf{t})\mathrm{d}\mathbf{t}$ prove that $\operatorname {F}^{\prime}(\mathbf{x}) = \operatorname {f}(\mathbf{x})$ almost everywhere on $[a,b]$

##### Solution

---

### Problem 9

Prove that the function F given by (11.96) is continuous on $[a,b]$ .

##### Solution

---

### Problem 10

If $\mu (X)< +\infty$ and $\mathrm{f}\in \mathcal{L}^{2}(\mu)$ on $X,$ prove that $\mathrm{f}\in \mathcal{L}(\mu)$ on $X.$ If

$$\mu (X) = +\infty ,$$

this is false. For instance, if

$$\mathrm{f}(\mathrm{x}) = \frac{1}{1 + |\mathrm{x}|},$$

then $\mathrm{f}\in \mathcal{L}^{2}$ on $\mathbb{R}^{1},$ but $\mathrm{f}\notin \mathcal{L}$ on $\mathbb{R}^{1}$

##### Solution

---

### Problem 11

If $\mathrm{f},\mathrm{g}\in \mathcal{L}(\mu)$ on $X,$ define the distance between f and g by

$$\int_{X}|f - g|\mathrm{d}\mu .$$

Prove that $\mathcal{L}(\mu)$ is a complete metric space.

##### Solution

---

### Problem 12

Suppose

(a) $\left|f(\mathbf{x},\mathbf{y})\right|\leq 1$ if $0\leq \mathbf{x}\leq 1,0\leq \mathbf{y}\leq 1,$ b) for fixed $\mathbf{x},$ $\mathrm{f}(\mathbf{x},\mathbf{y})$ is a continuous function of y, c) for fixed $\mathbf{y},$ $\mathrm{f}(\mathbf{x},\mathbf{y})$ is a continuous function of x.

Put

$$\mathrm{g}(\mathrm{x}) = \int_{0}^{1}\mathrm{f}(\mathrm{x},\mathrm{y})\mathrm{d}\mathrm{y}\qquad (0\leq \mathrm{x}\leq 1).$$

Is g continuous?

##### Solution

---

### Problem 13

Consider the functions

$$\mathrm{f}_{\mathrm{n}}(\mathrm{x}) = \sin \mathrm{n}\mathrm{x}\qquad (\mathrm{n} = 1,2,3,\ldots , - \pi \leq \mathrm{x}\leq \pi)$$

as points of $\mathcal{L}^{2}$ . Prove that the set of these points is closed and bounded, but not compact.

##### Solution

---

### Problem 14

Prove that a complex function f is measurable if and only if $\mathrm{f}^{- 1}(V)$ is measurable for every open set $V$ in the plane.

##### Solution

---

### Problem 15

Let $\mathcal{R}$ be the ring of all elementary subsets of $(0,1]$ . If $0< \mathrm{a}\leq \mathrm{b}\leq 1,$ define

$$\phi ([a,b]) = \phi ([a,b]) = \phi ((a,b]) = \phi ((a,b]) = \mathrm{b} - a,$$

but define

$$\phi ((\mathbf{0},\mathbf{b})) = \phi ((\mathbf{0},\mathbf{b})) = 1 + \mathbf{b}$$

if $0< \mathrm{b}\leq 1$ . Show that this gives an additive set function $\phi$ on $\mathcal{R}$ which is not regular and cannot be extended to a countably additive set function on a $\sigma$ - ring.

##### Solution

---

### Problem 16

Suppose $(\mathrm{n}_{\mathrm{k}})$ is an increasing sequence of positive integers and $\mathbb{E}$ is the set of all $\mathbf{x}\in$ $(-\pi ,\pi)$ at which $(\sin \mathrm{n}_{\mathrm{k}}\mathrm{x})_{k = 1}^{\infty}$ converges. Prove that $\mathrm{m}(\mathrm{E}) = 0$ . Hint: For every $A\subset \mathbb{E}$

$$\int_{A}\sin \mathrm{n}_{\mathrm{k}}\mathrm{x}\mathrm{d}\mathrm{x}\to 0,$$

and

$$2\int_{\mathrm{A}}(\sin \mathrm{n}_{\mathrm{k}}\mathrm{x})^{2}\mathrm{d}\mathrm{x} = \int_{\mathrm{A}}(1 - \cos^{2}\mathrm{n}_{\mathrm{k}}\mathrm{x})\mathrm{d}\mathrm{x}\to \mathrm{m}(A)\qquad \mathrm{as}\mathrm{k}\to \infty .$$

##### Solution

---

### Problem 17

Suppose $\mathbb{E}\subset (- \pi ,\pi),$ $\mathrm{m}(\mathrm{E}) > 0,\delta >0.$ Use the Bessel inequality to prove that there are at most finitely many integers n such that sin nx $\geq \delta$ for all $\mathbf{x}\in \mathbb{E}$

##### Solution

---

### Problem 18

Suppose $\mathrm{f}\in \mathcal{L}^{2}(\mu),$ $\mathrm{g}\in \mathcal{L}^{2}(\mu)$ . Prove that

$$\left|\int \mathrm{f}\overline{\mathrm{g}}\mathrm{d}\mu \right|^{2} = \int \left|\mathrm{f}\right|^{2}\mathrm{d}\mu \int \left|\mathrm{g}\right|^{2}\mathrm{d}\mu$$

if and only if there is a constant c such that $\mathrm{g(x)} = \mathrm{cf(x)}$ almost everywhere. (Compare Theorem 11.35. )

##### Solution

---