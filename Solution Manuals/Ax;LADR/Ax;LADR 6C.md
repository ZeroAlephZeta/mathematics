### Problem 1

Suppose $v_{1},\ldots ,v_{m}\in V.$ Prove that

$$\{v_{1},\ldots ,v_{m}\}^{\perp} = (\operatorname {span}(v_{1},\ldots ,v_{m}))^{\perp}.$$

##### Solution

---

### Problem 2

Suppose $U$ is a subspace of $V$ with basis $u_{1},\ldots ,u_{m}$ and

$$u_{1},\ldots ,u_{m},v_{1},\ldots ,v_{n}$$

is a basis of $V.$ Prove that if the Gram- Schmidt procedure is applied to the basis of $V$ above, producing a list $e_{1},\ldots ,e_{m},f_{1},\ldots ,f_{n},$ then $e_{1},\ldots ,e_{m}$ is an orthonormal basis of $U$ and $f_{1},\ldots ,f_{n}$ is an orthonormal basis of $U^{\perp}$

##### Solution

---

### Problem 3

Suppose $U$ is the subspace of $\mathbf{R}^{4}$ defined by

$$U = \operatorname {span}((1,2,3, - 4),(- 5,4,3,2)).$$

Find an orthonormal basis of $U$ and an orthonormal basis of $U^{\perp}$

##### Solution

---

### Problem 4

Suppose $e_{1},\ldots ,e_{n}$ is a list of vectors in $V$ with $\| e_{k}\| = 1$ for each $k = 1,\ldots ,n$ and

$$\| v\|^{2} = |\langle v,e_{1}\rangle |^{2} + \dots +|\langle v,e_{n}\rangle |^{2}$$

for all $v\in V.$ Prove that $e_{1},\ldots ,e_{n}$ is an orthonormal basis of $V.$

##### Solution

---

### Problem 5

Suppose that $V$ is finite- dimensional and $U$ is a subspace of $V.$ Show that $P_{U^{\perp}} = I - P_{U},$ where $I$ is the identity operator on $V.$

##### Solution

---

### Problem 6

Suppose $V$ is finite- dimensional and $T\in \mathcal{L}(V,W)$ .Show that

$$T = TP_{(\mathrm{null}T)^{\perp}} = P_{\mathrm{range}}T.$$

##### Solution

---

### Problem 7

Suppose that $X$ and $Y$ are finite- dimensional subspaces of $V.$ Prove that $P_{X}P_{Y} = 0$ if and only if $\langle x,y\rangle = 0$ for all $x\in X$ and all $y\in Y.$

##### Solution

---

### Problem 8

Suppose $U$ is a finite- dimensional subspace of $V$ and $v\in V.$ Define a linear functional $\phi :U\to \mathbf{F}$ by

$$\phi (u) = \langle u,v\rangle$$

for all $u\in U.$ By the Riesz representation theorem (6.42) as applied to the inner product space $U,$ there exists a unique vector $w\in U$ such that

$$\phi (u) = \langle u,w\rangle$$

for all $u\in U.$ Show that $w = P_{U}v$

##### Solution

---

### Problem 9

Suppose $V$ is finite- dimensional. Suppose $P\in \mathcal{L}(V)$ is such that $P^{2} = P$ and every vector in null $P$ is orthogonal to every vector in range $P.$ Prove that there exists a subspace $U$ of $V$ such that $P = P_{U}$

##### Solution

---

### Problem 10

Suppose $V$ is finite- dimensional and $P \in \mathcal{L}(V)$ is such that $P^2 = P$ and

$$\| Pv\| \leq \| v\|$$

for every $v \in V$ . Prove that there exists a subspace $U$ of $V$ such that $P = P_{U}$ .

##### Solution

---

### Problem 11

Suppose $T \in \mathcal{L}(V)$ and $U$ is a finite- dimensional subspace of $V$ . Prove that

$$U\mathrm{~is~invariant~under~}T\iff P_{U}TP_{U} = TP_{U}.$$

##### Solution

---

### Problem 12

Suppose $V$ is finite- dimensional, $T \in \mathcal{L}(V)$ , and $U$ is a subspace of $V$ . Prove that

