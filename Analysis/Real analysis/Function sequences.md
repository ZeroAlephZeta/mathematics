---
tags:
  - real-analysis
  - analysis
---
A sequence is a function from $\mathbb{N}$ to some space. A function sequence is a sequence of functions with a common domain and codomain.

### Convergence

##### Pointwise convergence

>[!definition]+ Pointwise convergence
> Let $(f_{n}:E\to \mathbb{R})$ be a sequence of real functions on a set $E$. Then $(f_{n})$ is said to converge *pointwise* to $f:E\to \mathbb{R}$ if for each $x\in E$, the pointwise sequences converge: $(f_{n}(x))\to f(x)$.

For a finite set $E$, we see that a pointwise convergent sequence is just a list of converging [[Sequence|sequences]]. Since pointwise convergence only treats the sequences at individual entries of $E$, a pointwise convergent sequence is just an $E$-sized family of convergent real sequences.

##### Inefficacy of pointwise convergence

There are a few properties that we might want convergent function sequences to have:
1. The limit of a continuous sequence should be continuous.
2. Limits of functions should be preserved by convergence, as in, if $(f_{n})\to f$ then $$  \lim_{ t \to x } \lim_{ n \to \infty } f_{n}(t) = \lim_{ n \to \infty } \lim_{ t \to x } f_{n}(x) . $$
3. Limit of interable functions should be integrable and the integral should be preserved, as in, if $(f_{n})\to f$, then $$  \int_{a}^{b} \lim_{ n \to \infty } f_{n} = \lim_{ n \to \infty } \int_{a}^{b} f_{n}.  $$
4. Limit of differentiable functions should be differentiable, and the derivatives should converge as well.

For each condition there is a pointwise convergent counterexample.

##### Uniform convergence

>[!definition]+ Uniform convergence
> A a sequence $(f_{n})$ of functions $f_{n}:E\to \mathbb{R}$ is said to converge *uniformly* to $f:E\to \mathbb{R}$ if for all $\varepsilon>0$ there is $N\in \mathbb{N}$ such that $$  \lvert f_{n}(x)-f(x) \rvert <\varepsilon, \quad \forall x\in E,\;\forall n\geq N . $$

To compare the definitions of the two convergences,
$$  \begin{align}
\text{Pointwise}:\quad \quad    \forall\varepsilon>0,\;\boxed{ \forall x\in E,\;\exists N\in \mathbb{N} }: \forall n\geq N,  \quad \lvert f_{n}(x)-f(x) \rvert <\varepsilon. \\
\text{Uniform}:\quad \quad   \forall\varepsilon>0,\;\boxed{ \exists N\in \mathbb{N}:\;\forall x\in E }, \forall n\geq N, \quad \lvert f_{n}(x)-f(x) \rvert <\varepsilon.
\end{align}  $$

