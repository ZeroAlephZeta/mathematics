---
prev: "[[Ru;PMA 6]]"
next: "[[Ru;PMA 8]]"
aliases:
  - Chapter 7
  - Sequences and Series of Functions
---
### Problem 1

^76ec5b

Prove that every uniformly convergent sequence of bounded functions is uniformly bounded.

##### Solution

Suppose $(f_{n})$ is a sequence of bounded functions on $E$ such that $(f_n)\to f$ uniformly. Then for each $n\in \mathbb{N}$ there is $M_{n}>0$ such that $\lvert f_{n}(x) \rvert\leq M_{n}$ for all $x\in E$. Also, there is $M>0$ such that $\lvert f \rvert\leq M$, since uniform limit of bounded functions there is $N\in \mathbb{N}$ such that for all $n\geq N$ and $x\in E$, $\lvert f_{n}(x)-f_{N}(x) \rvert<1$, we see that $$  -M_{N}-1 \leq  f(x)-\varepsilon< f_{n}(x) <f(x)+\varepsilon \leq  M_{N}+1,\quad \forall x\in E,n\geq N.  $$
Therefore each function $f_{n}$ is bounded by $M\coloneqq\max\{ M_{1},\dots,M_{N},M_{N}+1 \}$, i.e. $\lvert f_{n}(x) \rvert\leq M$ for all $x\in E$ and $n\in \mathbb{N}$. So the sequence is uniformly bounded.

---

### Problem 2

If $(f_{n})$ and $(g_{n})$ converge uniformly on a set $E$, prove that $(f_n + g_n)$ converges uniformly on $E$. If, in addition, $(f_n)$ and $(g_n)$ are sequences of bounded functions, prove that $(f_n g_n)$ converges uniformly on $E$.

##### Solution