$$U\mathrm{~and~}U^{\perp}\mathrm{~are~both~invariant~under~}T\iff P_{U}T = TP_{U}.$$

##### Solution

---

### Problem 13

Suppose $\mathbf{F} = \mathbf{R}$ and $V$ is finite- dimensional. For each $v \in V$ , let $\phi_v$ denote the linear functional on $V$ defined by

$$\phi_v(u) = \langle u,v\rangle$$

for all $u \in V$ .

(a) Show that $v \mapsto \phi_v$ is an injective linear map from $V$ to $V'$ .
(b) Use (a) and a dimension-counting argument to show that $v \mapsto \phi_v$ is an isomorphism from $V$ onto $V'$ .

##### Solution

---

### Problem 14

Suppose that $e_1, \ldots , e_n$ is an orthonormal basis of $V$ . Explain why the dual basis (see 3.112) of $e_1, \ldots , e_n$ is $e_1, \ldots , e_n$ under the identification of $V'$ with $V$ provided by the Riesz representation theorem (6.58).

##### Solution

---

### Problem 15

In $\mathbf{R}^4$ , let

$$U = \operatorname {span}((1,1,0,0),(1,1,1,2)).$$

Find $u \in U$ such that $\| u - (1,2,3,4)\|$ is as small as possible.

##### Solution

---

### Problem 16

Suppose $C[- 1,1]$ is the vector space of continuous real- valued functions on the interval $[- 1,1]$ with inner product given by

$$\langle f,g\rangle = \int_{-1}^{1}f g$$

for all $f,g\in C[- 1,1]$ . Let $U$ be the subspace of $C[- 1,1]$ defined by

$$U = \{f\in C[- 1,1]:f(0) = 0\} .$$

(a) Show that $U^{\perp} = \{0\}$ .

(b) Show that 6.49 and 6.52 do not hold without the finite-dimensional hypothesis.

##### Solution

---

### Problem 17

Find $p\in \mathcal{P}_3(\mathbf{R})$ such that $p(0) = 0$ $p^{\prime}(0) = 0$ , and $\int_{0}^{1}|2 + 3x - p(x)|^{2}dx$ is as small as possible.

##### Solution

---

### Problem 18

Find $p\in \mathcal{P}_5(\mathbf{R})$ that makes $\int_{-\pi}^{\pi}|\sin x - p(x)|^{2}dx$ as small as possible.

##### Solution

---

### Problem 19

Suppose $V$ is finite- dimensional and $P\in \mathcal{L}(V)$ is an orthogonal projection of $V$ onto some subspace of $V$ . Prove that $P^{\dagger} = P$ .

##### Solution

---

### Problem 20

Suppose $V$ is finite- dimensional and $T\in \mathcal{L}(V,W)$ . Show that

$$\mathrm{null}T^{\dagger} = (\mathrm{range}T)^{\perp}\quad \mathrm{and}\quad \mathrm{range}T^{\dagger} = (\mathrm{null}T)^{\perp}.$$

##### Solution

---

### Problem 21

Suppose $T\in \mathcal{L}(\mathbf{F}^3,\mathbf{F}^2)$ is defined by

$$T(a,b,c) = (a + b + c,2b + 3c).$$

(a) For $(x,y)\in \mathbf{F}^2$ find a formula for $T^{\dagger}(x,y)$

(b) Verify that the equation $TT^{\dagger} = P_{\mathrm{range}T}$ from 6.69(b) holds with the formula for $T^{\dagger}$ obtained in (a).

(c) Verify that the equation $T^{\dagger}T = P_{(\mathrm{null}T)^{\perp}}$ from 6.69(c) holds with the formula for $T^{\dagger}$ obtained in (a).

##### Solution

---

### Problem 22

Suppose $V$ is finite- dimensional and $T\in \mathcal{L}(V,W)$ . Prove that

$$TT^{\dagger}T = T\quad \mathrm{and}\quad T^{\dagger}TT^{\dagger} = T^{\dagger}.$$

##### Solution

---

### Problem 23

Suppose $V$ and $W$ are finite- dimensional and $T\in \mathcal{L}(V,W)$ . Prove that

$$(T^{\dagger})^{\dagger} = T.$$

##### Solution

---