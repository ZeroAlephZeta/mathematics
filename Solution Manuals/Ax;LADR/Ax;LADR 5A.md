### Problem 1

Suppose $T\in \mathcal{L}(V)$ and $U$ is a subspace of $V$

1. Prove that if $U\subseteq \operatorname {null}T$ ,then $U$ is invariant under $T$.
2. Prove that if range $T\subseteq U$ ,then $U$ is invariant under $T$

##### Solution

1. If $U\subseteq \mathrm{ker}(T)$ then $T(U)=\left\{ 0 \right\}\subseteq U$, hence $U$ is invariant under $T$.
2. If $\mathrm{im}(T)\subseteq U$, then  $T(U)\subseteq \mathrm{im}(T)\subseteq U$, so $U$ is invariant under $T$.

---

### Problem 2

Suppose that $T\in \mathcal{L}(V)$ and $V_{1},\ldots ,V_{m}$ are subspaces of $V$ invariant under $T$ Prove that $V_{1} + \dots +V_{m}$ is invariant under $T$

##### Solution

Consider any vector $v=v_{1}+\dots +v_{m}\in V_{1}+\dots+V_{m}$. Since $Tv_{i}\in V_{i}$, we see that $$  Tv = Tv_{1}+\dots +Tv_{m} \in V_{1}+\dots +V_{m}.  $$
Therefore $V_{1}+\dots+V_{m}$ is also invariant under $T$.

---

### Problem 3

Suppose $T\in \mathcal{L}(V)$. Prove that the intersection of every collection of subspaces of $V$ invariant under $T$ is invariant under $T$

##### Solution

Let $\left\{ U_{i} : i\in I \right\}$ be a collection of subspaces of $V$ such that $T(U_{i})\subseteq U_{i}$ for all $i\in I$. Then We see that since $\bigcap U_{i}\subseteq U_{j}$ for all $j\in I$, $T\left( \bigcap U_{i} \right)\subseteq U_{j}$ for all $j\in I$. Therefore by properties of the intersection, we see that $T\left( \bigcap U_{i} \right)\subseteq \bigcap U_{i}$, hence $\bigcap U_{i}$ is invariant under $T$.

---

### Problem 4

Prove or give a counterexample: If $V$ is finite dimensional and $U$ is a subspace of $V$ that is invariant under every operator on $V$, then $U = \{0\}$ or $U = V$

##### Solution

Clearly, $U=\left\{ 0 \right\}$ and $U=V$ are invariant under every operator. Suppose for the sake of contradiction that there is some other subspace $U$ with this property. Choose a basis $\left\{ v_{1},\dots,v_{k} \right\}$ of $U$. Extend it to a basis $\left\{ v_{1},\dots,v_{n} \right\}$ of $V$. Here $k\in \mathbb{N}$ and $k<n\in \mathbb{N}$. Define the operator $T\in \mathcal{L}(V)$ such that $T(v_{1})=v_{n}$ and $Tv_{i}=0$ for all $i\in \left\{ 2,\dots,n \right\}$. Then clearly $U$ is not invariant under $T$ since $Tv_{1}\not\in U$ with $v_{1}\in U$. ($\rightarrow\leftarrow$)

---

### Problem 5

Suppose $T\in \mathcal{L}(\mathbb{R}^{2})$ is defined by $T(x,y) = (- 3y,x)$. Find the eigenvalues of $T$

##### Solution

We are are required to find $\lambda\in \mathbb{R}$ such that there is $(x,y)\in \mathbb{R}^{2}\setminus \left\{ 0 \right\}$ such that $(-3y,x)=(\lambda x,\lambda y)$, i.e. $-3y=\lambda x=\lambda^{2}y$, which does not have any solution. 

---

### Problem 6

Define $T\in \mathcal{L}(\mathbb{F}^{2})$ by $T(w,z) = (z,w)$. Find all eigenvalues and eigenvectors of $T$.

##### Solution

