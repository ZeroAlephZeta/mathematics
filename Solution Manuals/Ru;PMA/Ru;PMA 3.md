---
prev: "[[Ru;PMA 2]]"
next: "[[Ru;PMA 4]]"
aliases:
  - Chapter 3
  - Numerical Sequences and Series
---
### Problem 1
Prove that convergence of $(s_{\mathrm{n}})$ implies convergence of $(|s_{\mathrm{n}}|)$. Is the converse true?

##### Solution

---

### Problem 2
Calculate $\lim_{n\to \infty}(\sqrt{n^{2} + n} - n)$.

##### Solution

---

### Problem 3
If $s_{1} = \sqrt{2}$ and
$$
s_{\mathrm{n} + 1} = \sqrt{2 + \sqrt{s_{\mathrm{n}}}}\qquad (\mathrm{n} = 1,2,3,\ldots),
$$
prove that $(s_{\mathrm{n}})$ converges and that $s_{\mathrm{n}}< 2$ for $\mathfrak{n} = 1,2,3,\ldots$.

##### Solution

---

### Problem 4
Find the upper and lower limits of the sequence $(s_{\mathrm{n}})$ defined by
$$
s_{1} = 0;\qquad s_{2\mathrm{m}} = \frac{s_{2\mathrm{m} - 1}}{2};\qquad s_{2\mathrm{m} + 1} = \frac{1}{2} + s_{2\mathrm{m}}.
$$

##### Solution

---

### Problem 5
For any two real sequences $(\mathbf{a}_{\mathrm{n}})$, $(\mathbf{b}_{\mathrm{n}})$, prove that
$$
\lim_{n\to \infty}\sup (\mathbf{a}_{\mathrm{n}} + \mathbf{b}_{\mathrm{n}})\leq \lim_{n\to \infty}\sup \mathbf{a}_{\mathrm{n}} + \lim_{n\to \infty}\sup \mathbf{b}_{\mathrm{n}},
$$
provided the sum on the right is not of the form $\infty - \infty$.

##### Solution

---

### Problem 6
Investigate the behavior (convergence or divergence) of $\Sigma \mathbf{a}_{\mathrm{n}}$ if
(a) $\mathbf{a}_{\mathrm{n}} = \sqrt{\mathbf{n} + 1} -\sqrt{\mathbf{n}}$
(b) $\mathbf{a}_{\mathrm{n}} = (\sqrt{\mathbf{n} + 1} -\sqrt{\mathbf{n}}) / \mathbf{n}$
(c) $\mathbf{a}_{\mathrm{n}} = (\sqrt{\mathbf{n}} -1)^{\mathrm{n}}$
(d) $\mathbf{a}_{\mathrm{n}} = 1 / (1 + z^{\mathrm{n}})$, for complex values of $\mathbf{z}$

##### Solution

---

### Problem 7
Prove that the convergence of $\Sigma \mathbf{a}_{\mathrm{n}}$ implies the convergence of
$$
\sum_{n = 1}^{\infty}\frac{\sqrt{\mathbf{a}_{\mathrm{n}}}}{\mathbf{n}},
$$
if $\mathbf{a}_{\mathrm{n}}\geq 0$.

##### Solution

---

### Problem 8
If $\Sigma \mathbf{a}_{\mathrm{n}}$ converges and if $(\mathbf{b}_{\mathrm{n}})$ is monotonic and bounded, prove that $\Sigma \mathbf{a}_{\mathrm{n}}\mathbf{b}_{\mathrm{n}}$ converges.

##### Solution

---

### Problem 9
Find the radius of convergence of each of the following power series:
$$
\begin{array}{r l}
& {\mathrm{(a)}\sum \mathrm{n}^{3}z^{\mathrm{n}},\qquad \mathrm{(b)}\sum \frac{2^{\mathrm{n}}}{\mathrm{n}!} z^{\mathrm{n}},}\\
& {\mathrm{(c)}\sum \frac{2^{\mathrm{n}}}{\mathrm{n}^{2}} z^{\mathrm{n}},\qquad \mathrm{(d)}\sum \frac{\mathrm{n}^{3}}{3^{\mathrm{n}}} z^{\mathrm{n}}.}
\end{array}
$$

##### Solution

---

### Problem 10
Suppose that the coefficients of the power series $\Sigma a_{n}z^{n}$ are integers, infinitely many of which are distinct from zero. Prove that the radius of convergence is at most 1.

##### Solution

---

