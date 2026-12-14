### Problem 1

Suppose $b, c \in \mathbb{R}$. Define $T: \mathbb{R}^3 \to \mathbb{R}^2$ by
$$T(x, y, z) = (2x - 4y + 3z + b, 6x + cxyz).$$
Show that $T$ is linear if and only if $b = c = 0$.

##### Solution

($\quad\Longrightarrow\quad$) If either of $b\ne 0$ and $c\ne 0$ holds, then both additivity and homogeneity fail, directly by definition.
($\quad\Longrightarrow\quad$) If $b=c=0$, then $$  \begin{align}
T(x_{1}+x_{2},y_{1}+y_{2},z_{1}+z_{2}) (2(x_{1}+x_{2})-4(y_{1}+y_{2})+3(z_{1}+z_{2}),6(x_{1}+x_{2})) \\
 = (2x_{1}-4y_{1}+3z_{1},6x_{1})+(2x_{2}-4y_{2}+3z_{2},6x_{2}) = T(x_{1},y_{1},z_{1})+T(x_{2},y_{2},z_{2}).
\end{align}  $$
And $T(\lambda x,\lambda y,\lambda z)=(2\lambda x-4\lambda y+3\lambda z,6\lambda x)=\lambda(2x - 4y + 3z, 6x)=\lambda T(x,y,z)$.

---

### Problem 2

