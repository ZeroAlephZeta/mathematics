### Problem 1

Suppose $T \in \mathcal{L}(V,W)$ . Show that with respect to each choice of bases of $V$ and $W$ , the matrix of $T$ has at least dim range $T$ nonzero entries.

##### Solution

---

### Problem 2

Suppose $T \in \mathcal{L}(V,W)$ , where $V$ and $W$ are finite- dimensional and nonzero. Prove that dim range $T = 1$ if and only if there exist a basis of $V$ and a basis of $W$ such that with respect to these bases, all entries of $\mathcal{M}(T)$ equal 1.

##### Solution

---

### Problem 3

Suppose $v_{1},\ldots ,v_{n}$ is a basis of $V$ and $w_{1},\ldots ,w_{m}$ is a basis of $W$

(a) Show that if $S,T\in \mathcal{L}(V,W)$ ,then $\mathcal{M}(S + T) = \mathcal{M}(S) + \mathcal{M}(T)$ (b) Show that if $\lambda \in \mathbf{F}$ and $T\in \mathcal{L}(V,W)$ ,then $\mathcal{M}(\lambda T) = \lambda \mathcal{M}(T)$

##### Solution

---

### Problem 4

Suppose that $D\in \mathcal{L}(\mathcal{P}_3(\mathbf{R}),\mathcal{P}_2(\mathbf{R}))$ is the differentiation map defined by $Dp = p^{\prime}$ . Find a basis of $\mathcal{P}_3(\mathbf{R})$ and a basis of $\mathcal{P}_2(\mathbf{R})$ such that the matrix of $D$ with respect to these bases is

equation[[437, 619, 602, 675]]

##### Solution

---

### Problem 5

Suppose $V$ and $W$ are finite- dimensional and $T \in \mathcal{L}(V,W)$ . Prove that there exist a basis of $V$ and a basis of $W$ such that with respect to these bases, all entries of $\mathcal{M}(T)$ are 0 except that the entries in row $k$ , column $k$ , equal 1 if $1 \leq k \leq \dim$ range $T$ .

##### Solution

---

### Problem 6

Suppose $v_{1},\ldots ,v_{m}$ is a basis of $V$ and $W$ is finite- dimensional. Suppose $T\in \mathcal{L}(V,W)$ . Prove that there exists a basis $v_{1},\ldots ,v_{n}$ of $W$ such that all entries in the first column of $\mathcal{M}(T)$ [with respect to the bases $v_{1},\ldots ,v_{m}$ and $w_{1},\ldots ,w_{n}]$ are 0 except for possibly a 1 in the first row, first column.

##### Solution

---

### Problem 7

Suppose $w_{1},\ldots ,w_{n}$ is a basis of $W$ and $V$ is finite- dimensional. Suppose $T\in \mathcal{L}(V,W)$ . Prove that there exists a basis $v_{1},\ldots ,v_{m}$ of $V$ such that all entries in the first row of $\mathcal{M}(T)$ [with respect to the bases $v_{1},\ldots ,v_{m}$ and $w_{1},\ldots ,w_{n}]$ are 0 except for possibly a 1 in the first row, first column.

##### Solution

---

### Problem 8

Suppose $A$ is an $m$ - by- $n$ matrix and $B$ is an $n$ - by- $p$ matrix. Prove that

\[(AB)_{j,} = A_{j,}B\]

for each $1\leq j\leq m$ . In other words, show that row $j$ of $AB$ equals (row $j$ of $A$ times $B$ .

##### Solution

---

### Problem 9

Suppose $a = \left( \begin{array}{llll}a_{1} & \dots & a_{n} \end{array} \right)$ is a 1- by- $n$ matrix and $B$ is an $n$ - by- $p$ matrix. Prove that

\[aB = a_{1}B_{1},\dots +a_{n}B_{n},\cdot\]

In other words, show that $aB$ is a linear combination of the rows of $B$ , with the scalars that multiply the rows coming from $a$ .

##### Solution

---

### Problem 10

Give an example of 2- by- 2 matrices $A$ and $B$ such that $AB\neq BA$ .

##### Solution

---

### Problem 11

Prove that the distributive property holds for matrix addition and matrix multiplication. In other words, suppose $A,B,C,D,E$ , and $F$ are matrices whose sizes are such that $A(B + C)$ and $(D + E)F$ make sense. Explain why $AB + AC$ and $DF + EF$ both make sense and prove that

\[A(B + C) = AB + AC\quad \mathrm{and}\quad (D + E)F = DF + EF.\]

##### Solution

---

### Problem 12

Prove that matrix multiplication is associative. In other words, suppose $A,B$ and $C$ are matrices whose sizes are such that $(AB)C$ makes sense. Explain why $A(BC)$ makes sense and prove that

\[(AB)C = A(BC).\]

##### Solution

---

### Problem 13

Suppose $A$ is an $n$ - by- $n$ matrix and $1\leq j,k\leq n$ . Show that the entry in row $j$ , column $k$ , of $A^{3}$ (which is defined to mean $AAA$ ) is

\[\sum_{p = 1}^{n}\sum_{r = 1}^{n}A_{j,p}A_{p,r}A_{r,k}.\]

##### Solution

---

### Problem 14

Suppose $m$ and $n$ are positive integers. Prove that the function $A\mapsto A^{i}$ is a linear map from $\mathbf{F}^{m,n}$ to $\mathbf{F}^{n,m}$ .

##### Solution

---

### Problem 15

Prove that if $A$ is an $m$ - by- $n$ matrix and $C$ is an $n$ - by- $p$ matrix, then

\[(AC)^{\mathrm{t}} = C^{\mathrm{t}}A^{\mathrm{t}}.\]

##### Solution

---

### Problem 16

Suppose $A$ is an $m$ - by- $n$ matrix with $A\neq 0$ . Prove that the rank of $A$ is 1 if and only if there exist $(c_{1},\ldots ,c_{m})\in \mathbf{F}^{m}$ and $(d_{1},\ldots ,d_{n})\in \mathbf{F}^{n}$ such that $A_{j,k} = c_{j}d_{k}$ for every $j = 1,\ldots ,m$ and every $k = 1,\ldots ,n$

##### Solution

---

### Problem 17

Suppose $T\in \mathcal{L}(V)$ , and $u_{1},\ldots ,u_{n}$ and $v_{1},\ldots ,v_{n}$ are bases of $V$ . Prove that the following are equivalent.

(a) $T$ is injective.
(b) The columns of $\mathcal{M}(T)$ are linearly independent in $\mathbf{F}^{n,1}$ (c) The columns of $\mathcal{M}(T)$ span $\mathbf{F}^{n,1}$ (d) The rows of $\mathcal{M}(T)$ span $\mathbf{F}^{1,n}$ (e) The rows of $\mathcal{M}(T)$ are linearly independent in $\mathbf{F}^{1,n}$

##### Solution

---