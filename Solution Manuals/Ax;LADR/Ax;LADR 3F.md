### Problem 1

Explain why each linear functional is surjective or is the zero map.

##### Solution



---

### Problem 2

Give three distinct examples of linear functionals on $\mathbb{R}^{[0,1]}$

##### Solution

---

### Problem 3

Suppose $V$ is finite- dimensional and $v\in V$ with $v\neq 0$ . Prove that there exists $\phi \in V^{\prime}$ such that $\phi (v) = 1$

##### Solution

---

### Problem 4

Suppose $V$ is finite- dimensional and $U$ is a subspace of $V$ such that $U\neq V$ Prove that there exists $\phi \in V^{\prime}$ such that $\phi (u) = 0$ for every $u\in U$ but $\phi \neq 0$

##### Solution

---

### Problem 5

Suppose $T\in \mathcal{L}(V,W)$ and $w_{1},\ldots ,w_{m}$ is a basis of range $T$ . Hence for each $v\in V$ , there exist unique numbers $\phi_{1}(v),\ldots ,\phi_{m}(v)$ such that

$$Tv = \phi_{1}(v)w_{1} + \dots +\phi_{m}(v)w_{m},$$

thus defining functions $\phi_{1},\ldots ,\phi_{m}$ from $V$ to $\mathbf{F}$ .Show that each of the functions $\phi_{1},\ldots ,\phi_{m}$ is a linear functional on $V$

##### Solution

---

### Problem 6

Suppose $\phi ,\beta \in V^{\prime}$ . Prove that null $\phi \subseteq$ null $\beta$ if and only if there exists $c\in \mathbf{F}$ such that $\beta = c\phi$

##### Solution

---

### Problem 7

Suppose that $V_{1},\ldots ,V_{m}$ are vector spaces. Prove that $(V_{1}\times \dots \times V_{m})^{\prime}$ and $V_{1}^{\prime}\times \dots \times V_{m}^{\prime}$ are isomorphic vector spaces.

##### Solution

---

### Problem 8

Suppose $v_{1},\ldots ,v_{n}$ is a basis of $V$ and $\phi_{1},\ldots ,\phi_{n}$ is the dual basis of $V^{\prime}$ . Define $\Gamma :V\to \mathbf{F}^{n}$ and $\Lambda :\mathbf{F}^{n}\to V$ by

$$\Gamma (v) = (\phi_{1}(v),\ldots ,\phi_{n}(v))\quad \mathrm{and}\quad \Lambda (a_{1},\ldots ,a_{n}) = a_{1}v_{1} + \dots +a_{n}v_{n}.$$

Explain why $\Gamma$ and $\Lambda$ are inverses of each other.

##### Solution

---

### Problem 9

Suppose $m$ is a positive integer. Show that the dual basis of the basis $1,x,\ldots ,x^{m}$ of $\mathcal{P}_{m}(\mathbf{R})$ is $\phi_{0},\phi_{1},\ldots ,\phi_{m}$ , where

$$\phi_{k}(p) = \frac{p^{(k)}(0)}{k!}.$$

##### Solution

---

### Problem 10

Suppose $m$ is a positive integer.

(a) Show that $1,x - 5,\ldots ,(x - 5)^{m}$ is a basis of $\mathcal{P}_{m}(\mathbf{R})$ (b) What is the dual basis of the basis in (a)?

##### Solution

---

### Problem 11

Suppose $v_{1},\ldots ,v_{n}$ is a basis of $V$ and $\phi_{1},\ldots ,\phi_{n}$ is the corresponding dual basis of $V^{\prime}$ . Suppose $\psi \in V^{\prime}$ . Prove that

$$\psi = \psi (v_{1})\phi_{1} + \dots +\psi (v_{n})\phi_{n}.$$

##### Solution

---

### Problem 12

Suppose $S,T\in \mathcal{L}(V,W)$ .

(a) Prove that $(S + T)^{\prime} = S^{\prime} + T^{\prime}$ (b) Prove that $(\lambda T)^{\prime} = \lambda T^{\prime}$ for all $\lambda \in \mathbf{F}$ .

##### Solution

---

### Problem 13

Show that the dual map of the identity operator on $V$ is the identity operator on $V^{\prime}$ .

##### Solution

---

### Problem 14

Define $T\colon \mathbf{R}^{3}\to \mathbf{R}^{2}$ by

$$T(x,y,z) = (4x + 5y + 6z,7x + 8y + 9z).$$

