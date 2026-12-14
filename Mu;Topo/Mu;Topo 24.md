---
aliases:
  - Section 24
  - Connected Subspaces of the Real Line
---
### Problem 1

1. Show that no two of $(0,1)$, $[0,1)$, and $[0,1]$ are homeomorphic. [*Hint:* What happens when you remove a point from each of these spaces?]
2. Suppose there are embeddings $f:X\hookrightarrow Y$ and $g:Y\hookrightarrow X$. Show by example that $X$ and $Y$ need not be homeomorphic.
3. Show that $\mathbb{R}^{n}$ and $\mathbb{R}$ are not homeomorphic if $n>1$.

##### Solution

1. Firstly we notice that for any $x\in(0,1)$, $(0,1)\setminus \{ x \}=(0,x)\cup(x,1)$ is disconnected, whereas with $x=0$, it is possible to have $[0,1)\setminus \{ x \}=(0,1)$ connected still.
Similarly for any $x<y\in[0,1)$, we see that $$  [0,1)\setminus \{ x,y \} = \begin{cases}
(0,y)\cup (y,1) & \text{if }x=0 \\ [0,x)\cup (x,y)\cup (y,1) & \text{otherwise}
\end{cases} $$
is disconnected. But in case of $[0,1]$, it is possible to have $x=0$ and $y=1$ and still have $[0,1]\setminus \{ x,y \}$ connected as $(0,1)$. 
We use this to explicitly show a lack of homeomorphism. For suppose there is a *continuous bijection* (we do not even need homeomorphism for a contradiction) $f:[0,1)\to(0,1)$. Now clearly, $f(0)\in(0,1)$, and since $f$ is surjective, neither of $(0,f(0))$ or $(f(0),1)$ are empty, and they partition $(0,f(0))\cup(f(0),1)$, and since $f$ is injective, we can say that the image of $f':= f|_{(0,1)}$ is exactly $(0,f(0))\cup(f(0),1)$, since $f$ is continuous, so is the restriction $f'$. Therefore we see that $f':(0,1)\to(0,1)\setminus \{ f(0) \}$ is surjective and continuous, which is impossible since the domain is connected whereas the range is not. ($\rightarrow\leftarrow$) One can similarly show that there is no continuous bijection from $[0,1]$ to $(0,1)$. 
Similarly, if there is any continuous bijection $g:[0,1]\to[0,1)$, consider the function $$  g':= g|_{(0,1)} :(0,1)\to [0,1)  $$
which is continuous, and has image $[0,1)\setminus \{ g(0),g(1) \}$, which is necessarily disconnected since $g(0)\ne g(1)$. ($\rightarrow\leftarrow$)

2. Take $X=(0,1)$ and $Y=[0,1]$. Then $f:x\mapsto x$ is an embedding $X\hookrightarrow Y$, and $g:x\mapsto \dfrac{{2x+1}}{4}$ is, $Y\hookrightarrow X$. But as we have shown there is no homeomorphism between $X$ and $Y$.
3. If there is any continuous bijection $\mathbb{R}^{n}\to \mathbb{R}$, consider that very function restricted to $\mathbb{R}^{n}\setminus \{ \mathbf{x} \}$ for any $\mathbf{x}\in \mathbb{R}^{n}$. 

---

### Problem 2

Let $f:\mathbb{S}^{1}\to \mathbb{R}$ be continuous. Show that there is $x\in \mathbb{S}^{1}$ such that $f(x)=f(-x)$.

##### Solution

Since the function $\omega:\mathbb{S}^{1}\to \mathbb{S}^{1}$ given by $\omega:z\mapsto(-z)$ is continuous, and so is $s:\mathbb{R}^{2}\to \mathbb{R}$ given by $s:(x,y)\to x-y$, the function $\tilde{f}:=s\circ(f\times f)\circ(\mathrm{id},\omega):\mathbb{S}^{1}\to \mathbb{R}$ given by $\tilde{f}(z)=f(z)-f(-z)$ is continuous as well. 
If $\tilde{f}(1)=0$ then we are done. Otherwise, $\tilde{f}(-1)=-\tilde{f}(1)$, and $\mathbb{S}^{1}$ is connected, the image of $\tilde{f}$ must be connected in $\mathbb{R}$ and therefore contain $0$, so there is $z\in \mathbb{S}^{1}$ such that $\tilde{f}(z)=0$, and $f(z)=f(-z)$.

---

### Problem 3

Let $f:X\to X$ be continuous. Show that if $X=[0,1]$ then there is some $x\in X$ such that $f(x)=x$. What if $X=[0,1)$ or $X=(0,1)$?

##### Solution

Since $X=[0,1]$ is Hausdorff, the diagonal $\Delta:=\{ (x,x):x\in X \}$ is closed in $X^{2}$. Also the *graph of $f$*, $\Gamma_{f}:=\{ (x,f(x)):x\in X \}$ is connected, since it is path connected. Now since $(U,L)$ is a separation of $X^{2}\setminus \Delta$, where $U:=\{ (x,y):x<y\in X \}$, and $L:=\{ (x,y):x>y\in X \}$, notice that $0\not\in \pi_{1}(L)$ and $1\not\in \pi_{1}(U)$, but $0,1\in \pi_{1}(\Gamma_{f})=X$. Therefore $\Gamma_{f}\setminus U\ne\emptyset$ and $\Gamma_{f}\setminus L\ne\emptyset$, so 
$$  (\Gamma_{f}\setminus U)\cap (\Gamma_{f}\setminus L)=\Gamma_{f}\cap (U\cup L)^\mathrm{c}=\Gamma_{f}\cap \Delta\ne\emptyset,  $$
which means that the graph of $f$ intersects the diagonal, i.e. $f$ has fixed points.

