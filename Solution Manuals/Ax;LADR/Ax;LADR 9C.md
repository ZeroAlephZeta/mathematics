### Problem 1

Prove or give a counterexample: $S, T \in \mathcal{L}(V) \Rightarrow \det (S + T) = \det S + \det T.$

##### Solution

---

### Problem 2

Suppose the first column of a square matrix $A$ consists of all zeros except possibly the first entry $A_{1,1}$ . Let $B$ be the matrix obtained from $A$ by deleting the first row and the first column of $A$ . Show that $\det A = A_{1,1} \det B$ .

##### Solution

---

### Problem 3

Suppose $T \in \mathcal{L}(V)$ is nilpotent. Prove that $\det (I + T) = 1$ .

##### Solution

---

### Problem 4

Suppose $S \in \mathcal{L}(V)$ . Prove that $S$ is unitary if and only if $|\det S| = \| S \| = 1$ .

##### Solution

---

### Problem 5

Suppose $A$ is a block upper- triangular matrix

equation[[416, 336, 625, 391]]

where each $A_{k}$ along the diagonal is a square matrix. Prove that

$$\operatorname *{det}A = (\operatorname *{det}A_1)\dots (\operatorname *{det}A_m).$$

##### Solution

---

### Problem 6

Suppose $A = \left( \begin{array}{llll}v_1 & \dots & v_n \end{array} \right)$ is an $n$ - by- $n$ matrix, with $v_{k}$ denoting the $k^{\mathrm{th}}$ column of $A$ . Show that if $(m_{1},\ldots ,m_{n})\in \mathrm{perm}n$ , then

$$\operatorname *{det}\left(\begin{array}{llll}v_{m_{1}}& \dots & v_{m_{n}}\end{array}\right) = (\operatorname {sign}(m_{1},\dots ,m_{n}))\operatorname *{det}A.$$

##### Solution

---

### Problem 7

Suppose $T \in \mathcal{L}(V)$ is invertible. Let $p$ denote the characteristic polynomial of $T$ and let $q$ denote the characteristic polynomial of $T^{- 1}$ . Prove that

$$q(z) = \frac{1}{p(0)} z^{\dim V} p\left(\frac{1}{z}\right)$$

for all nonzero $z \in \mathbf{F}$ .

##### Solution

---

### Problem 8

Suppose $T \in \mathcal{L}(V)$ is an operator with no eigenvalues (which implies that $\mathbf{F} = \mathbf{R}$ ). Prove that $\operatorname *{det} T > 0$ .

##### Solution

---

### Problem 9

Suppose that $V$ is a real vector space of even dimension, $T \in \mathcal{L}(V)$ , and $\operatorname *{det} T < 0$ . Prove that $T$ has at least two distinct eigenvalues.

##### Solution

---

### Problem 10

Suppose $V$ is a real vector space of odd dimension and $T \in \mathcal{L}(V)$ . Without using the minimal polynomial, prove that $T$ has an eigenvalue.

##### Solution

---

### Problem 11

Prove or give a counterexample: If $\mathbf{F} = \mathbf{R}$ , $T \in \mathcal{L}(V)$ , and $\operatorname *{det} T > 0$ , then $T$ has a square root.

##### Solution

---

### Problem 12

Suppose $S, T \in \mathcal{L}(V)$ and $S$ is invertible. Define $p: \mathbf{F} \to \mathbf{F}$ by

$$p(z) = \operatorname *{det}(zS - T).$$

Prove that $p$ is a polynomial of degree $\dim V$ and that the coefficient of $z^{\dim V}$ in this polynomial is det $S$ .

##### Solution

---

### Problem 13

Suppose $\mathbf{F} = \mathbf{C}, T \in \mathcal{L}(V)$ , and $n = \dim V > 2$ . Let $\lambda_1, \ldots , \lambda_n$ denote the eigenvalues of $T$ , with each eigenvalue included as many times as its multiplicity.

(a) Find a formula for the coefficient of $z^{n - 2}$ in the characteristic polynomial of $T$ in terms of $\lambda_1, \ldots , \lambda_n$ .
(b) Find a formula for the coefficient of $z$ in the characteristic polynomial of $T$ in terms of $\lambda_1, \ldots , \lambda_n$ .

##### Solution

---

### Problem 14

Suppose $V$ is an inner product space and $T$ is a positive operator on $V$ . Prove that

$$\operatorname *{det}\sqrt{T} = \sqrt{\operatorname *{det}T}.$$

##### Solution

---

### Problem 15

Suppose $V$ is an inner product space and $T \in \mathcal{L}(V)$ . Use the polar decomposition to give a proof that

$$\left|\operatorname *{det}T\right| = \sqrt{\operatorname *{det}(T^{*}T)}$$

that is different from the proof given earlier (see 9.60).

##### Solution

---

### Problem 16

Suppose $T \in \mathcal{L}(V)$ . Define $g: \mathbf{F} \to \mathbf{F}$ by $g(x) = \operatorname *{det}(I + xT)$ . Show that $g'(0) = \operatorname {tr}T$ .

##### Solution

---

### Problem 17

Suppose $a, b, c$ are positive numbers. Find the volume of the ellipsoid

equation[[362, 649, 676, 689]]

by finding a set $\Omega \subseteq \mathbf{R}^3$ whose volume you know and an operator $T$ on $\mathbf{R}^3$ such that $T(\Omega)$ equals the ellipsoid above.

##### Solution

---

### Problem 18

Suppose that $A$ is an invertible square matrix. Prove that Hadamard's inequality (9.66) is an equality if and only if each column of $A$ is orthogonal to the other columns.

##### Solution

---

### Problem 19

Suppose $V$ is an inner product space, $e_1, \ldots , e_n$ is an orthonormal basis of $V$ , and $T \in \mathcal{L}(V)$ is a positive operator.

(a) Prove that $\operatorname *{det}T\leq \prod_{k = 1}^{n}\langle Te_{k},e_{k}\rangle$ (b) Prove that if $T$ is invertible, then the inequality in (a) is an equality if and only if $e_{k}$ is an eigenvector of $T$ for each $k = 1,\ldots ,n$

##### Solution

---

### Problem 20

Suppose $A$ is an $n$ - by- $n$ matrix, and suppose $c$ is such that $|A_{j,k}| \leq c$ for all $j, k \in \{1, \ldots , n\}$ . Prove that

$$|\det A| \leq c^n n^{n/2}.$$

##### Solution

---

### Problem 21

Suppose $n$ is a positive integer and $\delta : \mathbf{C}^{n,n} \to \mathbf{C}$ is a function such that

$$\delta(AB) = \delta(A) \cdot \delta(B)$$

for all $A, B \in \mathbf{C}^{n,n}$ and $\delta(A)$ equals the product of the diagonal entries of $A$ for each diagonal matrix $A \in \mathbf{C}^{n,n}$ . Prove that

$$\delta(A) = \det A$$

for all $A \in \mathbf{C}^{n,n}$ .

##### Solution

---