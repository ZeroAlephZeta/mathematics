---
prev: "[[Ru;PMA 5]]"
next: "[[Ru;PMA 7]]"
aliases:
  - Chapter 6
  - The Riemann-Stieltjes Integral
---
### Problem 1
Suppose $\alpha$ increases on $[a,b]$, $a \leq x_0 \leq b$, $\alpha$ is continuous at $x_0$, $f(x_0) = 1$, and $f(x) = 0$ if $x \neq x_0$. Prove that $f \in \mathcal{R}(\alpha)$ and that $\int f\,d\alpha = 0$.

##### Solution

---

### Problem 2
Suppose $f \geq 0$, $f$ is continuous on $[a,b]$, and $\int_a^b f(x)\,dx = 0$. Prove that $f(x) = 0$ for all $x \in [a,b]$. (Compare this with Exercise 6.1.)

##### Solution

---

### Problem 3
Define three functions $\beta_1, \beta_2, \beta_3$ as follows: $\beta_j(x) = 0$ if $x < 0$, $\beta_j(x) = 1$ if $x > 0$ for $j = 1,2,3$, and $\beta_1(0) = 0$, $\beta_2(0) = 1$, $\beta_3(0) = 1/2$. Let $f$ be a bounded function on $[-1,1]$.
(a) Prove that $f \in \mathcal{R}(\beta_1)$ if and only if $f(0+) = f(0)$ and that then
$$
\int f\,d\beta_1 = f(0).
$$
(b) State and prove a similar result for $\beta_2$.
(c) Prove that $f \in \mathcal{R}(\beta_3)$ if and only if $f$ is continuous at $0$.
(d) If $f$ is continuous at $0$, prove that
$$
\int f\,d\beta_1 = \int f\,d\beta_2 = \int f\,d\beta_3 = f(0).
$$

##### Solution

---

### Problem 4
If $f(x) = 0$ for all irrational $x$, $f(x) = 1$ for all rational $x$, prove that $f \notin \mathcal{R}$ on $[a,b]$ for any $a < b$.

##### Solution

---

### Problem 5
Suppose $f$ is a bounded real function on $[a,b]$ and $f^2 \in \mathcal{R}$ on $[a,b]$. Does it follow that $f \in \mathcal{R}$? Does the answer change if we assume that $f^3 \in \mathcal{R}$?

##### Solution

---

### Problem 6
Let $P$ be the Cantor set constructed in Theorem 2.44. Let $f$ be a bounded real function on $[0,1]$ which is continuous at every point outside $P$. Prove that $f \in \mathcal{R}$ on $[0,1]$. Hint: $P$ can be covered by finitely many segments whose total length can be made as small as desired. Proceed as in Theorem 6.10.

##### Solution

---

### Problem 7
Suppose $f$ is a real function on $(0,1]$ and $f \in \mathcal{R}$ on $[c,1]$ for every $c > 0$. Define
$$
\int_0^1 f(x)\,dx = \lim_{\epsilon \to 0} \int_\epsilon^1 f(x)\,dx
$$
if this limit exists (and is finite).
(a) If $f \in \mathcal{R}$ on $[0,1]$, show that this definition of the integral agrees with the old one.
(b) Construct a function $f$ such that the above limit exists, although it fails to exist with $|f|$ in place of $f$.

##### Solution

---

### Problem 8
Suppose $f \in \mathcal{R}$ on $[a,b]$ for every $b > a$ where $a$ is fixed. Define
$$
\int_a^\infty f(x)\,dx = \lim_{b \to \infty} \int_a^b f(x)\,dx
$$
if this limit exists (and is finite). In that case, we say that the integral on the left converges. If it also converges after $f$ has been replaced by $|f|$, it is said to converge absolutely.
Assume that $f(x) \geq 0$ and that $f$ decreases monotonically on $[1, \infty)$. Prove that
$$
\int_1^\infty f(x)\,dx
$$
converges if and only if
$$
\sum_{n=1}^\infty f(n)
$$
converges. (This is the so-called "integral test" for convergence of series.)

