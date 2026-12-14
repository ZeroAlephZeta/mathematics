---
aliases:
  - Section 19
  - The Product Topology
---
### Problem 1

Prove [[Product topology#^0bd074|Theorem 19.2]].

---

### Problem 2

Prove [[Product topology#^9b4039|Theorem 19.3]].

---

### Problem 3

Prove [[Product topology#^4200a2|Theorem 19.4]].

---

### Problem 4

Show that $(X_{1}\times \cdots\times X_{n-1})\times X_{n}$ is homeomorphic to $X_{1}\times \cdots\times X_{n}$.

##### Solution

Construct the trivial homeomorphism $\varphi:((x_{1},\dots,x_{n-1}),x_{n})\mapsto(x_{1},\dots,x_{n})$. This is clearly bijective. And using the fact that 
$$  X=\prod_{i=1}^{n} X_{i} = \prod_{i=1}^{n} \pi_{i}(X),  $$
we see that for any basis neighbourhood $V_{1}\times \cdots\times V_{n}$ of $(x_{1},\dots,x_{n})$, $$  \varphi ^{-1}[V_{1}\times \cdots \times V_{n}] = (V_{1}\times \dots \times V_{n-1})\times V_{n},  $$
is open, and $\varphi$ is continuous and similarly so is $\varphi ^{-1}$.

---

### Problem 5

One of the implications of [[Product topology#^f69f0a|Theorem 19.6]] holds for box topologies. Which one?

##### Solution

The forward direction, clear from the proof.

---

### Problem 6

Let $(\mathbf{x}_{n})$ be a sequence in the product space $\prod_{\alpha}X_{\alpha}$ with the product topology. Show that $(\mathbf{x}_{n})$ converges to $\mathbf{x}$ if and only if for every $\alpha\in\Lambda$, $(\pi_{\alpha}(\mathbf{x}_{n}))$ converges to $\pi_{\alpha}(\mathbf{x})$.
Is this true if the product topology is replaced with the box topology?

##### Solution

We assume the following definition of convergence:
> *The sequence $(x_{n})$ converges to $x$ in $X$ if and only if each neighbourhood $U$ of $x$ contains some tail of the sequence.*

($\quad\Longrightarrow\quad$) Given convergent $(\mathbf{x}_{n})\to \mathbf{x}$, consider any neighbourhood $U_{\alpha}$ of $\pi_{\alpha}(\mathbf{x})$. Since $\pi_{\alpha}^{-1}(U_{\alpha})$ is a neighbourhood of $\mathbf{x}$, it contains a tail of $(\mathbf{x}_{n})$. And therefore $U_{\alpha}$ contains a tail of $(\pi_{\alpha}(\mathbf{x}_{n}))$, and therefore $(\pi_{\alpha}(\mathbf{x}_{n}))$ converges to $\pi_{\alpha}(\mathbf{x})$.
($\quad\Longleftarrow\quad$) Suppose all of the projected sequences converge to the respective projections of the same point $\mathbf{x}$. And any neighbourhood $V$ of $\mathbf{x}$ contains a basis element $\displaystyle \bigcap_{i=1}^{N}\pi_{\alpha_{i}}^{-1}(U_{\alpha_{i}})$. Since each $\pi_{\alpha_{i}}^{-1}(U_{\alpha_{i}})$ is a neighbourhood of $\mathbf{x}$, and contains a tail of $(\mathbf{x}_{n})$, the finite intersection also contains some tail of the sequence and so does $V$, and therefore $(\mathbf{x}_{n})\to \mathbf{x}$. 

---

### Problem 7

