---
prev: "[[Ru;PMA 7]]"
next: "[[Ru;PMA 9]]"
aliases:
  - Chapter 8
  - Some Special Functions
---
### Problem 1
Define
[unclear: equation[[388, 347, 606, 389]]]
Prove that $f$ has derivatives of all orders at $x = 0$ and that $\mathbf{f}^{(n)}(0) = 0$ for $n = 1,2,3,\ldots$

##### Solution

---

### Problem 2
Let $\mathbf{a}_{ij}$ be the number in the $i$th row and $j$th column of the array
[unclear: equation[[388, 433, 608, 551]]]
so that
[unclear: equation[[406, 569, 589, 625]]]
Prove that
[unclear: equation[[344, 639, 651, 675]]]

##### Solution

---

### Problem 3
Prove that
$$
\sum_{\mathrm{i}}\sum_{\mathrm{j}}\mathbf{a}_{\mathrm{ij}} = \sum_{\mathrm{j}}\sum_{\mathrm{i}}\mathbf{a}_{\mathrm{ij}}
$$
if $\mathbf{a}_{ij} \geq 0$ for all $i$ and $j$ (the case $+\infty = +\infty$ may occur).

##### Solution

---

### Problem 4
Prove the following limit relations:
[unclear: (some expressions are missing in the PDF, we omit)]

##### Solution

---

### Problem 5
Find the following limits:
$$
\lim_{x\to 0}\frac{\mathrm{e} - (1 + x)^{1 / x}}{x}.
$$
$$
\lim_{n\to \infty}\frac{n}{\log n}\left[n^{1 / n} - 1\right].
$$
$$
\lim_{x\to 0}\frac{\tan x - x}{x(1 - \cos x)}.
$$
$$
\lim_{x\to 0}\frac{x - \sin x}{\tan x - x}.
$$

##### Solution

---

### Problem 6
Suppose $\operatorname {f}(\mathbf{x})\operatorname {f}(\mathbf{y}) = \operatorname {f}(\mathbf{x} + \mathbf{y})$ for all real $\mathbf{x}$ and $\mathbf{y}$.
(a) Assuming that $\mathbf{f}$ is differentiable and not zero, prove that
$$
\operatorname {f}(\mathbf{x}) = \mathbf{e}^{\mathbf{c}\mathbf{x}}
$$
where $c$ is a constant.
(b) Prove the same thing, assuming only that $\mathbf{f}$ is continuous.

##### Solution

---

### Problem 7
If $0< x< \frac{\pi}{2}$ prove that
$$
\frac{2}{\pi} < \frac{\sin x}{x} < 1.
$$

##### Solution

---

### Problem 8
For $\mathbf{n} = 0,1,2,\ldots$ and $\mathbf{x}$ real, prove that
$$
|\sin n x|\leq n |\sin x|.
$$
Note that this inequality may be false for other values of $\mathbf{n}$. For instance,
$$
\left|\sin \frac{1}{2}\pi \right| > \frac{1}{2}\left|\sin \pi \right|.
$$

##### Solution

---