### Problem 11
Suppose $a_{n} > 0, s_{n} = a_{1} + \dots +a_{n}$, and $\Sigma a_{n}$ diverges.
(a) Prove that $\sum a_{n} / (1 + a_{n})$ diverges.
(b) Prove that
$$
\frac{a_{N + 1}}{s_{N + 1}} +\dots +\frac{a_{N + k}}{s_{N + k}}\geq 1 - \frac{s_{N}}{s_{N + k}}
$$
and deduce that $\sum a_{n} / s_{n}$ diverges.
(c) Prove that
$$
\frac{a_{n}}{s_{n}^{2}}\leq \frac{1}{s_{n - 1}} -\frac{1}{s_{n}}
$$
and deduce that $\sum a_{n} / s_{n}^{2}$ converges.
(d) What can be said about
$$
\sum \frac{a_{n}}{1 + n a_{n}}\quad \mathrm{and}\quad \sum \frac{a_{n}}{1 + n^{2}a_{n}}?
$$

##### Solution

---

### Problem 12
Suppose $a_{n} > 0$ and $\Sigma a_{n}$ converges. Put
$$
r_{n} = \sum_{m = n}^{\infty}a_{m}.
$$
(a) Prove that
$$
\frac{a_{m}}{r_{m}} +\dots +\frac{a_{n}}{r_{n}} >1 - \frac{r_{n}}{r_{m}}
$$
if $m< n$ and deduce that $\sum a_{n} / r_{n}$ diverges.
(b) Prove that
$$
\frac{a_{n}}{\sqrt{r_{n}}} < 2(\sqrt{r_{n}} -\sqrt{r_{n + 1}})
$$
and deduce that $\sum a_{n} / \sqrt{r_{n}}$ converges.

##### Solution

---

### Problem 13
Prove that the Cauchy product of two absolutely convergent series converges absolutely.

##### Solution

---

### Problem 14
If $(s_{n})$ is a complex sequence, define its arithmetic means $\sigma_{n}$ by
$$
\sigma_{n} = \frac{s_{0} + s_{1} + \dots + s_{n}}{n + 1}\qquad (n = 0,1,2,\dots).
$$
(a) If $\lim s_{n} = s$ prove that $\lim \sigma_{n} = s$.
(b) Construct a sequence $(s_{n})$ which does not converge, although $\lim \sigma_{n} = 0$.
(c) Can it happen that $s_{n} > 0$ for all $n$ and that $\lim \sup s_{n} = \infty$, although $\lim \sigma_{n} = 0$?
(d) Put $a_{n} = s_{n} - s_{n - 1}$ for $n\geq 1$. Show that
$$
s_{n} - \sigma_{n} = \frac{1}{n + 1}\sum_{k = 1}^{n}k a_{k}.
$$
Assume that $\lim (n a_{n}) = 0$ and that $(\sigma_{n})$ converges. Prove that $(s_{n})$ converges. [This gives a converse of (a), but under the additional assumption that $n a_{n}\to 0$.]
(e) Derive the last conclusion from a weaker hypothesis: Assume $M< \infty ,|n a_{n}|\leq M$ for all $n$, and $\lim \sigma_{n} = \sigma$. Prove that $\lim s_{n} = \sigma$ by completing the following outline:
If $m< n$ then
$$
s_{n} - \sigma_{n} = \frac{m + 1}{n - m} (\sigma_{n} - \sigma_{m}) + \frac{1}{n - m}\sum_{i = m + 1}^{n}(s_{n} - s_{i}).
$$
For these $i$,
$$
|s_{\mathrm{n}} - s_{\mathrm{i}}|\leq \frac{(n - \mathrm{i})M}{\mathrm{i} + 1}\leq \frac{(n - m - 1)M}{m + 2}.
$$
Fix $\epsilon >0$ and associate with each $n$ the integer $m$ that satisfies
$$
\mathrm{m}\leq \frac{\mathrm{n} - \epsilon}{1 + \epsilon} < \mathrm{m} + 1.
$$
Then $(\mathrm{m} + 1) / (\mathrm{n} - \mathrm{m})\leq 1 / \epsilon$ and $|s_{\mathrm{n}} - s_{\mathrm{i}}|< M\epsilon$. Hence
$$
\lim_{n\to \infty}\sup |s_{\mathrm{n}} - \sigma |\leq M\epsilon .
$$
Since $\epsilon$ was arbitrary, $\lim s_{\mathrm{n}} = \sigma$.

##### Solution

---

### Problem 15
Definition 3.21 can be extended to the case in which the $\mathbf{a}_{\mathrm{n}}$ lie in some fixed $\mathbb{R}^{\mathrm{k}}$. Absolute convergence is defined as convergence of $\sum |\mathbf{a}_{\mathrm{n}}|$. Show that Theorems 3.22, 3.33, 3.25(a), 3.33, 3.34, 3.42, 3.45, 3.47, and 3.55 are true in this more general setting. (Only slight modifications are required in any of the proofs.)

##### Solution

---