Given $(f_{n})\to f$ and $(g_{n})\to g$ uniformly, for all $\varepsilon>0$ there is $N\in \mathbb{N}$ such that $$\lvert f_{n}(x)+g_{n}(x)-f(x)-g(x) \rvert\leq \lvert f_{n}(x)-f(x) \rvert+\lvert g_{n}(x)-g(x) \rvert< \frac{\varepsilon}{2}+ \frac{\varepsilon}{2}=\varepsilon, \quad \forall x\in E,\;\forall n\geq N.$$
Since $(f_{n})$ and $(g_{n})$ are convergent to $f$ and $g$, we know that $(f_{n}g_{n})$ converges pointwise to $fg$. If both are bounded, [[Ru;PMA 7#^76ec5b|then]] both sequences are uniformly bounded, so there is $M>0$ such that $f_{n}$, $g_{n}$, $f$, and $g$ are bounded by $M$ for all $n\in \mathbb{N}$. So for each $\varepsilon>0$ there is $N\in \mathbb{N}$ such that $\lvert f_{n}(x)-f(x) \rvert< \frac{\varepsilon}{2M}$ and $\lvert g_{n}(x)-g(x) \rvert< \frac{\varepsilon}{2M}$ for all $x\in E$ and $n\geq N$. Therefore $$  \lvert f_{n}(x)g_{n}(x)-f(x)g(x) \rvert \leq \lvert f_{n}(x) \rvert \lvert g_{n}(x)-g(x) \rvert + \lvert g(x) \rvert \lvert f_{n}(x)-f(x) \rvert < M \frac{\varepsilon}{2M} + M \frac{\varepsilon}{2M} = \varepsilon.    $$
This shows that $(f_{n}g_{n})\to fg$ uniformly.

---

### Problem 3
Construct sequences $(f_n), (g_n)$ which converge uniformly on some set $E$, but such that $(f_n g_n)$ does not converge uniformly on $E$ (of course, $(f_n g_n)$ must converge on $E$).

##### Solution

Define $E\coloneqq\mathbb{R}$, and define $f_{n}$ and $g_{n}$ by $f_{n}(x)=g_{n}(x)\coloneqq x+\frac{1}{n}$. Then clearly $\lim_{ n \to \infty }f_{n}(x)g_{n}(x)=x^{2}$. Take $\varepsilon=1$, and let $n\in \mathbb{N}$, and choose $x>n$. Then $$  \left\lvert  \left( x+ \frac{1}{n} \right)^{2} - x^{2}  \right\rvert  = \left\lvert  \frac{2x}{n}+ \frac{1}{n^{2}}  \right\rvert = \frac{2x}{n} + \frac{1}{n^{2}} > 2>1=\varepsilon.  $$
Therefore $f_{n}g_{n}$ does not converge uniformly.

---

### Problem 4
Consider
$$
f(x) = \sum_{n=1}^{\infty} \frac{1}{1 + n^2 x}.
$$
For what values of $x$ does the series converge absolutely? On what intervals does it converge uniformly? On what intervals does it fail to converge uniformly? Is $f$ continuous wherever the series converges? Is $f$ bounded?

##### Solution

The series converges absolutely for all $x\in \mathbb{R}\setminus \left\{ 0 \right\}$. Of course the series does not converge for $x=0$. And if $x\ne 0$ then $\lvert 1+n^{2}x \rvert\geq n^{2}\lvert x \rvert$ for all but finitely many $n\in \mathbb{N}$. Then $$  \sum_{n=N}^{\infty} \frac{1}{\lvert 1+n^{2}x \rvert } \leq \sum_{n=N}^{\infty} \frac{1}{n^{2}\lvert x \rvert } \leq \frac{\pi^{2}}{6\lvert x \rvert }.   $$
Therefore the series converges absolutely for all $x\ne 0$.

The series fails to converge absolutely on any neighbourhood of $0$. For given said neighbourhood $V$ of $0$, let $\delta>0$ such that $(-\delta,\delta)\subseteq V$. Let $\varepsilon\coloneqq \frac{1}{2}$. Then for any $N\in \mathbb{N}$ choose $m\coloneqq N$ and $n\coloneqq N+1=m+1$ and any $x\in\left( 0, \frac{1}{n^{2}} \right)\cap(-\delta,\delta)$. Then $x< \frac{1}{n^{2}}$, so $1+n^{2}x< 2$, i.e. $$  \left\lvert  \sum_{k=m+1}^{n} \frac{1}{1+k^{2}x}  \right\rvert = \frac{1}{\lvert 1+n^{2}x \rvert } > \frac{1}{2} = \varepsilon.   $$
Therefore the Cauchy criterion fails, and the series does not converge uniformly. In fact by the calculations so far we see that the series converges on the complement of any closed set not contaning $0$.

We show that $f$ is continuous on $\mathbb{R}\setminus \left\{ 0 \right\}$. Let $x\in \mathbb{R}\setminus \left\{ 0 \right\}$ and let $\delta\in(0, \lvert x \rvert)$. Then the series converges uniformly on $(-\delta,\delta)^\mathrm{c}$, and each summand function is continuous. Therefore $f$ is continuous on $(-\delta,\delta)^\mathrm{c}$, hence at $x$ as well.

The function $f$ is not bounded since for all $M>0$, we can take $N>2M$ and $x\coloneqq \frac{1}{N}$. Then $$  f(x) = \sum_{n=1}^{\infty} \frac{1}{1+n^{2}x} \geq \sum_{n=1}^{N} \frac{1}{1+n^{2}x} \geq \sum_{n=1}^{N} \frac{1}{1+N^{2}\cdot \frac{1}{N^{2}}}  = \frac{N}{2}>M. $$

---

### Problem 5
Let
$$
f_{n}(x) = \begin{cases}
\sin ^{2}\left( \frac{\pi}{x} \right) & \text{if } \frac{1}{n+1}\leq x\leq \frac{1}{n} \\
0 & \text{otherwise}
\end{cases}
$$
Show that $(f_n)$ converges to a continuous function, but not uniformly. Use the series $\sum f_n$ to show that absolute convergence, even for all $x$, does not imply uniform convergence.

##### Solution

For any $x\in \mathbb{R}$, there is at most one value of $n$ such that $f_{n}(x)\ne 0$. Therefore $(f_{n})\to0$. But this convergence is not uniform. Taking $\varepsilon<1$, we see that for any $N\in \mathbb{N}$, there is $n\coloneqq N\geq N$ and $x\coloneqq \frac{2}{2n+1}$ such that $f_{n}(x)=1$, i.e. $\lvert f_{n}(x)-0 \rvert=1>\varepsilon$. So the convergence is not uniform.

Moreover, we see that $\sum f_{n}(x)$ converges absolutely, to $\sin ^{2}\left( \frac{\pi}{x} \right)\mathbb{1}_{\mathbb{R}^+}$. But taking $\varepsilon<1$, for any $N\in \mathbb{N}$, there is $x\coloneqq \frac{2}{4N+1}$ such that $$  \left\lvert  \sum_{n=1}^{N} f_{n}(x) - \sin ^{2}\left( \frac{\pi}{x} \right) \right\rvert  = \lvert 0-1 \rvert =1>\varepsilon.   $$
Therefore the series $\sum f_{n}$ does not converge uniformly.

---

### Problem 6
Prove that the series
$$
\sum_{n=1}^{\infty} (-1)^n \frac{x^2 + n}{n^2}
$$
converges uniformly in every bounded interval, but does not converge absolutely for any value of $x$.

##### Solution



---

### Problem 7
For $n = 1,2,3,\dots$, $x$ real, put
$$
f_n(x) = \frac{x}{1 + n x^2}.
$$
Show that $(f_n)$ converges uniformly to a function $f$, and that the equation
$$
f'(x) = \lim_{n \to \infty} f_n'(x)
$$
is correct if $x \neq 0$ but false if $x = 0$.

##### Solution

---

### Problem 8
If
$$
I(x) = \begin{cases} 0 & (x \leq 0), \\ 1 & (x > 0), \end{cases}
$$
if $(x_n)$ is a sequence of distinct points of $(a,b)$, and if $\sum |c_n|$ converges, prove that the series
$$
f(x) = \sum_{n=1}^{\infty} c_n I(x - x_n) \quad (a \leq x \leq b)
$$
converges uniformly, and that $f$ is continuous for every $x \neq x_n$.

##### Solution

---

### Problem 9
Let $(f_n)$ be a sequence of continuous functions which converges uniformly to a function $f$ on a set $E$. Prove that
$$
\lim_{n \to \infty} f_n(x_n) = f(x)
$$
for every sequence of points $x_n \in E$ such that $x_n \to x$, and $x \in E$. Is the converse of this true?

##### Solution

---

### Problem 10
Letting $(x)$ denote the fractional part of the real number $x$ (see Exercise 4.16 for the definition), consider the function
$$
f(x) = \sum_{n=1}^{\infty} \frac{(n x)}{n^2} \quad (x \text{ real}).
$$
Find all discontinuities of $f$, and show that they form a countable dense set. Show that $f$ is nevertheless Riemann-integrable on every bounded interval.

##### Solution

---

### Problem 11
Suppose $(f_n), (g_n)$ are defined on $E$, and
(1) $\sum f_n$ has uniformly bounded partial sums;
(2) $g_n \to 0$ uniformly on $E$;
(3) $g_1(x) \geq g_2(x) \geq g_3(x) \geq \dots$ for every $x \in E$.
Prove that $\sum f_n g_n$ converges uniformly on $E$. Hint: Compare with Theorem 3.42.

##### Solution

---

### Problem 12
Suppose $g$ and $f_n$ ($n = 1,2,3,\dots$) are defined on $(0,\infty)$, are Riemann-integrable on $[t,T]$ whenever $0 < t < T < \infty$, $|f_n| \leq g$, $f_n \to f$ uniformly on every compact subset of $(0,\infty)$, and
$$
\int_0^{\infty} g(x)\,dx < \infty.
$$
Prove that
$$
\lim_{n \to \infty} \int_0^{\infty} f_n(x)\,dx = \int_0^{\infty} f(x)\,dx.
$$
(This is a rather weak form of Lebesgue's dominated convergence theorem (Theorem 11.32). Even in the context of the Riemann integral, uniform convergence can be replaced by pointwise convergence if it is assumed that $f \in \mathcal{R}$. (See the articles by F. Cunningham in Math. Mag., vol. 40, 1967, pp. 179–186, and by H. Kestelman in Amer. Math. Monthly, vol. 77, 1970, pp. 182–187.)

##### Solution

---

### Problem 13
Assume that $(f_n)$ is a sequence of monotonically increasing functions on $\mathbb{R}^1$ with $0 \leq f_n(x) \leq 1$ for all $x$ and all $n$.
(a) Prove that there is a function $f$ and a sequence $(n_k)$ such that
$$
f(x) = \lim_{k \to \infty} f_{n_k}(x)
$$
for every $x \in \mathbb{R}^1$. (The existence of such a pointwise convergent subsequence is usually called Helly's selection theorem.)
(b) If, moreover, $f$ is continuous, prove that $f_{n_k} \to f$ uniformly on compact sets.
Hint: (i) Some subsequence $(f_{n_i})$ converges at all rational points $r$, say, to $f(r)$. (ii) Define $f(x)$, for any $x \in \mathbb{R}^1$, to be $\sup f(r)$, the sup being taken over all $r \leq x$. (iii) Show that $f_{n_i}(x) \to f(x)$ at every $x$ at which $f$ is continuous. (This is where monotonicity is strongly used.) (iv) A subsequence of $(f_{n_i})$ converges at every point of discontinuity of $f$ since there are at most countably many such points. This proves (a). To prove (b), modify your proof of (iii) appropriately.

##### Solution

---

### Problem 14
Let $f$ be a continuous real function on $\mathbb{R}^1$ with the following properties: $0 \leq f(t) \leq 1$, $f(t+2) = f(t)$ for every $t$, and
$$
f(t) = \begin{cases} 0 & (0 \leq t \leq \frac{1}{3}), \\ 1 & (\frac{2}{3} \leq t \leq 1). \end{cases}
$$
Put $\Phi(t) = (x(t), y(t))$, where
$$
x(t) = \sum_{n=1}^{\infty} 2^{-n} f(3^{2n-1} t), \qquad y(t) = \sum_{n=1}^{\infty} 2^{-n} f(3^{2n} t).
$$
Prove that $\Phi$ is continuous and that $\Phi$ maps $I = [0,1]$ onto the unit square $I^2 \subset \mathbb{R}^2$. In fact, show that $\Phi$ maps the Cantor set onto $I^2$.
Hint: Each $(x_0, y_0) \in I^2$ has the form
$$
x_0 = \sum_{n=1}^{\infty} 2^{-n} a_{2n-1}, \qquad y_0 = \sum_{n=1}^{\infty} 2^{-n} a_{2n}
$$
where each $a_i$ is $0$ or $1$. If
$$
t_0 = \sum_{i=1}^{\infty} 3^{-i-1} (2 a_i)
$$
show that $f(3^k t_0) = a_k$, and hence that $x(t_0) = x_0$, $y(t_0) = y_0$.
(This simple example of a so-called "space-filling curve" is due to I. J. Schoenberg, Bull. A.M.S., vol. 44, 1938, pp. 519.)

##### Solution



---

### Problem 15
Suppose $f$ is a real continuous function on $\mathbb{R}^1$, $f_n(t) = f(nt)$ for $n = 1,2,3,\dots$, and $(f_n)$ is equicontinuous on $[0,1]$. What conclusion can you draw about $f$?

##### Solution

---

### Problem 16
Suppose $(f_n)$ is an equicontinuous sequence of functions on a compact set $K$, and $(f_n)$ converges pointwise on $K$. Prove that $(f_n)$ converges uniformly on $K$.

##### Solution

---

### Problem 17
Define the notions of uniform convergence and equicontinuity for mappings into any metric space. Show that Theorems 7.9 and 7.12 are valid for mappings into any metric space, that Theorems 7.8 and 7.11 are valid for mappings into any complete metric space, and that Theorems 7.10, 7.16, 7.17, 7.24, and 7.25 hold for vector-valued functions, that is, for mappings into any $\mathbb{R}^k$.

##### Solution

---

### Problem 18
Let $(f_n)$ be a uniformly bounded sequence of functions which are Riemann-integrable on $[a,b]$, and put
$$
F_n(x) = \int_a^x f_n(t)\,dt \qquad (a \leq x \leq b).
$$
Prove that there exists a subsequence $(F_{n_k})$ which converges uniformly on $[a,b]$.

##### Solution

---

### Problem 19
Let $K$ be a compact metric space, let $S$ be a subset of $\mathcal{C}(K)$. Prove that $S$ is compact (with respect to the metric defined in Definition 7.14) if and only if $S$ is uniformly closed, pointwise bounded, and equicontinuous. (If $S$ is not equicontinuous, then $S$ contains a sequence which has no equicontinuous subsequence, hence has no subsequence that converges uniformly on $K$.)

##### Solution

---

### Problem 20
If $f$ is continuous on $[0,1]$ and if
$$
\int_0^1 f(x) x^n\,dx = 0 \qquad (n = 0,1,2,\dots),
$$
prove that $f(x) = 0$ on $[0,1]$. Hint: The integral of the product of $f$ with any polynomial is zero. Use the Weierstrass theorem to show that $\int_0^1 f^2(x)\,dx = 0$.

##### Solution

---

### Problem 21
Let $K$ be the unit circle in the complex plane (i.e., the set of all $z$ with $|z| = 1$), and let $\mathcal{A}$ be the algebra of all functions of the form
$$
f(e^{i\theta}) = \sum_{n=0}^N c_n e^{i n \theta} \qquad (\theta \text{ real}).
$$
Then $\mathcal{A}$ separates points on $K$ and $\mathcal{A}$ vanishes at no point of $K$, but nevertheless there are continuous functions on $K$ which are not in the uniform closure of $\mathcal{A}$.
Hint: For every $f \in \mathcal{A}$,
$$
\int_0^{2\pi} f(e^{i\theta}) e^{i\theta}\,d\theta = 0,
$$
and this is also true for every $f$ in the closure of $\mathcal{A}$.

##### Solution

---

### Problem 22
Assume $f \in \mathcal{R}(\alpha)$ on $[a,b]$, and prove that there are polynomials $P_n$ such that
$$
\lim_{n \to \infty} \int_a^b |f - P_n|^2\,d\alpha = 0.
$$
(Compare with Exercise 6.12.)

##### Solution

---

### Problem 23
Put $P_0 = 0$, and define, for $n = 0,1,2,\dots$,
$$
P_{n+1}(x) = P_n(x) + \frac{x^2 - P_n^2(x)}{2}.
$$
Prove that
$$
\lim_{n \to \infty} P_n(x) = |x|,
$$
uniformly on $[-1,1]$.
(This makes it possible to prove the Stone-Weierstrass theorem without first proving Theorem 7.26.)
Hint: Use the identity
$$
|x| - P_{n+1}(x) = [|x| - P_n(x)] \left[1 - \frac{|x| + P_n(x)}{2}\right]
$$
to prove that $0 \leq P_n(x) \leq P_{n+1}(x) \leq |x|$ if $|x| \leq 1$, and that
$$
|x| - P_n(x) \leq |x| \left(1 - \frac{|x|}{2}\right)^n < \frac{2}{n+1}
$$
if $|x| \leq 1$.

##### Solution

---

### Problem 24
Let $X$ be a metric space, with metric $d$. Fix a point $a \in X$. Assign to each $p \in X$ the function $f_p$ defined by
$$
f_p(x) = d(x,p) - d(x,a) \qquad (x \in X).
$$
Prove that $|f_p(x)| \leq d(a,p)$ for all $x \in X$, and that therefore $f_p \in \mathcal{C}(X)$. Prove that
$$
\|f_p - f_q\| = d(p,q)
$$
for all $p, q \in X$.
If $\Phi(p) = f_p$, it follows that $\Phi$ is an isometry (a distance-preserving mapping) of $X$ onto $\Phi(X) \subset \mathcal{C}(X)$.
Let $Y$ be the closure of $\Phi(X)$ in $\mathcal{C}(X)$. Show that $Y$ is complete.
Conclusion: $X$ is isometric to a dense subset of a complete metric space $Y$. (Exercise 3.24 contains a different proof of this.)

##### Solution

---

### Problem 25
Suppose $\Phi$ is a continuous bounded real function in the strip defined by $0 \leq x \leq 1$, $-\infty < y < \infty$. Prove that the initial value problem
$$
y' = \Phi(x,y), \qquad y(0) = c
$$
has a solution. (Note that the hypotheses of this existence theorem are less stringent than those of the corresponding uniqueness theorem; see Exercise 5.27.)
Hint: Fix $n$. For $i = 0,\dots,n$ put $x_i = i/n$. Let $f_n$ be a continuous function on $[0,1]$ such that $f_n(0) = c$,
$$
f_n'(t) = \Phi(x_i, f_n(x_i)) \quad \text{if } x_i < t < x_{i+1},
$$
and put
$$
\Delta_n(t) = f_n'(t) - \Phi(t, f_n(t)),
$$
except at the points $x_i$ where $\Delta_n(t) = 0$. Then
$$
f_n(x) = c + \int_0^x [\Phi(t, f_n(t)) + \Delta_n(t)]\,dt.
$$
Choose $M < \infty$ so that $|\Phi| \leq M$. Verify the following assertions.
(a) $|f_n'| \leq M$, $|\Delta_n| \leq 2M$, $\Delta_n \in \mathcal{R}$, and $|f_n| \leq |c| + M = M_1$, say, on $[0,1]$, for all $n$.
(b) $(f_n)$ is equicontinuous on $[0,1]$, since $|f_n'| \leq M$.
(c) Some $(f_{n_k})$ converges to some $f$ uniformly on $[0,1]$.
(d) Since $\Phi$ is uniformly continuous on the rectangle $0 \leq x \leq 1$, $|y| \leq M_1$, $\Phi(t, f_{n_k}(t)) \to \Phi(t, f(t))$ uniformly on $[0,1]$.
(e) $\Delta_n(t) \to 0$ uniformly on $[0,1]$, since $\Delta_n(t) = \Phi(x_i, f_n(x_i)) - \Phi(t, f_n(t))$ in $(x_i, x_{i+1})$.
(f) Hence $f(x) = c + \int_0^x \Phi(t, f(t))\,dt$. This $f$ is a solution of the given problem.

##### Solution

---

### Problem 26
Prove an analogous existence theorem for the initial-value problem
$$
\mathbf{y}' = \Phi(\mathbf{x}, \mathbf{y}), \qquad \mathbf{y}(0) = \mathbf{c},
$$
where now $\mathbf{c} \in \mathbb{R}^k$, $\mathbf{y} \in \mathbb{R}^k$, and $\Phi$ is a continuous bounded mapping of the part of $\mathbb{R}^{k+1}$ defined by $0 \leq x \leq 1$, $\mathbf{y} \in \mathbb{R}^k$ into $\mathbb{R}^k$. (Compare Exercise 5.28.) Hint: Use the vector-valued version of Theorem 7.25.

##### Solution

---