We need to find $\lambda\in \mathbb{F}$ such that there are $(w,z)\in \mathbb{F}^{2}\setminus \left\{ (0,0) \right\}$ such that $$  T(w,z) = (z,w) = (\lambda w,\lambda z) \Longrightarrow w = \lambda z = \lambda^{2}w.  $$
This has solutions $w=0$ or $\lambda\in \left\{ 1,-1 \right\}$. If $w=0$ then $z=0$. For $\lambda=1$ we see that $w=z$ is necessary and sufficient, so $(1,1)$ and any vector $(w,w)$ is an eigenvector with eigenvalue $1$. For $\lambda=-1$, $w=-z$ is necessary and sufficient, so $(-1,1)$ and any vector $(-z,z)$ is an eigenvector with eigenvalue $-1$.

---

### Problem 7

Define $T\in \mathcal{L}(\mathbb{F}^{3})$ by $T(z_{1},z_{2},z_{3}) = (2z_{2},0,5z_{3})$. Find all eigenvalues and eigenvectors of $T$.

##### Solution

We are to find $\lambda\in \mathbb{F}$ such that there is $(z_{1},z_{2},z_{3})\in \mathbb{F}^{3}\setminus \left\{ (0,0,0) \right\}$ $(2z_{2},0,5z_{3})=(\lambda z_{1},\lambda z_{2},\lambda z_{3})$, so $\lambda z_{2}=0$, $\lambda z_{1}=2z_{2}$, and $\lambda z_{3}=5z_{3}$. If $\lambda =0$, then $z_{2}=z_{3}=0$ is necessary and sufficient, so $(1,0,0)$ is an eigenvector with eigenvalue $0$.
Otherwise if $\lambda\ne 0$, then $z_{1}=z_{2}=0$, so since $z_{3}\ne 0$, necessarily $\lambda=5$, so $(0,0,1)$ is an eigenvector with eigenvalue $5$.

---

### Problem 8

Suppose $P\in \mathcal{L}(V)$ is such that $P^{2} = P$ . Prove that if $\lambda$ is an eigenvalue of $P$ then $\lambda = 0$ or $\lambda = 1$ .

##### Solution

Suppose $\lambda$ is an eigenvalue of $P$, and let $0\ne v\in V$ be a corresponding eigenvector. Then we see that $P^{2}v=\lambda^{2}v=\lambda v$. So $\lambda\in \left\{ 0,1 \right\}$.

---

### Problem 9

Define $T\colon \mathcal{P}(\mathbb{R})\to \mathcal{P}(\mathbb{R})$ by $Tp = p^{\prime}$ . Find all eigenvalues and eigenvectors of $T$ .

##### Solution

The only eigenvalue of $T$ is $0$ and the corresponding eigenvector is $1$ and its multiples, i.e. the constant polynomials. This is because for any $p\in \mathcal{P}(\mathbb{R})$ with positive degree, $Tp=p'$ has a lower degree, hence cannot be a multiple of $p$.

---

### Problem 10

Define $T\in \mathcal{L}(\mathcal{P}_4(\mathbb{R}))$ by $(Tp)(x) = xp^{\prime}(x)$ for all $x\in \mathbf{R}$ . Find all eigenvalues and eigenvectors of $T$.

##### Solution

One eigenvalue is $0$, with the eigenvectors being the constant polynomials.
The other eigenvalues are $1$, $2$, $3$, and $4$, with the corresponding eigenvectors being spanned by $x$, $x^{2}$, $x^{3}$, and $x^{4}$ respectively.

---

### Problem 11

Suppose $V$ is finite dimensional, $T\in \mathcal{L}(V)$, and $\alpha \in \mathbb{F}$ . Prove that there exists $\delta >0$ such that $T - \lambda I$ is invertible for all $\lambda \in \mathbb{F}$ such that $0< |\alpha - \lambda |< \delta$ .

##### Solution

Assuming $\mathbb{F}\in \left\{ \mathbb{R},\mathbb{C} \right\}$, since $V$ is finite dimensional and $T$ has only finitely many eigenvalues, for any $\alpha\in \mathbb{F}$, the value $\delta\coloneqq\min\left\{ \lvert \alpha-\beta \rvert : T-\beta I \text{ is singular and } \alpha\ne \beta \right\}$ is positive. Hence for all $\lambda\in \mathbb{F}$ such that $0<\lvert \alpha-\lambda \rvert<\delta$, since $\lambda$ is not an eigenvalue of $T$, necessarily $T-\lambda I$ is invertible.

