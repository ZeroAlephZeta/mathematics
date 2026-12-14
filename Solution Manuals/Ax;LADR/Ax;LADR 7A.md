### Problem 1

Suppose $n$ is a positive integer. Define $T \in \mathcal{L}(\mathbf{F}^n)$ by

$$T(z_{1},\dots ,z_{n}) = (0,z_{1},\dots ,z_{n - 1}).$$

Find a formula for $T^{*}(z_{1},\dots ,z_{n})$

##### Solution

---

### Problem 2

Suppose $T \in \mathcal{L}(V, W)$ . Prove that

$$T = 0 \iff T^{*} = 0 \iff T^{*}T = 0 \iff TT^{*} = 0.$$

##### Solution

---

### Problem 3

Suppose $T \in \mathcal{L}(V)$ and $\lambda \in \mathbf{F}$ . Prove that

$$\lambda \mathrm{~is~an~eigenvalue~of~}T \iff \overline{\lambda} \mathrm{~is~an~eigenvalue~of~}T^{*}.$$

##### Solution

---

### Problem 4

Suppose $T \in \mathcal{L}(V)$ and $U$ is a subspace of $V$ . Prove that

$$U\mathrm{~is~invariant~under~}T \iff U^{\perp} \mathrm{~is~invariant~under~}T^{*}.$$

##### Solution

---

### Problem 5

Suppose $T \in \mathcal{L}(V, W)$ . Suppose $e_{1}, \ldots , e_{n}$ is an orthonormal basis of $V$ and $f_{1}, \ldots , f_{m}$ is an orthonormal basis of $W$ . Prove that

$$\| T e_{1}\|^{2} + \dots +\| T e_{n}\|^{2} = \| T^{*}f_{1}\|^{2} + \dots +\| T^{*}f_{m}\|^{2}.$$

##### Solution

---

### Problem 6

Suppose $T \in \mathcal{L}(V, W)$ . Prove that

(a) $T$ is injective $\iff T^{*}$ is surjective;
(b) $T$ is surjective $\iff T^{*}$ is injective.

##### Solution

---

### Problem 7

Prove that if $T \in \mathcal{L}(V, W)$ , then

(a) $\dim \operatorname {null}T^{*} = \dim \operatorname {null}T + \dim W - \dim V$ (b) $\dim \operatorname {range}T^{*} = \dim \operatorname {range}T$

##### Solution

---

### Problem 8

Suppose $A$ is an $m$ - by- $n$ matrix with entries in $\mathbf{F}$ . Use (b) in Exercise 7 to prove that the row rank of $A$ equals the column rank of $A$ .

##### Solution

---

### Problem 9

Prove that the product of two self- adjoint operators on $V$ is self- adjoint if and only if the two operators commute.

##### Solution

---

### Problem 10

Suppose $\mathbf{F} = \mathbf{C}$ and $T \in \mathcal{L}(V)$ . Prove that $T$ is self- adjoint if and only if

$$\langle T v,v\rangle = \langle T^{*}v,v\rangle$$

for all $v \in V$ .

##### Solution

---

### Problem 11

Define an operator $S: \mathbf{F}^2 \to \mathbf{F}^2$ by $S(w, z) = (-z, w)$ .

(a) Find a formula for $S^{*}$ .
(b) Show that $S$ is normal but not self-adjoint.
(c) Find all eigenvalues of $S$ .

##### Solution

---

### Problem 12

An operator $B \in \mathcal{L}(V)$ is called skew if

$$B^{*} = -B.$$

Suppose that $T \in \mathcal{L}(V)$ . Prove that $T$ is normal if and only if there exist commuting operators $A$ and $B$ such that $A$ is self- adjoint, $B$ is a skew operator, and $T = A + B$ .

##### Solution

---

### Problem 13

Suppose $\mathbf{F} = \mathbf{R}$ . Define $\mathcal{A} \in \mathcal{L}(\mathcal{L}(V))$ by $\mathcal{A}T = T^{*}$ for all $T \in \mathcal{L}(V)$ .

(a) Find all eigenvalues of $\mathcal{A}$ .
(b) Find the minimal polynomial of $\mathcal{A}$ .

##### Solution

---

### Problem 14

Define an inner product on $\mathcal{P}_2(\mathbf{R})$ by $\langle p, q \rangle = \int_0^1 p q$ . Define an operator $T \in \mathcal{L}(\mathcal{P}_2(\mathbf{R}))$ by

$$T(ax^2 + bx + c) = bx.$$

(a) Show that with this inner product, the operator $T$ is not self-adjoint.
(b) The matrix of $T$ with respect to the basis $1, x, x^2$ is

equation[[468, 544, 605, 600]]

This matrix equals its conjugate transpose, even though $T$ is not selfadjoint. Explain why this is not a contradiction.

##### Solution

---

### Problem 15

Suppose $T \in \mathcal{L}(V)$ is invertible. Prove that

(a) $T$ is self-adjoint $\iff T^{-1}$ is self-adjoint;
(b) $T$ is normal $\iff T^{-1}$ is normal.

##### Solution

---

### Problem 16

Suppose $\mathbf{F} = \mathbf{R}$ .

(a) Show that the set of self-adjoint operators on $V$ is a subspace of $\mathcal{L}(V)$ .
(b) What is the dimension of the subspace of $\mathcal{L}(V)$ in (a) [in terms of $\dim V$ ]?

