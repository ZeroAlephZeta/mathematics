### Problem 1

Suppose $e_1, \ldots , e_m$ is a list of vectors in $V$ such that

$$\| a_1 e_1 + \dots + a_m e_m\| ^2 = |a_1|^2 + \dots + |a_m|^2$$

for all $a_1, \ldots , a_m \in \mathbf{F}$ . Show that $e_1, \ldots , e_m$ is an orthonormal list.

##### Solution

---

### Problem 2

(a) Suppose $\theta \in \mathbf{R}$ . Show that both

$$(\cos \theta , \sin \theta), (-\sin \theta , \cos \theta) \quad \text{and} \quad (\cos \theta , \sin \theta), (\sin \theta , -\cos \theta)$$

are orthonormal bases of $\mathbf{R}^2$

(b) Show that each orthonormal basis of $\mathbf{R}^2$ is of the form given by one of the two possibilities in (a).

##### Solution

---

### Problem 3

Suppose $e_1, \ldots , e_m$ is an orthonormal list in $V$ and $v \in V$ . Prove that

$$\| v\| ^2 = |\langle v, e_1 \rangle |^2 + \dots + |\langle v, e_m \rangle |^2 \iff v \in \operatorname {span}(e_1, \ldots , e_m).$$

##### Solution

---

### Problem 4

Suppose $n$ is a positive integer. Prove that

$$\frac{1}{\sqrt{2\pi}}, \frac{\cos x}{\sqrt{\pi}}, \frac{\cos 2x}{\sqrt{\pi}}, \dots , \frac{\cos nx}{\sqrt{\pi}}, \frac{\sin x}{\sqrt{\pi}}, \frac{\sin 2x}{\sqrt{\pi}}, \dots , \frac{\sin nx}{\sqrt{\pi}}$$

is an orthonormal list of vectors in $\mathbb{C}[-\pi , \pi ]$ , the vector space of continuous real- valued functions on $[-\pi , \pi ]$ with inner product

$$\langle f, g\rangle = \int_{-\pi}^{\pi} f g.$$

##### Solution

---

### Problem 5

Suppose $f: [-\pi , \pi ] \to \mathbf{R}$ is continuous. For each nonnegative integer $k$ , define

$$a_k = \frac{1}{\sqrt{\pi}} \int_{-\pi}^{\pi} f(x) \cos (kx) dx \quad \text{and} \quad b_k = \frac{1}{\sqrt{\pi}} \int_{-\pi}^{\pi} f(x) \sin (kx) dx.$$

Prove that

$$\frac{a_0^2}{2} + \sum_{k = 1}^{\infty} (a_k^2 + b_k^2) \leq \int_{-\pi}^{\pi} f^2.$$

##### Solution

---

### Problem 6

Suppose $e_1, \ldots , e_n$ is an orthonormal basis of $V$ .

(a) Prove that if $v_1, \ldots , v_n$ are vectors in $V$ such that

$$\| e_k - v_k\| < \frac{1}{\sqrt{n}}$$

for each $k$ , then $v_1, \ldots , v_n$ is a basis of $V$ .

(b) Show that there exist $v_1, \ldots , v_n \in V$ such that

$$\| e_k - v_k\| \leq \frac{1}{\sqrt{n}}$$

for each $k$ , but $v_1, \ldots , v_n$ is not linearly independent.

##### Solution

---

### Problem 7

Suppose $T \in \mathcal{L}(\mathbf{R}^3)$ has an upper- triangular matrix with respect to the basis $(1, 0, 0)$ , $(1, 1, 1)$ , $(1, 1, 2)$ . Find an orthonormal basis of $\mathbf{R}^3$ with respect to which $T$ has an upper- triangular matrix.

##### Solution

---

### Problem 8

Make $\mathcal{P}_2(\mathbf{R})$ into an inner product space by defining $\langle p, q \rangle = \int_0^1 pq$ for all $p, q \in \mathcal{P}_2(\mathbf{R})$ .

(a) Apply the Gram-Schmidt procedure to the basis $1, x, x^2$ to produce an orthonormal basis of $\mathcal{P}_2(\mathbf{R})$ .