---

### Problem 12

Suppose $V = U\oplus W$ , where $U$ and $W$ are nonzero subspaces of $V$ . Define $P\in \mathcal{L}(V)$ by $P(u + w) = u$ for each $u\in U$ and each $w\in W$ . Find all eigenvalues and eigenvectors of $P$ .

##### Solution

Clearly $P$ is a projection operator, and $P^{2}=P$, so the only eigenvalue of $P$ are $0$ and $1$. Also, $0$ is an eigenvalue with eigenvectors being nonzero vectors in $W$, and $1$ is also an eigenvalue with eigenvectors in $U$ (such vectors exist since $W\ne \left\{ 0 \right\}$).

---

### Problem 13

Suppose $T\in \mathcal{L}(V)$ . Suppose $S\in \mathcal{L}(V)$ is invertible.

1. Prove that $T$ and $S^{-1}TS$ have the same eigenvalues.
2. What is the relationship between the eigenvectors of $T$ and the eigenvectors of $S^{-1}TS$ ?

##### Solution

1. Let $\lambda\in \mathbb{F}$ be an eigenvalue of $T$, i.e. $T-\lambda I$ is not invertible. Then $S^{-1}(T-\lambda I)S$, i.e. $S^{-1}TS-\lambda I$ is also not invertible. So $\lambda$ is also an eigenvalue of $S^{-1}TS$. Also, if $\lambda\in \mathbb{F}$ is an eigenvalue of $S^{-1}TS$, then it is also an eigenvalue of $S(S^{-1}TS)S^{-1}=T$. Therefore $T$ and $S^{-1}TS$ have the same eigenvalues.
2. For any eigenvector $v$ of $T$, $S^{-1}v$ is an eigenvector of $S^{-1}TS$.

---

### Problem 14

Give an example of an operator on $\mathbb{R}^4$ that has no (real) eigenvalues.

##### Solution

An operator on $\mathbb{R}^{4}$ with no real eigenvalue is given by the following matrix in the standard basis: $$  R\coloneqq \begin{bmatrix}  0 & -1 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & -1\\ 0 & 0 & 1 & 0  \end{bmatrix} . $$
This $R$ has no real eigenvalue, because if there was some eigenvector $v=(w,x,y,z)\ne 0$ of $R$ with eigenvalue $\lambda\in \mathbb{R}$, then $$  (-x,w,-z,y) = (\lambda w,\lambda x,\lambda y,\lambda z).  $$
Therefore $w=\lambda x=-\lambda^{2}w$ and $y=\lambda z=-\lambda^{2}y$, so $(1+\lambda^{2})y=(1+\lambda^{2})w=0$, which is not possible unless $w=y=0$, hence $v=0$.

---

### Problem 15

Suppose $V$ is finite dimensional, $T\in \mathcal{L}(V)$, and $\lambda \in \mathbb{F}$ . Show that $\lambda$ is an eigenvalue of $T$ if and only if $\lambda$ is an eigenvalue of the dual operator $T^{\prime}\in \mathcal{L}(V^{\prime})$.

##### Solution

Given finite dimensional $V$, an operator $T\in \mathcal{L}(V)$, and an eigenvalue $\lambda$ of $T$, suppose a corresponding eigenvector is $T$, i.e. $Tv=\lambda v$. 
If there is $w\in V$ such that $Tw = v$, 

---

### Problem 16

Suppose $v_{1},\ldots ,v_{n}$ is a basis of $V$ and $T\in \mathcal{L}(V)$ . Prove that if $\lambda$ is an eigenvalue of $T$ , then

$$|\lambda |\leq n\max \{|\mathcal{M}(T)_{j,k}|:1\leq j,k\leq n\} ,$$

##### Solution

---

### Problem 17

Suppose $\mathbb{F} = \mathbb{R}$ , $T\in \mathcal{L}(V)$ , and $\lambda \in \mathbb{R}$. Prove that $\lambda$ is an eigenvalue of $T$ if and only if $\lambda$ is an eigenvalue of the complexification $T_{\mathbb{C}}$.

##### Solution

---

### Problem 18