##### Solution

---

### Problem 17

Suppose $\mathbf{F} = \mathbf{C}$ . Show that the set of self- adjoint operators on $V$ is not a subspace of $\mathcal{L}(V)$ .

##### Solution

---

### Problem 18

Suppose $\dim V \geq 2$ . Show that the set of normal operators on $V$ is not a subspace of $\mathcal{L}(V)$ .

##### Solution

---

### Problem 19

Suppose $T \in \mathcal{L}(V)$ and $\| T^{*}v \| \le \| Tv \|$ for every $v \in V$ . Prove that $T$ is normal.

##### Solution

---

### Problem 20

Suppose $P \in \mathcal{L}(V)$ is such that $P^{2} = P$ . Prove that the following are equivalent.

(a) $P$ is self-adjoint.
(b) $P$ is normal.
(c) There is a subspace $U$ of $V$ such that $P = P_{U}$ .

##### Solution

---

### Problem 21

Suppose $D: \mathcal{P}_{8}(\mathbf{R}) \to \mathcal{P}_{8}(\mathbf{R})$ is the differentiation operator defined by $Dp = p'$ . Prove that there does not exist an inner product on $\mathcal{P}_{8}(\mathbf{R})$ that makes $D$ a normal operator.

##### Solution

---

### Problem 22

Give an example of an operator $T \in \mathcal{L}(\mathbf{R}^{3})$ such that $T$ is normal but not self- adjoint.

##### Solution

---

### Problem 23

Suppose $T$ is a normal operator on $V$ . Suppose also that $v, w \in V$ satisfy the equations

$$\| v\| = \| w\| = 2,\quad Tv = 3v,\quad Tw = 4w.$$

Show that $\| T(v + w)\| = 10$ .

##### Solution

---

### Problem 24

Suppose $T \in \mathcal{L}(V)$ and

$$a_{0} + a_{1}z + a_{2}z^{2} + \dots +a_{m - 1}z^{m - 1} + z^{m}$$

is the minimal polynomial of $T$ . Prove that the minimal polynomial of $T^{*}$ is

$$\overline{a_{0}} +\overline{a_{1}} z + \overline{a_{2}} z^{2} + \dots +\overline{a_{m - 1}} z^{m - 1} + z^{m}.$$

##### Solution

---

### Problem 25

Suppose $T \in \mathcal{L}(V)$ . Prove that $T$ is diagonalizable if and only if $T^{*}$ is diagonalizable.

##### Solution

---

### Problem 26

Fix $u, x \in V$ . Define $T \in \mathcal{L}(V)$ by $Tv = \langle v, u \rangle x$ for every $v \in V$ .

(a) Prove that if $V$ is a real vector space, then $T$ is self-adjoint if and only if the list $u, x$ is linearly dependent.
(b) Prove that $T$ is normal if and only if the list $u, x$ is linearly dependent.

##### Solution

---

### Problem 27

Suppose $T \in \mathcal{L}(V)$ is normal. Prove that

$$\mathrm{null} T^{k} = \mathrm{null} T\quad \mathrm{and}\quad \mathrm{range} T^{k} = \mathrm{range} T$$

for every positive integer $k$ .

##### Solution

---

### Problem 28

Suppose $T \in \mathcal{L}(V)$ is normal. Prove that if $\lambda \in \mathbf{F}$ , then the minimal polynomial of $T$ is not a polynomial multiple of $(x - \lambda)^{2}$ .

##### Solution

---

### Problem 29

Prove or give a counterexample: If $T \in \mathcal{L}(V)$ and there is an orthonormal basis $e_1, \ldots , e_n$ of $V$ such that $\| Te_k\| = \| T^* e_k\|$ for each $k = 1, \ldots , n$ , then $T$ is normal.

##### Solution

---

### Problem 30

Suppose that $T \in \mathcal{L}(\mathbf{F}^3)$ is normal and $T(1,1,1) = (2,2,2)$ . Suppose $(z_1, z_2, z_3) \in \text{null} T$ . Prove that $z_1 + z_2 + z_3 = 0$ .

##### Solution

---

### Problem 31

Fix a positive integer $n$ . In the inner product space of continuous real- valued functions on $[-\pi , \pi ]$ with inner product $\langle f, g \rangle = \int_{-\pi}^{\pi} f g$ , let

$$V = \operatorname {span}(1,\cos x,\cos 2x,\ldots ,\cos nx,\sin x,\sin 2x,\ldots ,\sin nx).$$

(a) Define $D \in \mathcal{L}(V)$ by $Df = f'$ . Show that $D^* = -D$ . Conclude that $D$ is normal but not self-adjoint.
(b) Define $T \in \mathcal{L}(V)$ by $Tf = f''$ . Show that $T$ is self-adjoint.

##### Solution

---

### Problem 32

Suppose $T: V \to W$ is a linear map. Show that under the standard identification of $V$ with $V'$ (see 6.58) and the corresponding identification of $W$ with $W'$ , the adjoint map $T^*: W \to V$ corresponds to the dual map $T' : W' \to V'$ . More precisely, show that

$$T^{\prime}(\phi_{w}) = \phi_{T^{*}w}$$

for all $w \in W$ , where $\phi_{w}$ and $\phi_{T^{*}w}$ are defined as in 6.58.

##### Solution

---