##### Solution

---

### Problem 9
Show that integration by parts can sometimes be applied to the "improper" integrals defined in Exercises 6.7 and 6.8. (State the appropriate hypotheses, formulate a theorem, and prove it.) For instance, show that
$$
\int_0^\infty \frac{\cos x}{1 + x}\,dx = \int_0^\infty \frac{\sin x}{(1 + x)^2}\,dx.
$$
Show that one of these integrals converges absolutely, but that the other does not.

##### Solution

---

### Problem 10
Let $p$ and $q$ be positive real numbers such that
$$
\frac{1}{p} + \frac{1}{q} = 1.
$$
Prove the following statements.
(a) If $u \geq 0$ and $v \geq 0$, then
$$
uv \leq \frac{u^p}{p} + \frac{v^q}{q}.
$$
Equality holds if and only if $u^p = v^q$.
(b) If $f \in \mathcal{R}(\alpha)$, $g \in \mathcal{R}(\alpha)$, $f \geq 0$, $g \geq 0$, and
$$
\int_a^b f^p\,d\alpha = 1 = \int_a^b g^q\,d\alpha,
$$
then
$$
\int_a^b fg\,d\alpha \leq 1.
$$
(c) If $f$ and $g$ are complex functions in $\mathcal{R}(\alpha)$, then
$$
\left| \int_a^b fg\,d\alpha \right| \leq \left\{ \int_a^b |f|^p\,d\alpha \right\}^{1/p} \left\{ \int_a^b |g|^q\,d\alpha \right\}^{1/q}.
$$
This is Hölder's inequality. When $p = q = 2$, it is usually called the Schwarz inequality. (Note that Theorem 1.35 is a very special case of this.)
(d) Show that Hölder's inequality is also true for the "improper" integrals described in Exercises 6.7 and 6.8.

##### Solution

---

### Problem 11
Let $\alpha$ be a fixed increasing function on $[a, b]$. For $u \in \mathcal{R}(\alpha)$, define
$$
\|u\|_2 = \left\{ \int_a^b |u|^2\,d\alpha \right\}^{1/2}.
$$
Suppose $f, g, h \in \mathcal{R}(\alpha)$, and prove the triangle inequality
$$
\|f - h\|_2 \leq \|f - g\|_2 + \|g - h\|_2
$$
as a consequence of the Schwarz inequality, as in the proof of Theorem 1.37.

##### Solution

---

### Problem 12
With the notations of Exercise 6.11, suppose $f \in \mathcal{R}(\alpha)$ and $\epsilon > 0$. Prove that there exists a continuous function $g$ on $[a,b]$ such that $\|f - g\|_2 < \epsilon$.
Hint: Let $P = \{x_0, \ldots, x_n\}$ be a suitable partition of $[a,b]$, define
$$
g(t) = \frac{x_i - t}{\Delta x_i} f(x_{i-1}) + \frac{t - x_{i-1}}{\Delta x_i} f(x_i)
$$
if $x_{i-1} \leq t \leq x_i$.

##### Solution

---

### Problem 13
Define
$$
f(x) = \int_x^{x+1} \sin(t^2)\,dt.
$$
(a) Prove that $|f(x)| < 1/x$ if $x > 0$.
Hint: Put $t^2 = u$ and integrate by parts, to show that $f(x)$ is equal to
$$
\frac{\cos(x^2)}{2x} - \frac{\cos[(x+1)^2]}{2(x+1)} - \int_{x^2}^{(x+1)^2} \frac{\cos u}{4u^{3/2}}\,du.
$$
Replace $\cos u$ by $-1$.
(b) Prove that
$$
2x f(x) = \cos(x^2) - \cos[(x+1)^2] + r(x)
$$
where $|r(x)| < c/x$ and $c$ is a constant.
(c) Find the upper and lower limits of $x f(x)$ as $x \to \infty$.
(d) Does $\int_0^\infty \sin(t^2)\,dt$ converge?

