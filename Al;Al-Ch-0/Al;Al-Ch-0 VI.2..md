---
aliases:
  - Section 2
---
### Problem 1

Prove that the subset of $\mathcal{M}_{2}(R)$ consisting of matrices of the form
$$ \begin{pmatrix}1&a\\ 0&1\end{pmatrix} $$
is a group under matrix multiplication and is isomorphic to $(R, +)$.

##### Solution

---

### Problem 2

Prove that matrix multiplication is associative.

##### Solution

---

### Problem 3

Prove that both $\mathcal{M}_{n}(R)$ and $Hom_{R}(R^{n},R^{n})$ are $R$-algebras in a natural way and the bijection $Hom_{R}(R^{n},R^{n})\cong\mathcal{M}_{n}(R)$ is an isomorphism of $R$-algebras. In particular, if the matrix $M$ corresponds to the homomorphism $\varphi:R^{n}\rightarrow R^{n}$, then $M$ is invertible in $\mathcal{M}_{n}(R)$ if and only if $\varphi$ is an isomorphism.

##### Solution

---

### Problem 4

Prove that the correspondence introduced in Lemma 2.1 gives an isomorphism of $R$-modules $\mathcal{M}_{m,n}(R)\cong Hom_{R}(R^{n},R^{m})$.

##### Solution

---

### Problem 5

Give a formal argument proving that two matrices $P,Q\in\mathcal{M}_{m,n}(R)$ are equivalent if $Q$ may be obtained from $P$ by a sequence of elementary operations.

##### Solution

---

### Problem 6

A matrix with entries in a field is in row echelon form if
• its nonzero rows are all above the zero rows and
• the leftmost nonzero entry of each row is 1, and it is strictly to the right of the leftmost nonzero entry of the row above it.
The matrix is further in reduced row echelon form if
• the leftmost nonzero entry of each row is the only nonzero entry in its column.
The leftmost nonzero entries in a matrix in row echelon form are called pivots. Prove that any matrix with entries in a field can be brought into reduced echelon form by a sequence of elementary operations on rows.

##### Solution

---

### Problem 7

Let $M$ be a matrix with entries in a field and in reduced row echelon form. Prove that if a row vector $r$ is a linear combination $\sum a_{i}r_{i}$ of the nonzero rows of $M$, then $a_{i}$ equals the component of $r$ at the position corresponding to the pivot on the $i$-th row of $M$. Deduce that the nonzero rows of $M$ are linearly independent.

##### Solution

---

### Problem 8

Two matrices $M, N$ are row-equivalent if $M=PN$ for an invertible matrix $P$. Prove that this is indeed an equivalence relation, and that two matrices with entries in a field are row-equivalent if and only if one may be obtained from the other by a sequence of elementary operations on rows.

##### Solution

---

### Problem 9

Let $k$ be a field, and consider row-equivalence on the set of $m\times n$ matrices $\mathcal{M}_{m,n}(k)$. Prove that each equivalence class contains exactly one matrix in reduced row echelon form. (Hint: To prove uniqueness, argue by contradiction. Let $M, N$ be different row-equivalent reduced row echelon matrices; assume that they have the minimum number of columns with this property. If the leftmost column at which $M$ and $N$ differ is the $k$-th column, use the minimality to prove that $M, N$ may be assumed to be of the form
$$ \begin{pmatrix}I_{k-1}&*\\ 0&*\end{pmatrix} \quad \text{or} \quad \begin{pmatrix}I_{k-1}&*\\ 0&*\end{pmatrix} $$
Use Exercise 2.7 to obtain a contradiction.)

##### Solution

---

### Problem 10

The row space of a matrix $M$ is the span of its rows; the column space of $M$ is the span of its columns. Prove that row-equivalent matrices have the same row space and isomorphic column spaces.

##### Solution

---

### Problem 11

Let $k$ be a field and $M\in\mathcal{M}_{m,n}(k)$. Prove that the dimension of the space spanned by the rows of $M$ equals the number of nonzero rows in the reduced echelon form of $M$.

##### Solution

---

### Problem 12

Let $k$ be a field, and consider row-equivalence on $\mathcal{M}_{m,n}(k)$. By Exercise 2.10, row-equivalent matrices have the same row space. Prove that, conversely, there is exactly one row-equivalence class in $\mathcal{M}_{m,n}(k)$ for each subspace of $k^{n}$ of dimension $\le m$.

##### Solution

---

### Problem 13

The set of subspaces of given dimension in a fixed vector space is called a Grassmannian. In Exercise 2.12 you have constructed a bijection between the Grassmannian of $r$-dimensional subspaces of $k^{n}$ and the set of reduced row echelon matrices with $n$ columns and $r$ nonzero rows. For $r=1$, the Grassmannian is called the projective space. For a vector space $V$, the corresponding projective space $\mathbb{P}V$ is the set of 'lines' (1-dimensional subspaces) in $V$. For $V=k^{n}$, $\mathbb{P}V$ may be denoted $\mathbb{P}_{k}^{n-1}$, and the field $k$ may be omitted if it is clear from the context. Show that $\mathbb{P}_{k}^{n-1}$ may be written as a union $k^{n-1}\cup k^{n-2}\cup \dots \cup k^{1}\cup k^{0}$, and describe each of these subsets 'geometrically'. Thus, $\mathbb{P}^{n-1}$ is the union of $n$ cells, the largest one having dimension $n-1$. Similarly, all Grassmannians may be written as unions of cells. These are called Schubert cells. Prove that the Grassmannian of $(n-1)$-dimensional subspaces of $k^{n}$ admits a cell decomposition entirely analogous to that of $\mathbb{P}_{k}^{n-1}$.

##### Solution

---

### Problem 14

Show that the Grassmannian $Gr_{k}(2,4)$ of 2-dimensional subspaces of $k^{4}$ is the union of 6 Schubert cells: $k^{4}\cup k^{3}\cup k^{2}\cup k^{2}\cup k^{1}\cup k^{0}$.

##### Solution

---

### Problem 15

Prove that a square matrix with entries in a field is invertible if and only if it is equivalent to the identity, if and only if it is row-equivalent to the identity, if and only if its reduced echelon form is the identity.

##### Solution

---

### Problem 16

Prove that over a field, every $m\times n$ matrix is equivalent to a matrix of the form
$$ \begin{pmatrix}I_{r}&0\\ 0&0\end{pmatrix} $$
(where $r\le min(m,n)$ and $0$ stands for null matrices of appropriate sizes).

##### Solution

---

### Problem 17

Let $R$ be a Euclidean domain, and let $P\in\mathcal{M}_{m,n}(R)$. Prove $P$ is equivalent to its Smith normal form, i.e. a matrix of the form
$$ \begin{pmatrix}d_{1}& \dots &0 &0 \\ \vdots & \ddots & \vdots & \vdots \\ 0 & \dots & d_{r} & 0 \\ 0 & \dots & 0 & 0\end{pmatrix} $$
with $d_{1} | \dots | d_{r}$.

##### Solution

---

### Problem 18

Suppose $\alpha:\mathbb{Z}^{3}\rightarrow\mathbb{Z}^{2}$ is represented by the matrix
$$ \begin{pmatrix}-6&12&18\\ -15&36&54\end{pmatrix} $$
with respect to the standard bases. Find bases of $\mathbb{Z}^{3}, \mathbb{Z}^{2}$ with respect to which $\alpha$ is given by a matrix in Smith normal form.

##### Solution

---

### Problem 19

Prove that every finite abelian group is a direct sum of cyclic groups.

##### Solution

---