Suppose $\mathbf{F} = \mathbf{R}$ , $T\in \mathcal{L}(V)$ , and $\lambda \in \mathbf{C}$ . Prove that $\lambda$ is an eigenvalue of the complexification $T_{\mathbf{C}}$ if and only if $\overline{\lambda}$ is an eigenvalue of $T_{\mathbf{C}}$ .

##### Solution

---

### Problem 19

Show that the forward shift operator $T\in \mathcal{L}(\mathbf{F}^{\infty})$ defined by

$$T(z_{1},z_{2},\dots) = (0,z_{1},z_{2},\dots)$$

has no eigenvalues.

##### Solution

---

### Problem 20

Define the backward shift operator $S\in \mathcal{L}(\mathbf{F}^{\infty})$ by

$$S(z_{1},z_{2},z_{3},\dots) = (z_{2},z_{3},\dots).$$
1. Show that every element of $\mathbf{F}$ is an eigenvalue of $S$.
2. Find all eigenvectors of $S$ .

##### Solution

---

### Problem 21

Suppose $T \in \mathcal{L}(V)$ is invertible.

(a) Suppose $\lambda \in \mathbf{F}$ with $\lambda \neq 0$ . Prove that $\lambda$ is an eigenvalue of $T$ if and only if $\frac{1}{\lambda}$ is an eigenvalue of $T^{-1}$ .
(b) Prove that $T$ and $T^{-1}$ have the same eigenvectors.

##### Solution

---

### Problem 22

Suppose $T \in \mathcal{L}(V)$ and there exist nonzero vectors $u$ and $w$ in $V$ such that

$$T u = 3w\quad \mathrm{and}\quad T w = 3u.$$

Prove that 3 or $- 3$ is an eigenvalue of $T$ .

##### Solution

---

### Problem 23

Suppose $V$ is finite- dimensional and $S, T \in \mathcal{L}(V)$ . Prove that $ST$ and $TS$ have the same eigenvalues.

##### Solution

---

### Problem 24

Suppose $A$ is an $n$ - by- $n$ matrix with entries in $\mathbf{F}$ . Define $T \in \mathcal{L}(\mathbf{F}^n)$ by $Tx = Ax$ , where elements of $\mathbf{F}^n$ are thought of as $n$ - by- 1 column vectors.

(a) Suppose the sum of the entries in each row of $A$ equals 1. Prove that 1 is an eigenvalue of $T$ .
(b) Suppose the sum of the entries in each column of $A$ equals 1. Prove that 1 is an eigenvalue of $T$ .

##### Solution

---

### Problem 25

Suppose $T \in \mathcal{L}(V)$ and $u, w$ are eigenvectors of $T$ such that $u + w$ is also an eigenvector of $T$ . Prove that $u$ and $w$ are eigenvectors of $T$ corresponding to the same eigenvalue.

##### Solution

---

### Problem 26

Suppose $T \in \mathcal{L}(V)$ is such that every nonzero vector in $V$ is an eigenvector of $T$ . Prove that $T$ is a scalar multiple of the identity operator.

##### Solution

---

### Problem 27

Suppose that $V$ is finite- dimensional and $k \in \{1, \ldots , \dim V - 1\}$ . Suppose $T \in \mathcal{L}(V)$ is such that every subspace of $V$ of dimension $k$ is invariant under $T$ . Prove that $T$ is a scalar multiple of the identity operator.

##### Solution

---

### Problem 28

Suppose $V$ is finite- dimensional and $T \in \mathcal{L}(V)$ . Prove that $T$ has at most $1 + \dim$ range $T$ distinct eigenvalues.

##### Solution

---

### Problem 29

Suppose $T \in \mathcal{L}(\mathbf{R}^3)$ and $- 4, 5$ , and $\sqrt{7}$ are eigenvalues of $T$ . Prove that there exists $x \in \mathbf{R}^3$ such that $Tx - 9x = (- 4, 5, \sqrt{7})$ .

##### Solution

---

### Problem 30

Suppose $T \in \mathcal{L}(V)$ and $(T - 2I)(T - 3I)(T - 4I) = 0$ . Suppose $\lambda$ is an eigenvalue of $T$ . Prove that $\lambda = 2$ or $\lambda = 3$ or $\lambda = 4$ .

##### Solution

---

### Problem 31