##### Solution

---

### Problem 14
Deal similarly with
$$
f(x) = \int_x^{x+1} \sin(e^t)\,dt.
$$
Show that
$$
e^x |f(x)| < 2
$$
and that
$$
e^x f(x) = \cos(e^x) - e^{-1} \cos(e^{x+1}) + r(x),
$$
where $|r(x)| < C e^{-x}$ for some constant $C$.

##### Solution

---

### Problem 15
Suppose $f$ is a real, continuously differentiable function on $[a,b]$, $f(a) = f(b) = 0$, and
$$
\int_a^b f^2(x)\,dx = 1.
$$
Prove that
$$
\int_a^b x f(x) f'(x)\,dx = -\frac{1}{2}
$$
and that
$$
\int_a^b [f'(x)]^2\,dx \cdot \int_a^b x^2 f^2(x)\,dx > \frac{1}{4}.
$$

##### Solution

---

### Problem 16
For $1 < s < \infty$, define
$$
\zeta(s) = \sum_{n=1}^\infty \frac{1}{n^s}.
$$
(This is Riemann's zeta function, of great importance in the study of the distribution of prime numbers.) Prove that
(a) $\displaystyle \zeta(s) = s \int_1^\infty \frac{[x]}{x^{s+1}}\,dx$,
(b) $\displaystyle \zeta(s) = \frac{s}{s-1} - s \int_1^\infty \frac{x - [x]}{x^{s+1}}\,dx$,
where $[x]$ denotes the greatest integer $\leq x$.
Prove that the integral in (b) converges for all $s > 0$.
Hint: To prove (a), compute the difference between the integral over $[1, N]$ and the $N$th partial sum of the series that defines $\zeta(s)$.

##### Solution

---

### Problem 17
Suppose $\alpha$ increases monotonically on $[a, b]$, $g$ is continuous, and $g(x) = G'(x)$ for $a \leq x \leq b$. Prove that
$$
\int_a^b \alpha(x) g(x)\,dx = G(b) \alpha(b) - G(a) \alpha(a) - \int_a^b G\,d\alpha.
$$
Hint: Take $g$ real, without loss of generality. Given $P = \{x_0, x_1, \ldots, x_n\}$, choose $t_i \in (x_{i-1}, x_i)$ so that $g(t_i) \Delta x_i = G(x_i) - G(x_{i-1})$. Show that
$$
\sum_{i=1}^n \alpha(x_i) g(t_i) \Delta x_i = G(b) \alpha(b) - G(a) \alpha(a) - \sum_{i=1}^n G(x_{i-1}) \Delta \alpha_i.
$$

##### Solution

---

### Problem 18
Let $\gamma_1, \gamma_2, \gamma_3$ be curves in the complex plane defined on $[0, 2\pi]$ by
$$
\gamma_1(t) = e^{it}, \qquad \gamma_2(t) = e^{2it}, \qquad \gamma_3(t) = e^{2\pi i t \sin(1/t)}.
$$
Show that these curves have the same range, that $\gamma_1$ and $\gamma_2$ are rectifiable, that the length of $\gamma_1$ is $2\pi$, that the length of $\gamma_2$ is $4\pi$, and that $\gamma_3$ is not rectifiable.

##### Solution

---

### Problem 19
Let $\gamma_1$ be a curve in $\mathbb{R}^k$ defined on $[a, b]$; let $\phi$ be a continuous 1-1 mapping of $[c, d]$ into $[a, b]$ such that $\phi(c) = a$; and define $\gamma_2(s) = \gamma_1(\phi(s))$. Prove that $\gamma_2$ is an arc, a closed curve, or a rectifiable curve if and only if the same is true of $\gamma_1$. Prove that $\gamma_2$ and $\gamma_1$ have the same length.

##### Solution

---