Suppose $b, c \in \mathbb{R}$. Define $T: \mathcal{P}(\mathbb{R}) \to \mathbb{R}^2$ by
$$Tp = (3p(4) + 5p'(6) + bp(1)p(2), \int_{-1}^2 x^3 p(x) dx + c \sin p(0)).$$
Show that $T$ is linear if and only if $b = c = 0$.

##### Solution



---

### Problem 3

Suppose that $T \in \mathcal{L}(\mathbb{F}^n, \mathbb{F}^m)$. Show that there exist scalars $A_{j,k} \in \mathbb{F}$ for $j = 1, \ldots, m$ and $k = 1, \ldots, n$ such that
$$T(x_1, \ldots, x_n) = (A_{1,1}x_1 + \cdots + A_{1,n}x_n, \ldots, A_{m,1}x_1 + \cdots + A_{m,n}x_n)$$
for every $(x_1, \ldots, x_n) \in \mathbb{F}^n$.
This exercise shows that the linear map $T$ has the form promised in the second to last item of Example 3.3.

##### Solution

---

### Problem 4

Suppose $T \in \mathcal{L}(V, W)$ and $v_1, \ldots, v_m$ is a list of vectors in $V$ such that $Tv_1, \ldots, Tv_m$ is a linearly independent list in $W$. Prove that $v_1, \ldots, v_m$ is linearly independent.

##### Solution

---

### Problem 5

Prove that $\mathcal{L}(V, W)$ is a vector space, as was asserted in 3.6.

##### Solution

---

### Problem 6

Prove that multiplication of linear maps has the associative, identity, and distributive properties asserted in 3.8.

##### Solution

---

### Problem 7

Show that every linear map from a one-dimensional vector space to itself is multiplication by some scalar. More precisely, prove that if $\dim V = 1$ and $T \in \mathcal{L}(V)$, then there exists $\lambda \in \mathbb{F}$ such that $Tv = \lambda v$ for all $v \in V$.

##### Solution

---

### Problem 8

Give an example of a function $\varphi: \mathbb{R}^2 \to \mathbb{R}$ such that
$$\varphi(av) = a\varphi(v)$$
for all $a \in \mathbb{R}$ and all $v \in \mathbb{R}^2$ but $\varphi$ is not linear.
This exercise and the next exercise show that neither homogeneity nor additivity alone is enough to imply that a function is a linear map.

##### Solution

---

### Problem 9

Give an example of a function $\varphi: \mathbb{C} \to \mathbb{C}$ such that
$$\varphi(w + z) = \varphi(w) + \varphi(z)$$
for all $w, z \in \mathbb{C}$ but $\varphi$ is not linear. (Here $\mathbb{C}$ is thought of as a complex vector space.)

There also exists a function $\varphi: \mathbb{R} \to \mathbb{R}$ such that $\varphi$ satisfies the additivity condition above but $\varphi$ is not linear. However, showing the existence of such a function involves considerably more advanced tools.

##### Solution

---

### Problem 10

Prove or give a counterexample: If $q \in \mathcal{P}(\mathbb{R})$ and $T : \mathcal{P}(\mathbb{R}) \to \mathcal{P}(\mathbb{R})$ is defined by $Tp = q \circ p$, then $T$ is a linear map.

The function $T$ defined here differs from the function $T$ defined in the last bullet point of 3.3 by the order of the functions in the compositions.

##### Solution

---

### Problem 11

Suppose $V$ is finite-dimensional and $T \in \mathcal{L}(V)$. Prove that $T$ is a scalar multiple of the identity if and only if $ST = TS$ for every $S \in \mathcal{L}(V)$.

##### Solution

Suppose $V$ has dimension $n$ and a basis is $\mathcal{B}:=\{ v_{1},v_{2},\dots,v_{n} \}$. Then define the following set of linear maps $\mathcal{S}:=\{ S_{1},S_{2},\dots,S_{n} \}$ by $S_{i}(v_{i})=v_{i}$ and $\forall i\ne j,\ S_{i}(v_{j})=0$. Therefore by applying the hypothesis that $S_{i}T=TS_{i}$ for all $i\in \{ 1,\dots,n \}$, we see that if $v:=\sum\alpha_{i}v_{i}$ (assuming that $\alpha_{k}\ne 0$) then $$  TS_{k}(v)= T(\alpha_{k}v_{k}) =\alpha_{k}T(v_{k}) =S_{k}T(v) =\alpha^*v_{k}  $$ for some $\alpha^*\in \mathbb{F}$. Therefore $T(v_{k})=\beta_{k}v_{k}$ for some $\beta_{k}=\frac{\alpha^*}{\alpha_{k}}$, and this holds for all $k\in \{ 1,\dots,n \}$.
Now we consider another linear map $S\in \mathcal{L}(V)$ defined by $S(v_{i})=v_{1}$ for all $i\in \{ 1,\dots,n \}$. Choosing arbitrary $\lambda_{i}\in \mathbb{F}$, and $v:=\sum \lambda_{i}v_{i}$ we see that
$$ST(v) = S\left( \sum \lambda_i \alpha_i v_i \right) 
= \left( \sum \lambda_i \alpha_i \right) v_1 
\quad =\quad TS(v) = T\left( \left( \sum \lambda_i \right) v_1 \right) = \alpha_1 \left( \sum \lambda_i \right) v_1$$
so $\sum \lambda_{i}(\alpha_{i}-\alpha_{1})=0$ for all $\lambda_{i}$ of arbitrary choice. Therefore $(\alpha_{i}-\alpha_{1})=0$ for all $i\in \{ 1,\dots,n \}$ and we have $\alpha_{1}=\alpha_{2}=\dots=\alpha_{n}={\alpha}$, and $T(v)=\alpha v$ for all $v\in V$.

---

### Problem 12

Suppose $U$ is a subspace of $V$ with $U \neq V$. Suppose $S \in \mathcal{L}(U, W)$ and $S \neq 0$ (which means that $Su \neq 0$ for some $u \in U$). Define $T : V \to W$ by

$$
Tv = 
\begin{cases} 
Sv & \text{if } v \in U, \\
0 & \text{if } v \in V \text{ and } v \notin U.
\end{cases}
$$

Prove that $T$ is not a linear map on $V$.

##### Solution

---

### Problem 13

Suppose $V$ is finite-dimensional. Prove that every linear map on a subspace of $V$ can be extended to a linear map on $V$. In other words, show that if $U$ is a subspace of $V$ and $S \in \mathcal{L}(U, W)$, then there exists $T \in \mathcal{L}(V, W)$ such that $Tu = Su$ for all $u \in U$.

The result in this exercise is used in the proof of 3.125.

##### Solution

---

### Problem 14

Suppose $V$ is finite-dimensional with $\dim V > 0$, and suppose $W$ is infinite-dimensional. Prove that $\mathcal{L}(V, W)$ is infinite-dimensional.

##### Solution

---

### Problem 15

Suppose $v_1, \ldots, v_m$ is a linearly dependent list of vectors in $V$. Suppose also that $W \neq \{0\}$. Prove that there exist $w_1, \ldots, w_m \in W$ such that no $T \in \mathcal{L}(V, W)$ satisfies $Tv_k = w_k$ for each $k = 1, \ldots, m$.

##### Solution

---

### Problem 16

Suppose $V$ is finite-dimensional with $\dim V > 1$. Prove that there exist $S, T \in \mathcal{L}(V)$ such that $ST \neq TS$.

##### Solution

---

### Problem 17

Suppose $V$ is finite-dimensional. Show that the only two-sided ideals of $\mathcal{L}(V)$ are $\{0\}$ and $\mathcal{L}(V)$.

A subspace $\mathcal{E}$ of $\mathcal{L}(V)$ is called a two-sided ideal of $\mathcal{L}(V)$ if $TE \in \mathcal{E}$ and $ET \in \mathcal{E}$ for all $E \in \mathcal{E}$ and all $T \in \mathcal{L}(V)$.

##### Solution