Suppose $\phi_{1},\phi_{2}$ denotes the dual basis of the standard basis of $\mathbf{R}^{2}$ and $\psi_{1},\psi_{2},\psi_{3}$ denotes the dual basis of the standard basis of $\mathbf{R}^{3}$ .

(a) Describe the linear functionals $T^{\prime}(\phi_{1})$ and $T^{\prime}(\phi_{2})$ .
(b) Write $T^{\prime}(\phi_{1})$ and $T^{\prime}(\phi_{2})$ as linear combinations of $\psi_{1},\psi_{2},\psi_{3}$ .

##### Solution

---

### Problem 15

Define $T\colon \mathcal{P}(\mathbf{R})\to \mathcal{P}(\mathbf{R})$ by

$$(T p)(x) = x^{2}p(x) + p^{\prime \prime}(x)$$

for each $x\in \mathbf{R}$ .

(a) Suppose $\phi \in \mathcal{P}(\mathbf{R})^{\prime}$ is defined by $\phi (p) = p^{\prime}(4)$ . Describe the linear functional $T^{\prime}(\phi)$ on $\mathcal{P}(\mathbf{R})$ .

(b) Suppose $\phi \in \mathcal{P}(\mathbf{R})^{\prime}$ is defined by $\phi (p) = \int_{0}^{1}p$ . Evaluate $(T^{\prime}(\phi))(x^{3})$ .

##### Solution

---

### Problem 16

Suppose $W$ is finite- dimensional and $T\in \mathcal{L}(V,W)$ . Prove that

$$T^{\prime} = 0\iff T = 0.$$

##### Solution

---

### Problem 17

Suppose $V$ and $W$ are finite- dimensional and $T\in \mathcal{L}(V,W)$ . Prove that $T$ is invertible if and only if $T^{\prime}\in \mathcal{L}(W^{\prime},V^{\prime})$ is invertible.

##### Solution

---

### Problem 18

Suppose $V$ and $W$ are finite- dimensional. Prove that the map that takes $T\in \mathcal{L}(V,W)$ to $T^{\prime}\in \mathcal{L}(W^{\prime},V^{\prime})$ is an isomorphism of $\mathcal{L}(V,W)$ onto $\mathcal{L}(W^{\prime},V^{\prime})$ .

##### Solution

---

### Problem 19

Suppose $U\subseteq V$ . Explain why

$$U^{0} = \{\phi \in V^{\prime}:U\subseteq \mathrm{null}\phi \} .$$

##### Solution

---

### Problem 20

Suppose $V$ is finite- dimensional and $U$ is a subspace of $V$ . Show that

$$U = \{v\in V:\phi (v) = 0\mathrm{~for~every~}\phi \in U^{0}\} .$$

##### Solution

---

### Problem 21

Suppose $V$ is finite- dimensional and $U$ and $W$ are subspaces of $V$ .

(a) Prove that $W^{0}\subseteq U^{0}$ if and only if $U\subseteq W$ .
(b) Prove that $W^{0} = U^{0}$ if and only if $U = W$ .

##### Solution

---

### Problem 22

Suppose $V$ is finite- dimensional and $U$ and $W$ are subspaces of $V$ . (a) Show that $(U + W)^0 = U^0 \cap W^0$ . (b) Show that $(U \cap W)^0 = U^0 + W^0$ .

##### Solution

---

### Problem 23

Suppose $V$ is finite- dimensional and $\phi_{1},\ldots ,\phi_{m}\in V^{\prime}$ . Prove that the following three sets are equal to each other.

(a) $\operatorname {span}(\phi_1,\ldots ,\phi_m)$ (b) $\left(\operatorname {null}\phi_1\right)\cap \dots \cap \left(\operatorname {null}\phi_m\right)^0$ (c) $\{\phi \in V^{\prime}:(\operatorname {null}\phi_1)\cap \dots \cap (\operatorname {null}\phi_m)\subseteq \operatorname {null}\phi \}$

##### Solution

---

### Problem 24

Suppose $V$ is finite- dimensional and $v_{1},\ldots ,v_{m}\in V$ . Define a linear map $\Gamma :V^{\prime}\to \mathbf{F}^{m}$ by $\Gamma (\phi) = (\phi (v_{1}),\ldots ,\phi (v_{m}))$ .

(a) Prove that $v_{1},\ldots ,v_{m}$ spans $V$ if and only if $\Gamma$ is injective.
(b) Prove that $v_{1},\ldots ,v_{m}$ is linearly independent if and only if $\Gamma$ is surjective.