### Problem 16
Fix a positive number $\alpha$. Choose $\mathbf{x}_{1} > \sqrt{\alpha}$, and define $\mathbf{x}_{2}, \mathbf{x}_{3}, \mathbf{x}_{4}, \ldots$ by the recursion formula
$$
\mathbf{x}_{\mathrm{n} + 1} = \frac{1}{2}\left(\mathbf{x}_{\mathrm{n}} + \frac{\alpha}{\mathbf{x}_{\mathrm{n}}}\right).
$$
(a) Prove that $(\mathbf{x}_{\mathrm{n}})$ decreases monotonically and that $\lim \mathbf{x}_{\mathrm{n}} = \sqrt{\alpha}$.
(b) Put $\epsilon_{\mathrm{n}} = \mathbf{x}_{\mathrm{n}} - \sqrt{\alpha}$ and show that
$$
\epsilon_{\mathrm{n} + 1} = \frac{\epsilon_{\mathrm{n}}^{2}}{2\mathbf{x}_{\mathrm{n}}} < \frac{\epsilon_{\mathrm{n}}^{2}}{2\sqrt{\alpha}}
$$
so that, setting $\beta = 2\sqrt{\alpha}$,
$$
\epsilon_{\mathrm{n} + 1}< \beta \left(\frac{\epsilon_{1}}{\beta}\right)^{2n}\qquad (\mathrm{n} = 1,2,3,\ldots).
$$
(c) This is a good algorithm for computing square roots, since the recursion formula is simple and the convergence is extremely rapid. For example, if $\alpha = 3$ and $\mathbf{x}_{1} = 2$, show that $\epsilon_{1} / \beta < 1 / 10$ and that therefore
$$
\epsilon_{5}< 4\cdot 10^{-16},\qquad \epsilon_{6}< 4\cdot 10^{-32}.
$$

##### Solution

---

### Problem 17
Fix $\alpha >1$. Take $\mathbf{x}_{1} > \sqrt{\alpha}$ and define
$$
\mathbf{x}_{\mathrm{n} + 1} = \frac{\alpha + \mathbf{x}_{\mathrm{n}}}{1 + \mathbf{x}_{\mathrm{n}}} = \mathbf{x}_{\mathrm{n}} + \frac{\alpha - \mathbf{x}_{\mathrm{n}}^{2}}{1 + \mathbf{x}_{\mathrm{n}}}.
$$
(a) Prove that $\mathbf{x}_{1} > \mathbf{x}_{3} > \mathbf{x}_{5} > \dots$.
(b) Prove that $\mathbf{x}_{2}< \mathbf{x}_{4}< \mathbf{x}_{6}< \dots$.
(c) Prove that $\lim \mathbf{x}_{\mathrm{n}} = \sqrt{\alpha}$.
(d) Compare the rapidity of convergence of this process with the one described in Exercise 3.16.

##### Solution

---

### Problem 18
Replace the recursion formula of Exercise 3.16 by
$$
\mathbf{x}_{\mathrm{n} + 1} = \frac{\mathbf{p} - 1}{\mathbf{p}}\mathbf{x}_{\mathrm{n}} + \frac{\alpha}{\mathbf{p}}\mathbf{x}_{\mathrm{n}}^{-p + 1},
$$
where $p$ is a fixed positive integer, and describe the behavior of the resulting sequences $(\mathbf{x}_{\mathrm{n}})$.

##### Solution

---

### Problem 19
Associate to each sequence $\alpha = (\alpha_{\mathrm{n}})$ in which $\alpha_{\mathrm{n}}$ is $0$ or $2$, the real number
$$
\mathbf{x}(\mathbf{a}) = \sum_{n = 1}^{\infty}\frac{\alpha_{n}}{3^{n}}.
$$
Prove that the set of all $\mathbf{x}(\mathbf{a})$ is precisely the Cantor set described in Theorem 2.44.

##### Solution

---

### Problem 20
Suppose $(\mathfrak{p}_{\mathrm{n}})$ is a Cauchy sequence in a metric space $X,$ and some subsequence $(\mathfrak{p}_{\mathrm{n_{1}}})$ converges to a point $\mathfrak{p}\in \mathbf{X}.$ Prove that the full sequence $(\mathfrak{p}_{\mathrm{n}})$ converges to $\mathfrak{p}$.

##### Solution

---

### Problem 21
Prove the following analogue of Theorem 3.10(b): If $(\mathsf{E}_{\mathrm{n}})$ is a sequence of closed, nonempty, and bounded sets in a complete metric space $X,$ if $\mathsf{E}_{\mathrm{n}}\supset \mathsf{E}_{\mathrm{n} + 1},$ and if
$$
\lim_{n\to \infty}\mathrm{diam}\mathrm{E}_{\mathrm{n}} = 0,
$$
then $\cap_{n = 1}^{\infty}\mathsf{E}_{\mathrm{n}}$ consists of exactly one point.