---

### Problem 4

Let $X$ be an ordered set in the order topology. Show that if $X$ is connected then $X$ is a linear continuum.

##### Solution

(Contrapositive) If $X$ is not a linear continuum, then either there are $x<y\in X$ such that there is no $z\in X$ with $x<z<y$, or there is some non-empty subset $A$ of $X$ bounded above which has no supremum in $X$. 
In the first case, $(-\infty,y)$ and $(x,\infty)$ separate $X$. And in the latter case $(U,L)$ separates $X$, where
$$  U:=\{ x\in X: x>a,\,\forall a\in A \} \quad\text{and}\quad V:=U^\mathrm{c}=\{ x\in X\,|\, \exists a\in A:a\geq x \}.  $$
Clearly both are non-empty and partition $X$; we only need to show that they are both open in $X$.
Since $\sup(A)$ does not exist in $X$, for any $x\in U$, there is a $y\in U$ with $y<x$, so $x\in(y,\infty)$ open. Also since $A$ has no maximum element, for any $x\in L$, there is $a\in A$ with $x\in(-\infty,a)$. Therefore both $U$ and $L$ are open, and hence they separate the space.

Therefore in either case we have found a separation of the space, and hence the space is not connected.

---

### Problem 5

Consider the following sets in the dictionary order. Which are linear continua?
$$  \mathbb{Z}^+\times [0,1), \quad [0,1)\times \mathbb{Z}^+, \quad [0,1)\times [0,1], \quad [0,1]\times [0,1).  $$

##### Solution

1. $\mathbb{Z}^+\times[0,1)$ is not because $\mathbb{Z}^+\times \{ 0 \}$ has no supremum, neither has any other $\mathbb{Z}^+\times \{ x \}$ for any $x\in[0,1)$.
2. $[0,1)\times \mathbb{Z}^+$ is a linear continuum. In fact it is homeomorphic to $[1,\infty)$ in subspace topology of $\mathbb{R}$.
3. $[0,1)\times[0,1]$ is not since $[0,1) \times \{ x \}$ has no supremum.
4. $[0,1]\times[0,1)$ is a linear continuum. It is just a part (lower end) of the ordered square.

---

### Problem 6

Show that if $X$ is well-ordered, then $X\times[0,1)$ in dictionary order is a linear continuum.

##### Solution

Suppose $(\alpha,x),(\beta,y)\in X\times[0,1)$. If $\alpha=\beta$ then necessarily $x<y$ (WLOG), so there is some $z\in(x,y)$ such that $(\alpha,x)<(\alpha ,z)<(\beta,y)$. And if $\alpha<\beta$ then there is some $z\in(x,1)$ such that $(\alpha,x)<(\alpha,z)<(\beta,y)$.

Now suppose $A\subseteq X\times[0,1)$ is non-empty. Since the existence of infima is equivalent to that of suprema, we show the former only. Consider the set $\pi_{1}[A]$. Since it is a non-empty subset of $X$. 

---

### Problem 7

1. Let $X$ and $Y$ be ordered sets in the order topology. Show that if $f:X\to X$ is order preserving and surjective, then $f$ is a homeomorphism.
2. If $X=Y=[0,\infty)$, then for any $n\in \mathbb{N}$, the function $f:x\mapsto x^{n}$ is order preserving and surjective. Conclude that the $n$-th root function is continuous.
3. Let $X:=(-\infty,-1)\cup[0,\infty)$ be a subspace of $\mathbb{R}$. Show that $f:X\to \mathbb{R}$ given by $$  f(x)=\begin{cases}
x+1 & \text{if }x<-1 \\ x & \text{otherwise}
\end{cases}  $$
Show that $f$ is order preserving and surjective. Is $f$ a homeomorphism?

##### Solution



---

### Problem 8

1. Is a product of path connected spaces necessarily path connected?
2. Is the closure of a path connected space necessarily path connected?
3. If $X$ is path connected and $f:X\to Y$ is continuous, is $f[X]$ necessarily path connected?
4. Let  $\{ A_{\alpha} \}$ is a collection of path connected subspaces of $X$, and $\bigcap_{\alpha}A_{\alpha}\ne\emptyset$, then is $\bigcup_{\alpha}A_{\alpha}$ necessarily path connected?

##### Solution



---

### Problem 9

Assume that $\mathbb{R}$ is uncountable. Then show that if $A\subseteq \mathbb{R}^{2}$ is countable then $\mathbb{R}^{2}\setminus A$ is path connected.

##### Solution



---

### Problem 10

Show that if $U$ is an ope connected subspace of $\mathbb{R}^{2}$ then $U$ is path connected.

##### Solution



---

### Problem 11

If $A$ is a connected subspace of $X$, then show that $A^{\circ}$ and $\partial A$ are connected. Does the converse hold?

##### Solution



---

### Problem 12: Long Line

#d 