### Problem 9
(a) Put $\mathbf{s}_{\mathbf{N}} = 1 + \left(\frac{1}{2}\right) + \dots + (1 / \mathbf{N})$. Prove that
$$
\lim_{N\to \infty}(\mathbf{s}_{\mathbf{N}} - \log \mathbf{N})
$$
exists. (The limit, often denoted by $\gamma$, is called Euler's constant. Its numerical value is $0.5772\ldots$. It is not known whether $\gamma$ is rational or not.)
(b) Roughly how large must $\mathbf{m}$ be so that $\mathbf{N} = 10^{\mathrm{m}}$ satisfies $\mathbf{s}_{\mathbf{N}} > 100$?

##### Solution

---

### Problem 10
Prove that $\sum 1 / \mathrm{p}$ diverges; the sum extends over all primes.
(This shows that the primes form a fairly substantial subset of the positive integers.)
Hint: Given $\mathbf{N}$, let $\mathbf{p}_{1},\ldots ,\mathbf{p}_{\mathbf{k}}$ be those primes that divide at least one integer $\leq \mathbf{N}$. Then
$$
\sum_{\mathbf{n} = 1}^{\mathbf{N}}\frac{1}{\mathbf{n}}\leq \prod_{\mathbf{j} = 1}^{\mathbf{k}}\left(1 + \frac{1}{\mathbf{p}_{\mathbf{j}}} +\frac{1}{\mathbf{p}_{\mathbf{j}}^{2}} +\dots\right)
$$
$$
\qquad = \prod_{\mathbf{j} = 1}^{\mathbf{k}}\left(1 - \frac{1}{\mathbf{p}_{\mathbf{j}}}\right)^{-1}
$$
$$
\qquad \leq \exp \sum_{\mathbf{j} = 1}^{\mathbf{k}}\frac{2}{\mathbf{p}_{\mathbf{j}}}.
$$
The last inequality holds because
$$
(1 - x)^{-1}\leq \mathrm{e}^{2x}
$$
if $0\leq x\leq \frac{1}{2}$.
There are many proofs of this result. See, for instance, the article by I. Niven in Amer. Math. Monthly, vol. 78, 1971, pp. 272- 273, and the one by R. Bellman in Amer. Math. Monthly, vol. 50, 1943, pp. 318- 319.

##### Solution

---

### Problem 11
Suppose $f\in \mathcal{R}$ on $[0,A]$ for all $A< \infty$, and $f(x)\to 1$ as $x\to +\infty$. Prove that
$$
\lim_{t\to 0}\mathrm{t}\int_{0}^{\infty}\mathrm{e}^{-t x}\mathrm{f}(\mathrm{x})\mathrm{d}x = 1\qquad (\mathrm{t} > 0).
$$

##### Solution

---

### Problem 12
Suppose $0< \delta < \pi$, $f(x) = 1$ if $|x|\leq \delta$, $f(x) = 0$ if $\delta < |x|\leq \pi$, and $f(x + 2\pi) = f(x)$ for all $x$.
(a) Compute the Fourier coefficients of $f$.
(b) Conclude that
$$
\sum_{n = 1}^{\infty}\frac{\sin(n\delta)}{n} = \frac{\pi - \delta}{2}\qquad (0< \delta < \pi).
$$
(c) Deduce from Parseval's theorem that
$$
\sum_{n = 1}^{\infty}\frac{\sin^{2}(n\delta)}{n^{2}\delta} = \frac{\pi - \delta}{2}.
$$
(d) Let $\delta \to 0$ and prove that
$$
\int_{0}^{\infty}\left(\frac{\sin x}{x}\right)^{2}\mathrm{d}x = \frac{\pi}{2}.
$$
(e) Put $\delta = \pi /2$ in (c). What do you get?

##### Solution

---

### Problem 13
Put $f(x) = x$ if $0\leq x< 2\pi$, and apply Parseval's theorem to conclude that
$$
\sum_{n = 1}^{\infty}\frac{1}{n^{2}} = \frac{\pi^{2}}{6}.
$$

##### Solution

---

### Problem 14
If $f(x) = (\pi - |x|)^{2}$ on $[-\pi ,\pi ]$, prove that
$$
f(x) = \frac{\pi^{2}}{3} +\sum_{n = 1}^{\infty}\frac{4}{n^{2}}\cos n x
$$
and deduce that
$$
\sum_{n = 1}^{\infty}\frac{1}{n^{2}} = \frac{\pi^{2}}{6},\qquad \sum_{n = 1}^{\infty}\frac{1}{n^{4}} = \frac{\pi^{4}}{90}.
$$
(A recent article by E. L. Stark contains many references to series of the form $\sum n^{- s}$ where $s$ is a positive integer. See Math. Mag., vol. 47, 1947, pp. 197- 202.)

##### Solution

---

### Problem 15
With $\mathrm{D}_{\mathrm{n}}$ as defined in (8.77), put
$$
\mathrm{K}_{\mathrm{N}}(\mathrm{x}) = \frac{1}{\mathrm{N} + 1}\sum_{\mathrm{n} = 0}^{\mathrm{N}}\mathrm{D}_{\mathrm{n}}(\mathrm{x}).
$$
Prove that
$$
\mathrm{K}_{\mathrm{N}}(\mathrm{x}) = \frac{1}{\mathrm{N} + 1}\cdot \frac{1 - \cos(\mathrm{N} + 1)\mathrm{x}}{1 - \cos\mathrm{x}}
$$
and that
$$
\mathrm{K}_{\mathrm{N}}\geq 0,
$$
$$
\frac{1}{2\pi}\int_{-\pi}^{\pi}\mathrm{K}_{\mathrm{N}}(\mathrm{x})\mathrm{d}\mathrm{x} = 1,
$$
$$
\mathrm{K}_{\mathrm{N}}(\mathrm{x})\leq \frac{1}{\mathrm{N} + 1}\cdot \frac{2}{1 - \cos\delta}\ \mathrm{if}\ 0< \delta \leq |\mathrm{x}|\leq \pi .
$$
If $\mathbf{s}_{\mathrm{N}} = \mathbf{s}_{\mathrm{N}}(\mathrm{f};\mathrm{x})$ is the $N$th partial sum of the Fourier series of $\mathrm{f}$, consider the arithmetic means
$$
\sigma_{\mathrm{N}} = \frac{s_{0} + s_{1} + \cdots + s_{\mathrm{N}}}{\mathrm{N} + 1}.
$$
Prove that
$$
\sigma_{\mathrm{N}}(\mathrm{f};\mathrm{x}) = \frac{1}{2\pi}\int_{-\pi}^{\pi}\mathrm{f}(\mathrm{x} - \mathrm{t})\mathrm{K}_{\mathrm{N}}(\mathrm{t})\mathrm{d}\mathrm{t},
$$
and hence prove Fejér's Theorem:
If $f$ is continuous, with period $2\pi$, then $\sigma_{\mathrm{N}}(\mathrm{f};\mathrm{x})\to \mathrm{f}(\mathrm{x})$ uniformly on $[-\pi ,\pi ]$.
Hint: Use properties (a), (b), (c) to proceed as in Theorem 7.26.

##### Solution

---

### Problem 16
Prove a pointwise version of Fejér's Theorem:
If $\mathrm{f}\in \mathcal{R}$ and $\mathrm{f}(\mathrm{x} + )$, $\mathrm{f}(\mathrm{x} - )$ exist for some $\mathbf{x}$, then
$$
\lim_{\mathrm{N}\to \infty}\sigma_{\mathrm{N}}(\mathrm{f};\mathrm{x}) = \frac{1}{2} [\mathrm{f}(\mathrm{x} + ) + \mathrm{f}(\mathrm{x} - )].
$$

##### Solution

---

### Problem 17
Assume $f$ is bounded and monotonic on $[-\pi ,\pi ]$, with Fourier coefficients $\mathbf{c}_{\mathrm{n}}$, as given by (8.62).
(a) Use Exercise 6.17 to prove that $(\mathrm{n}\mathbf{c}_{\mathrm{n}})$ is a bounded sequence.
(b) Combine (a) with Exercise 8.16 and with Exercise 3.14(e) to conclude that
$$
\lim_{\mathrm{N}\to \infty}s_{\mathrm{N}}(\mathrm{f};\mathrm{x}) = \frac{1}{2} [\mathrm{f}(\mathrm{x} + ) + \mathrm{f}(\mathrm{x} - )]
$$
for every $\mathbf{x}$.
(c) Assume only that $\mathrm{f}\in \mathcal{R}$ on $[-\pi ,\pi ]$ and that $f$ is monotonic in some segment $(\alpha ,\beta)\subset [-\pi ,\pi ]$. Prove that the conclusion of (b) holds for every $\mathbf{x}\in (\alpha ,\beta)$.
(This is an application of the localization theorem.)

##### Solution

---

### Problem 18
Define
$$
\mathrm{f}(\mathrm{x}) = \mathrm{x}^{3} - \sin^{2}\mathrm{x}\tan \mathrm{x},
$$
$$
\mathrm{g}(\mathrm{x}) = 2\mathrm{x}^{2} - \sin^{2}\mathrm{x} - \mathrm{x}\tan \mathrm{x}.
$$
Find out, for each of these two functions, whether it is positive or negative for all $\mathbf{x}\in (0,\pi /2)$ or whether it changes sign. Prove your answer.

##### Solution

---

### Problem 19
Suppose $f$ is a continuous function on $\mathbb{R}^{1}$, $\mathrm{f}(\mathrm{x} + 2\pi) = \mathrm{f}(\mathrm{x})$, and $\alpha /\pi$ is irrational. Prove that
$$
\lim_{\mathrm{N}\to \infty}\frac{1}{\mathrm{N}}\sum_{\mathrm{n} = 1}^{\mathrm{N}}\mathrm{f}(\mathrm{x} + \mathrm{n}\alpha) = \frac{1}{2\pi}\int_{-\pi}^{\pi}\mathrm{f}(\mathrm{t})\mathrm{d}\mathrm{t}
$$
for every $\mathbf{x}$. Hint: Do it first for $\mathrm{f}(\mathrm{x}) = \mathrm{e}^{\mathrm{i}\mathrm{k}\mathrm{x}}$.

##### Solution

---

### Problem 20
The following simple computation yields a good approximation to Stirling's formula. For $\mathrm{m} = 1,2,3,\ldots$, define
$$
\mathrm{f}(\mathrm{x}) = (\mathrm{m} + 1 - \mathrm{x})\log \mathrm{m} + (\mathrm{x} - \mathrm{m})\log (\mathrm{m} + 1)
$$
if $\mathfrak{m}\leq \mathfrak{x}\leq \mathfrak{m} + 1$, and define
$$
\mathfrak{g}(\mathfrak{x}) = \frac{\mathfrak{x}}{\mathfrak{m}} -1 + \log \mathfrak{m}
$$
if $\mathfrak{m} - \frac{1}{2}\leq \mathfrak{x}< \mathfrak{m} + \frac{1}{2}$. Draw the graphs of $\mathfrak{f}$ and $\mathfrak{g}$. Note that $\mathrm{f}(\mathrm{x})\leq \log \mathrm{x}\leq \mathrm{g}(\mathrm{x})$ if $\mathbf{x}\geq 1$ and that
$$
\int_{1}^{\mathfrak{n}}\mathrm{f}(\mathrm{x})\mathrm{d}\mathrm{x} = \log (\mathfrak{n}!) - \frac{1}{2}\log \mathfrak{n} > -\frac{1}{8} +\int_{1}^{\mathfrak{n}}\mathrm{g}(\mathrm{x})\mathrm{d}\mathrm{x}.
$$
Integrate $\log \mathbf{x}$ over $[1,\mathfrak{n}]$. Conclude that
$$
\frac{7}{8} < \log (\mathfrak{n}!) - \left(\mathfrak{n} + \frac{1}{2}\right)\log \mathfrak{n} + \mathfrak{n}< 1
$$
for $\mathfrak{n} = 2,3,4,\ldots$ (Note: $\log \sqrt{2\pi}\sim 0.918$.) Thus
$$
\mathrm{e}^{7 / 8}< \frac{\mathfrak{n}!}{(\mathfrak{n} / \mathrm{e})^{\mathfrak{n}}\sqrt{\mathfrak{n}}} < \mathrm{e}.
$$

##### Solution

---

### Problem 21
Let
$$
\mathrm{L}_{\mathfrak{n}} = \frac{1}{2\pi}\int_{-\pi}^{\pi}|\mathrm{D}_{\mathfrak{n}}(\mathfrak{t})|\mathrm{d}\mathfrak{t}\qquad (\mathfrak{n} = 1,2,3,\ldots).
$$
Prove that there exists a constant $C > 0$ such that
$$
\mathrm{L}_{\mathfrak{n}} > C\log \mathfrak{n}\qquad (\mathfrak{n} = 1,2,3,\ldots),
$$
or, more precisely, that the sequence
$$
\left(\mathrm{L}_{\mathfrak{n}} - \frac{4}{\pi^{2}}\log \mathfrak{n}\right)
$$
is bounded.

##### Solution

---

### Problem 22
If $\alpha$ is real and $-1< \mathbf{x}< 1$, prove Newton's binomial theorem
$$
(1 + \mathbf{x})^{\alpha} = 1 + \sum_{\mathfrak{n} = 1}^{\infty}\frac{\alpha(\alpha - 1)\cdot\cdot\cdot(\alpha - \mathfrak{n} + 1)}{\mathfrak{n}!}\mathbf{x}^{\mathfrak{n}}.
$$
Hint: Denote the right side by $\mathrm{f}(\mathbf{x})$. Prove that the series converges. Prove that
$$
(1 + \mathbf{x})\mathbf{f}^{\prime}(\mathbf{x}) = \alpha \mathbf{f}(\mathbf{x})
$$
and solve this differential equation.
Show also that
$$
(1 - \mathbf{x})^{-\alpha} = \sum_{\mathfrak{n} = 0}^{\infty}\frac{\Gamma(\mathfrak{n} + \alpha)}{\mathfrak{n}!\Gamma(\alpha)}\mathbf{x}^{\mathfrak{n}}
$$
if $- 1< \mathbf{x}< 1$ and $\alpha >0$.

##### Solution

---

### Problem 23
Let $\gamma$ be a continuously differentiable closed curve in the complex plane, with parameter interval $[a,b]$, and assume that $\gamma (t)\neq 0$ for every $\mathfrak{t}\in [a,b]$. Define the index of $\gamma$ to be
$$
\mathrm{Ind}(\gamma) = \frac{1}{2\pi\mathrm{i}}\int_{a}^{\mathfrak{b}}\frac{\gamma^{\prime}(\mathfrak{t})}{\gamma(\mathfrak{t})}\mathrm{d}\mathfrak{t}.
$$
Prove that $\operatorname {Ind}(\gamma)$ is always an integer.
Hint: There exists $\Phi$ on $[a,b]$ with $\Phi^{\prime} = \gamma^{\prime} / \gamma$, $\Phi (\alpha) = 0$. Hence $\gamma \exp (- \Phi)$ is constant. Since $\gamma (\mathfrak{a}) = \gamma (\mathfrak{b})$, it follows that $\exp \Phi (\mathfrak{b}) = \exp \Phi (\mathfrak{a}) = 1$. Note that $\Phi (\mathfrak{b}) = 2\pi \mathrm{i}\mathrm{Ind}(\gamma)$.
Compute $\operatorname {Ind}(\gamma)$ when $\gamma (\mathfrak{t}) = \mathrm{e}^{\mathrm{i}\mathfrak{n}\mathfrak{t}}$, $\alpha = 0$, $\mathfrak{b} = 2\pi$.
Explain why $\operatorname {Ind}(\gamma)$ is often called the winding number of $\gamma$ around $0$.

##### Solution

---

### Problem 24
Let $\gamma$ be as in Exercise 8.23, and assume in addition that the range of $\gamma$ does not intersect the negative real axis. Prove that $\operatorname {Ind}(\gamma) = 0$. Hint: For $0\leq c< \infty$, $\operatorname {Ind}(\gamma +c)$ is a continuous integer-valued function of $c$. Also, $\operatorname {Ind}(\gamma +c)\to 0$ as $c\to \infty$.

##### Solution

---

### Problem 25
Suppose $\gamma_{1}$ and $\gamma_{2}$ are curves as in Exercise 8.23, and
$$
|\gamma_{1}(\mathfrak{t}) - \gamma_{2}(\mathfrak{t})|< |\gamma_{1}(\mathfrak{t})|\qquad (\mathfrak{a}\leq \mathfrak{t}\leq \mathfrak{b}).
$$
Prove that $\operatorname {Ind}(\gamma_{1}) = \operatorname {Ind}(\gamma_{2})$.
Hint: Put $\gamma = \gamma_{2} / \gamma_{1}$. Then $|1 - \gamma |< 1$, hence $\operatorname {Ind}(\gamma) = 0$, by Exercise 8.24. Also,
$$
\frac{\gamma^{\prime}}{\gamma} = \frac{\gamma_{2}^{\prime}}{\gamma_{2}} -\frac{\gamma_{1}^{\prime}}{\gamma_{1}}.
$$

##### Solution

---

### Problem 26
Let $\gamma$ be a closed curve in the complex plane (not necessarily differentiable) with parameter interval $[0,2\pi]$, such that $\gamma (t)\neq 0$ for every $t\in [0,2\pi]$.
Choose $\delta >0$ so that $|\gamma (t)| > \delta$ for all $t\in [0,2\pi]$. If $\mathsf{P}_{1}$ and $\mathsf{P}_{2}$ are trigonometric polynomials such that $\left|\mathsf{P}_{1}(\mathfrak{t}) - \gamma (\mathfrak{t})\right|< \delta /4$ for all $t\in [0,2\pi]$ (their existence is assured by Theorem 8.15), prove that
$$
\operatorname {Ind}(\mathsf{P}_{1}) = \operatorname {Ind}(\mathsf{P}_{2})
$$
by applying Exercise 8.25.
Define this common value to be $\operatorname {Ind}(\gamma)$.
Prove that the statements of Exercises 8.24 and 8.25 hold without any differentiability assumption.

##### Solution

---

### Problem 27
Let $\mathfrak{f}$ be a continuous complex function defined in the complex plane. Suppose there is a positive integer $\mathfrak{n}$ and a complex number $c\neq 0$ such that
$$
\lim_{|z|\to \infty}z^{-\mathfrak{n}}\mathfrak{f}(z) = c.
$$
Prove that $\mathfrak{f}(z) = 0$ for at least one complex number $z$.
Note that this is a generalization of Theorem 8.8.
Hint: Assume $\mathfrak{f}(z)\neq 0$ for all $z$, define
$$
\gamma_{\mathrm{r}}(\mathfrak{t}) = \mathfrak{f}(\mathfrak{r}\mathfrak{e}^{\mathrm{i}\mathfrak{t}})
$$
for $0\leq \mathfrak{r}< \infty$, $0\leq \mathfrak{t}\leq 2\pi$, and prove the following statements about the curves $\gamma_{\mathrm{r}}$:
(a) $\operatorname {Ind}(\gamma_{0}) = 0$.
(b) $\operatorname {Ind}(\gamma_{\mathrm{r}}) = \mathfrak{n}$ for all sufficiently large $\mathfrak{r}$.
(c) $\operatorname {Ind}(\gamma_{\mathrm{r}})$ is a continuous function of $\mathfrak{r}$ on $[0,\infty)$.
[In (b) and (c), use the last part of Exercise 8.26.]
Show that (a), (b), and (c) are contradictory, since $\mathfrak{n} > 0$.

##### Solution

---

### Problem 28
Let $\overline{\mathbb{D}}$ be the closed unit disc in the complex plane. (Thus $z\in \overline{\mathbb{D}}$ if and only if $|z|\leq 1$.) Let $\mathfrak{g}$ be a continuous mapping of $\overline{\mathbb{D}}$ into the unit circle $\mathbb{T}$. (Thus, $|g(z)| = 1$ for every $z\in \overline{\mathbb{D}}$.) Prove that $g(z) = - z$ for at least one $z\in \mathbb{T}$.
Hint: For $0\leq \mathfrak{r}\leq 1$, $0\leq \mathfrak{t}\leq 2\pi$ put
$$
\gamma_{\mathrm{r}}(\mathfrak{t}) = \mathfrak{g}(\mathfrak{r}\mathfrak{e}^{\mathrm{i}\mathfrak{t}}),
$$
and put $\psi (t) = \mathfrak{e}^{-\mathrm{i}\mathfrak{t}}\gamma_{1}(t)$. If $g(z)\neq - z$ for every $z\in \mathbb{T}$, then $\psi (t)\neq - 1$ for every $t\in [0,2\pi]$. Hence $\operatorname {Ind}(\psi) = 0$, by Exercises 8.24 and 8.26. It follows that $\operatorname {Ind}(\gamma_{1}) = 1$. But $\operatorname {Ind}(\gamma_{0}) = 0$. Derive a contradiction, as in Exercise 8.27.

##### Solution

---

### Problem 29
Prove that every continuous mapping $\mathfrak{f}$ of $\overline{\mathbb{D}}$ into $\overline{\mathbb{D}}$ has a fixed point in $\overline{\mathbb{D}}$.
(This is the 2-dimensional case of Brouwer's fixed-point theorem.)
Hint: Assume $\operatorname {f}(z)\neq z$ for every $z\in \overline{\mathbb{D}}$. Associate to each $z\in \overline{\mathbb{D}}$ the point $\operatorname {g}(z)\in \mathbb{T}$ which lies on the ray that starts at $\operatorname {f}(z)$ and passes through $z$. Then $g$ maps $\overline{\mathbb{D}}$ into $\mathbb{T}$, $\operatorname {g}(z) = z$ if $z\in \mathbb{T}$, and $\mathfrak{g}$ is continuous, because
$$
\mathrm{g}(z) = z - \mathrm{s}(z)[\mathrm{f}(z) - z],
$$
where $\mathrm{s}(z)$ is the unique nonnegative root of a certain quadratic equation whose coefficients are continuous functions of $f$ and $z$. Apply Exercise 8.28.

##### Solution

---

### Problem 30
Use Stirling's formula to prove that
$$
\lim_{x\to \infty}\frac{\Gamma(x + c)}{x^c\Gamma(x)} = 1
$$
for every real constant $c$.

##### Solution

---

### Problem 31
In the proof of Theorem 7.26 it was shown that
$$
\int_{-1}^{1}(1 - x^{2})^{n}\mathrm{d}x\geq \frac{4}{3\sqrt{n}}
$$
for $\mathfrak{n} = 1,2,3,\ldots$. Use Theorem 8.20 and Exercise 8.30 to show the more precise result
$$
\lim_{n\to \infty}\sqrt{n}\int_{-1}^{1}(1 - x^{2})^{n}\mathrm{d}x = \sqrt{\pi}.
$$

##### Solution

---