(b) The differentiation operator (the operator that takes $p$ to $p'$ ) on $\mathcal{P}_2(\mathbf{R})$ has an upper-triangular matrix with respect to the basis $1, x, x^2$ , which is not an orthonormal basis. Find the matrix of the differentiation operator on $\mathcal{P}_2(\mathbf{R})$ with respect to the orthonormal basis produced in (a) and verify that this matrix is upper triangular, as expected from the proof of 6.37.

##### Solution

---

### Problem 9

Suppose $e_1, \ldots , e_m$ is the result of applying the Gram- Schmidt procedure to a linearly independent list $v_1, \ldots , v_m$ in $V$ . Prove that $\langle v_k, e_k \rangle > 0$ for each $k = 1, \ldots , m$ .

##### Solution

---

### Problem 10

Suppose $v_1, \ldots , v_m$ is a linearly independent list in $V$ . Explain why the orthonormal list produced by the formulas of the Gram- Schmidt procedure (6.32) is the only orthonormal list $e_1, \ldots , e_m$ in $V$ such that $\langle v_k, e_k \rangle > 0$ and $\operatorname {span}(v_1, \ldots , v_k) = \operatorname {span}(e_1, \ldots , e_k)$ for each $k = 1, \ldots , m$ .

##### Solution

---

### Problem 11

Find a polynomial $q \in \mathcal{P}_2(\mathbf{R})$ such that $p\left(\frac{1}{2}\right) = \int_0^1 pq$ for every $p \in \mathcal{P}_2(\mathbf{R})$ .

##### Solution

---

### Problem 12

Find a polynomial $q \in \mathcal{P}_2(\mathbf{R})$ such that

$$\int_0^1 p(x)\cos (\pi x)dx = \int_0^1 pq$$

for every $p \in \mathcal{P}_2(\mathbf{R})$ .

##### Solution

---

### Problem 13

Show that a list $v_{1},\ldots ,v_{m}$ of vectors in $V$ is linearly dependent if and only if the Gram- Schmidt formula in 6.32 produces $f_{k} = 0$ for some $k\in \{1,\ldots ,m\}$ .

##### Solution

---

### Problem 14

Suppose $V$ is a real inner product space and $v_{1},\ldots ,v_{m}$ is a linearly independent list of vectors in $V$ . Prove that there exist exactly $2^{m}$ orthonormal lists $e_{1},\ldots ,e_{m}$ of vectors in $V$ such that

$$\operatorname {span}(v_{1},\ldots ,v_{k}) = \operatorname {span}(e_{1},\ldots ,e_{k})$$

for all $k\in \{1,\ldots ,m\}$

##### Solution

---

### Problem 15

Suppose $\langle \cdot ,\cdot \rangle_{1}$ and $\langle \cdot ,\cdot \rangle_{2}$ are inner products on $V$ such that $\langle u,v\rangle_{1} = 0$ if and only if $\langle u,v\rangle_{2} = 0$ . Prove that there is a positive number $c$ such that $\langle u,v\rangle_{1} = c\langle u,v\rangle_{2}$ for every $u,v\in V$ .

##### Solution

---

### Problem 16

Suppose $V$ is finite- dimensional. Suppose $\langle \cdot ,\cdot \rangle_{1},\langle \cdot ,\cdot \rangle_{2}$ are inner products on $V$ with corresponding norms $\| \cdot \|_{1}$ and $\| \cdot \|_{2}$ . Prove that there exists a positive number $c$ such that $\| v\|_{1}\leq c\| v\|_{2}$ for every $v\in V$ .

##### Solution

---

### Problem 17

Suppose $\mathbf{F} = \mathbf{C}$ and $V$ is finite- dimensional. Prove that if $T$ is an operator on $V$ such that 1 is the only eigenvalue of $T$ and $\| T v\| \leq \| v\|$ for all $v\in V$ then $T$ is the identity operator.

##### Solution

---

### Problem 18

Suppose $u_{1},\ldots ,u_{m}$ is a linearly independent list in $V$ . Show that there exists $v\in V$ such that $\langle u_{k},v\rangle = 1$ for all $k\in \{1,\ldots ,m\}$ .

##### Solution

---

### Problem 19

Suppose $v_{1},\ldots ,v_{n}$ is a basis of $V$ . Prove that there exists a basis $u_{1},\ldots ,u_{n}$ of $V$ such that

equation[[419, 656, 618, 700]]

##### Solution

---

### Problem 20

Suppose $\mathbf{F} = \mathbf{C}$ $V$ is finite- dimensional, and $\mathcal{E}\subseteq \mathcal{L}(V)$ is such that

$$S T = T S$$

for all $S,T\in \mathcal{E}$ . Prove that there is an orthonormal basis of $V$ with respect to which every element of $\mathcal{E}$ has an upper- triangular matrix.

##### Solution

---

### Problem 21

Suppose $\mathbf{F} = \mathbf{C}$ $V$ is finite- dimensional, $T\in \mathcal{L}(V)$ , and all eigenvalues of $T$ have absolute value less than 1. Let $\epsilon >0$ . Prove that there exists a positive integer $m$ such that $\| T^{m}v\| \leq \epsilon \| v\|$ for every $v\in V$ .

##### Solution

---

### Problem 22

Suppose $C[- 1,1]$ is the vector space of continuous real- valued functions on the interval $[- 1,1]$ with inner product given by

$$\langle f,g\rangle = \int_{-1}^{1}f g$$

for all $f,g\in C[- 1,1]$ . Let $\phi$ be the linear functional on $C[- 1,1]$ defined by $\phi (f) = f(0)$ . Show that there does not exist $g\in C[- 1,1]$ such that

$$\phi (f) = \langle f,g\rangle$$

for every $f\in C[- 1,1]$

##### Solution

---