##### Solution

---

### Problem 22
Suppose $X$ is a nonempty complete metric space, and $(\mathsf{G}_{\mathrm{n}})$ is a sequence of dense open subsets of $X.$ Prove Baire's theorem, namely, that $\cap_{n = 1}^{\infty}\mathsf{G}_{\mathrm{n}}$ is not empty (In fact, it is dense in $X,$ ) Hint: Find a shrinking sequence of neighborhoods $\mathsf{E}_{\mathrm{n}}$ such that $\mathsf{E}_{\mathrm{n}}\subset \mathsf{G}_{\mathrm{n}},$ and apply Exercise 3.21.

##### Solution

---

### Problem 23
Suppose $(\mathfrak{p}_{\mathrm{n}})$ and $(\mathfrak{q}_{\mathrm{n}})$ are Cauchy sequences in a metric space $X.$ Show that the sequence $(\mathrm{d}(\mathfrak{p}_{\mathrm{n}},\mathfrak{q}_{\mathrm{n}}))$ converges. Hint: For any $\mathfrak{m},\mathfrak{n},$
$$
\mathrm{d}(\mathfrak{p}_{\mathrm{n}},\mathfrak{q}_{\mathrm{n}})\leq \mathrm{d}(\mathfrak{p}_{\mathrm{n}},\mathfrak{p}_{\mathrm{m}}) + \mathrm{d}(\mathfrak{p}_{\mathrm{m}},\mathfrak{q}_{\mathrm{m}}) + \mathrm{d}(\mathfrak{q}_{\mathrm{m}},\mathfrak{q}_{\mathrm{n}});
$$
it follows that
$$
|\mathrm{d}(\mathfrak{p}_{\mathrm{n}},\mathfrak{q}_{\mathrm{n}}) - \mathrm{d}(\mathfrak{p}_{\mathrm{m}},\mathfrak{q}_{\mathrm{m}})|
$$
is small if m and n are large.

##### Solution

---

### Problem 24
Let $X$ be a metric space.
(a) Call two Cauchy sequences $(\mathfrak{p}_{\mathrm{n}}),(\mathfrak{q}_{\mathrm{n}})$ in $X$ equivalent if
$$
\lim_{n\to \infty}\mathrm{d}(\mathfrak{p}_{\mathrm{n}},\mathfrak{q}_{\mathrm{n}}) = 0.
$$
Prove that this is an equivalence relation.
(b) Let $X^{*}$ be the set of all equivalence classes so obtained. If $\mathsf{P}\in X^{*},$ $Q\in X^{*},(\mathfrak{p}_{\mathrm{n}})\in \mathsf{P},$ $(\mathfrak{q}_{\mathrm{n}})\in \mathbb{Q},$ define
$$
\Delta (\mathsf{P},\mathsf{Q}) = \lim_{n\to \infty}\mathrm{d}(\mathfrak{p}_{\mathrm{n}},\mathfrak{q}_{\mathrm{n}});
$$
by Exercise 3.23, this limit exists. Show that the number $\Delta (\mathsf{P},\mathsf{Q})$ is unchanged if $(\mathfrak{p}_{\mathrm{n}})$ and $(\mathfrak{q}_{\mathrm{n}})$ are replaced by equivalent subsequences, and hence that $\Delta$ is a distance function in $X^{*}$.
(c) Prove that the resulting metric space $X^{*}$ is complete.
(d) For each $\mathfrak{p}\in X,$ there is a Cauchy sequence all of whose terms are $\mathfrak{p};$ let $\mathsf{P}_{\mathrm{p}}$ be the element of $X^{*}$ which contains this sequence. Prove that
$$
\Delta (\mathsf{P}_{\mathrm{p}},\mathsf{P}_{\mathrm{q}}) = \mathrm{d}(\mathsf{p},\mathsf{q})
$$
for all $\mathfrak{p},\mathfrak{q}\in X.$ In other words, the mapping $\phi$ defined by $\phi (\mathfrak{p}) = \mathsf{P}_{\mathfrak{p}}$ is an isometry (i.e., a distance- preserving mapping) of $X$ into $X^{*}$.
(e) Prove that $\phi (X)$ is dense in $X^{*}$ and that $\phi (X) = X^{*}$ if $X$ is complete. By (d), we may identify $X$ and $\phi (X)$ and thus regard $X$ as embedded in the complete metric space $X^{*}$ We call $X^{*}$ the completion of $X$.

##### Solution

---

### Problem 25
Let $X$ be the metric space whose points are the rational numbers, with the metric $\mathrm{d}(\mathrm{x},\mathrm{y}) = \left|\mathrm{x} - \mathrm{y}\right|$. What is the completion of this space? (Compare Exercise 3.24).

##### Solution

---