Give an example of $T \in \mathcal{L}(\mathbf{R}^2)$ such that $T^4 = - I$ .

##### Solution

---

### Problem 32

Suppose $T \in \mathcal{L}(V)$ has no eigenvalues and $T^4 = I$ . Prove that $T^2 = - I$ .

##### Solution

---

### Problem 33

Suppose $T \in \mathcal{L}(V)$ and $m$ is a positive integer.

(a) Prove that $T$ is injective if and only if $T^m$ is injective.
(b) Prove that $T$ is surjective if and only if $T^m$ is surjective.

##### Solution

---

### Problem 34

Suppose $V$ is finite- dimensional and $v_{1},\ldots ,v_{m}\in V$ . Prove that the list $v_{1},\ldots ,v_{m}$ is linearly independent if and only if there exists $T\in \mathcal {L}(V)$ such that $v_{1},\ldots ,v_{m}$ are eigenvectors of $T$ corresponding to distinct eigenvalues.

##### Solution

---

### Problem 35

Suppose that $\lambda_{1},\ldots ,\lambda_{n}$ is a list of distinct real numbers. Prove that the list $e^{\lambda_{1}x},\ldots ,e^{\lambda_{n}x}$ is linearly independent in the vector space of real- valued functions on $\mathbf{R}$ .

##### Solution

---

### Problem 36

Suppose that $\lambda_{1},\ldots ,\lambda_{n}$ is a list of distinct positive numbers. Prove that the list $\cos (\lambda_{1}x),\ldots ,\cos (\lambda_{n}x)$ is linearly independent in the vector space of real- valued functions on $\mathbf{R}$ .

##### Solution

---

### Problem 37

Suppose $V$ is finite- dimensional and $T\in \mathcal {L}(V)$ . Define $\mathcal {A}\in \mathcal {L}(\mathcal {L}(V))$ by

$$\mathcal {A}(S) = TS$$

for each $S\in \mathcal {L}(V)$ . Prove that the set of eigenvalues of $T$ equals the set of eigenvalues of $\mathcal {A}$ .

##### Solution

---

### Problem 38

Suppose $V$ is finite- dimensional, $T\in \mathcal {L}(V)$ , and $U$ is a subspace of $V$ invariant under $T$ . The quotient operator $T/U\in \mathcal {L}(V/U)$ is defined by

$$(T / U)(v + U) = Tv + U$$

for each $v\in V$

(a) Show that the definition of $T / U$ makes sense (which requires using the condition that $U$ is invariant under $T$ ) and show that $T / U$ is an operator on $V / U$ . (b) Show that each eigenvalue of $T / U$ is an eigenvalue of $T$ .

##### Solution

---

### Problem 39

Suppose $V$ is finite- dimensional and $T\in \mathcal {L}(V)$ . Prove that $T$ has an eigenvalue if and only if there exists a subspace of $V$ of dimension $\dim V - 1$ that is invariant under $T$ .

##### Solution

---

### Problem 40

Suppose $S,T\in \mathcal {L}(V)$ and $S$ is invertible. Suppose $p\in \mathcal {P}(\mathbf {F})$ is a polynomial. Prove that

$$p(STS^{-1}) = Sp(T)S^{-1}.$$

##### Solution

---

### Problem 41

Suppose $T\in \mathcal {L}(V)$ and $U$ is a subspace of $V$ invariant under $T$ . Prove that $U$ is invariant under $p(T)$ for every polynomial $p\in \mathcal {P}(\mathbf {F})$ .

##### Solution

---

### Problem 42

Define $T\in \mathcal {L}(\mathbf {F}^{n})$ by $T(x_{1},x_{2},x_{3},\ldots ,x_{n}) = (x_{1},2x_{2},3x_{3},\ldots ,nx_{n})$ .

(a) Find all eigenvalues and eigenvectors of $T$ .
(b) Find all subspaces of $\mathbf{F}^{n}$ that are invariant under $T$ .

##### Solution

---

### Problem 43

Suppose that $V$ is finite- dimensional, $\dim V > 1$ , and $T\in \mathcal {L}(V)$ . Prove that $\{p(T):p\in \mathcal {P}(\mathbf {F})\} \neq \mathcal {L}(V)$ .

##### Solution

---