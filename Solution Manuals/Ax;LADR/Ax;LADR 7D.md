### Problem 1

Suppose $\dim V \geq 2$ and $S \in \mathcal{L}(V, W)$ . Prove that $S$ is an isometry if and only if $S e_{1}, S e_{2}$ is an orthonormal list in $W$ for every orthonormal list $e_{1}, e_{2}$ of length two in $V$ .

##### Solution

---

### Problem 2

Suppose $T \in \mathcal{L}(V, W)$ and $T \neq 0$ . Prove that $T$ is a scalar multiple of an isometry if and only if $T$ preserves orthogonality.

##### Solution

---

### Problem 3

(a) Show that the product of two unitary operators on $V$ is a unitary operator. (b) Show that the inverse of a unitary operator on $V$ is a unitary operator.

##### Solution

---

### Problem 4

Suppose $\mathbf{F} = \mathbf{C}$ and $A, B \in \mathcal{L}(V)$ are self- adjoint. Show that $A + iB$ is unitary if and only if $AB = BA$ and $A^2 + B^2 = I$ .

##### Solution

---

### Problem 5

Suppose $S \in \mathcal{L}(V)$ . Prove that the following are equivalent.

(a) $S$ is a self-adjoint unitary operator.
(b) $S = 2P - I$ for some orthogonal projection $P$ on $V$ (c) There exists a subspace $U$ of $V$ such that $S u = u$ for every $u \in U$ and $S w = -w$ for every $w \in U^{\perp}$ .

##### Solution

---

### Problem 6

Suppose $T_{1}, T_{2}$ are both normal operators on $\mathbf{F}^{3}$ with 2, 5, 7 as eigenvalues. Prove that there exists a unitary operator $S \in \mathcal{L}(\mathbf{F}^{3})$ such that $T_{1} = S^{*}T_{2}S$ .

##### Solution

---

### Problem 7

Give an example of two self- adjoint operators $T_{1}, T_{2} \in \mathcal{L}(\mathbf{F}^{4})$ such that the eigenvalues of both operators are 2, 5, 7 but there does not exist a unitary operator $S \in \mathcal{L}(\mathbf{F}^{4})$ such that $T_{1} = S^{*}T_{2}S$ . Be sure to explain why there is no unitary operator with the required property.

##### Solution

---

### Problem 8

Prove or give a counterexample: If $S \in \mathcal{L}(V)$ and there exists an orthonormal basis $e_{1}, \ldots , e_{n}$ of $V$ such that $\| S e_{k} \| = 1$ for each $e_{k}$ , then $S$ is a unitary operator.

##### Solution

---

### Problem 9

Suppose $\mathbf{F} = \mathbf{C}$ and $T \in \mathcal{L}(V)$ . Suppose every eigenvalue of $T$ has absolute value 1 and $\| T v \| \leq \| v \|$ for every $v \in V$ . Prove that $T$ is a unitary operator.

##### Solution

---

### Problem 10

Suppose $\mathbf{F} = \mathbf{C}$ and $T \in \mathcal{L}(V)$ is a self- adjoint operator such that $\| T v \| \leq \| v \|$ for all $v \in V$ .

(a) Show that $I - T^{2}$ is a positive operator.
(b) Show that $T + i\sqrt{I - T^{2}}$ is a unitary operator.

##### Solution

---

### Problem 11

Suppose $S \in \mathcal{L}(V)$ . Prove that $S$ is a unitary operator if and only if

$$\{S v: v \in V \text{ and } \| v \| \leq 1\} = \{v \in V: \| v \| \leq 1\} .$$

##### Solution

---

### Problem 12

Prove or give a counterexample: If $S \in \mathcal{L}(V)$ is invertible and $\| S^{- 1} v \| = \| S v \|$ for every $v \in V$ , then $S$ is unitary.

##### Solution

---

### Problem 13

Explain why the columns of a square matrix of complex numbers form an orthonormal list in $\mathbf{C}^n$ if and only if the rows of the matrix form an orthonormal list in $\mathbf{C}^n$ .

##### Solution

---

### Problem 14

Suppose $v\in V$ with $\| v\| = 1$ and $b\in \mathbf{F}$ . Also suppose $\dim V\geq 2$ . Prove that there exists a unitary operator $S\in \mathcal{L}(V)$ such that $\langle Sv,v\rangle = b$ if and only if $|b|\leq 1$ .

##### Solution

---

### Problem 15

Suppose $T$ is a unitary operator on $V$ such that $T - I$ is invertible.

(a) Prove that $(T + I)(T - I)^{-1}$ is a skew operator (meaning that it equals the negative of its adjoint).

(b) Prove that if $\mathbf{F} = \mathbf{C}$ , then $i(T + I)(T - I)^{-1}$ is a self-adjoint operator.

##### Solution

---

### Problem 16

Suppose $\mathbf{F} = \mathbf{C}$ and $T\in \mathcal{L}(V)$ is self- adjoint. Prove that $(T + iI)(T - iI)^{- 1}$ is a unitary operator and 1 is not an eigenvalue of this operator.

##### Solution

---

### Problem 17

Explain why the characterizations of unitary matrices given by 7.57 hold.

##### Solution

---

### Problem 18

A square matrix $A$ is called symmetric if it equals its transpose. Prove that if $A$ is a symmetric matrix with real entries, then there exists a unitary matrix $Q$ with real entries such that $Q^{*}AQ$ is a diagonal matrix.

##### Solution

---

### Problem 19

Suppose $n$ is a positive integer. For this exercise, we adopt the notation that a typical element $z$ of $\mathbf{C}^n$ is denoted by $z = (z_0,z_1,\ldots ,z_{n - 1})$ . Define linear functionals $\omega_0,\omega_1,\ldots ,\omega_{n - 1}$ on $\mathbf{C}^n$ by

$$\omega_{j}(z_{0},z_{1},\ldots ,z_{n - 1}) = \frac{1}{\sqrt{n}}\sum_{m = 0}^{n - 1}z_{m}e^{-2\pi i jm / n}.$$

The discrete Fourier transform is the operator $\mathcal{F}:\mathbf{C}^n\to \mathbf{C}^n$ defined by

$$\mathcal{F}z = (\omega_0(z),\omega_1(z),\ldots ,\omega_{n - 1}(z)).$$

(a) Show that $\mathcal{F}$ is a unitary operator on $\mathbf{C}^n$ .

(b) Show that if $(z_0,\ldots ,z_{n - 1})\in \mathbf{C}^n$ and $z_{n}$ is defined to equal $z_0$ , then

$$\mathcal{F}^{-1}(z_0,z_1,\ldots ,z_{n - 1}) = \mathcal{F}(z_n,z_{n - 1},\ldots ,z_1).$$

(c) Show that $\mathcal{F}^4 = I$ .

##### Solution

---

### Problem 20

Suppose $A$ is a square matrix with linearly independent columns. Prove that there exist unique matrices $R$ and $Q$ such that $R$ is lower triangular with only positive numbers on its diagonal, $Q$ is unitary, and $A = RQ$ .

##### Solution

---