##### Solution

---

### Problem 25

Suppose $V$ is finite- dimensional and $\phi_{1},\ldots ,\phi_{m}\in V^{\prime}$ . Define a linear map $\Gamma :V\to \mathbf{F}^{m}$ by $\Gamma (v) = (\phi_{1}(v),\ldots ,\phi_{m}(v))$ .

(a) Prove that $\phi_{1},\ldots ,\phi_{m}$ spans $V^{\prime}$ if and only if $\Gamma$ is injective.
(b) Prove that $\phi_{1},\ldots ,\phi_{m}$ is linearly independent if and only if $\Gamma$ is surjective.

##### Solution

---

### Problem 26

Suppose $V$ is finite- dimensional and $\Omega$ is a subspace of $V^{\prime}$ . Prove that

$$\Omega = \{v\in V:\phi (v) = 0\mathrm{~for~every~}\phi \in \Omega \}^{0}.$$

##### Solution

---

### Problem 27

Suppose $T\in \mathcal{L}(\mathcal{P}_5(\mathbf{R}))$ and null $T^{\prime} = \operatorname {span}(\phi)$ , where $\phi$ is the linear functional on $\mathcal{P}_5(\mathbf{R})$ defined by $\phi (p) = p(8)$ . Prove that

$$\operatorname {range}T = \{p\in \mathcal{P}_5(\mathbf{R}):p(8) = 0\} .$$

##### Solution

---

### Problem 28

Suppose $V$ is finite- dimensional and $\phi_{1},\ldots ,\phi_{m}$ is a linearly independent list in $V^{\prime}$ . Prove that

$$\dim (\operatorname {null}\phi_1)\cap \dots \cap (\operatorname {null}\phi_m)) = (\dim V) - m.$$

##### Solution

---

### Problem 29

Suppose $V$ and $W$ are finite- dimensional and $T\in \mathcal{L}(V,W)$ .

(a) Prove that if $\phi \in W^{\prime}$ and null $T^{\prime} = \operatorname {span}(\phi)$ , then range $T = \operatorname {null}\phi$ .
(b) Prove that if $\psi \in V^{\prime}$ and range $T^{\prime} = \operatorname {span}(\psi)$ , then null $T = \operatorname {null}\psi$ .

##### Solution

---

### Problem 30

Suppose $V$ is finite- dimensional and $\phi_{1},\ldots ,\phi_{n}$ is a basis of $V^{\prime}$ . Show that there exists a basis of $V$ whose dual basis is $\phi_{1},\ldots ,\phi_{n}$ .

##### Solution

---

### Problem 31

Suppose $U$ is a subspace of $V$ . Let $i:U\to V$ be the inclusion map defined by $i(u) = u$ . Thus $i^{\prime}\in \mathcal{L}(V^{\prime},U^{\prime})$ .

(a) Show that null $i^{\prime} = U^{0}$ .
(b) Prove that if $V$ is finite-dimensional, then range $i^{\prime} = U^{\prime}$ .
(c) Prove that if $V$ is finite-dimensional, then $\tilde{i}^{\prime}$ is an isomorphism from $V^{\prime} / U^{0}$ onto $U^{\prime}$ .

##### Solution

---

### Problem 32

The double dual space of $V$ , denoted by $V''$ , is defined to be the dual space of $V'$ . In other words, $V'' = (V')'$ . Define $\Lambda : V \to V''$ by

$$(\Lambda v)(\phi) = \phi (v)$$

for each $v \in V$ and each $\phi \in V'$ .

(a) Show that $\Lambda$ is a linear map from $V$ to $V''$ .
(b) Show that if $T \in \mathcal{L}(V)$ , then $T'' \circ \Lambda = \Lambda \circ T$ , where $T'' = (T')'$ .
(c) Show that if $V$ is finite-dimensional, then $\Lambda$ is an isomorphism from $V$ onto $V''$ .

##### Solution

---

### Problem 33

Suppose $U$ is a subspace of $V$ . Let $\pi : V \to V / U$ be the usual quotient map. Thus $\pi ' \in \mathcal{L}((V / U)', V')$ .

(a) Show that $\pi '$ is injective.
(b) Show that range $\pi ' = U^0$ .
(c) Conclude that $\pi '$ is an isomorphism from $(V / U)'$ onto $U^0$ .

##### Solution

---