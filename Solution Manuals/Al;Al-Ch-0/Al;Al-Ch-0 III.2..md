---
aliases:
  - Section 2
---
### Problem 1

Prove that if there is a homomorphism from a zero-ring to a ring $R$, then $R$ is a zero-ring.

##### Solution

Suppose there is a homomorphism $\varphi:\left\{ 0 \right\}\to R$. Then $\varphi(0)=0$ being a homomorphism of underlying groups, and $\varphi(0)=1$ since the multiplicative identity of the zero ring is $0$ as well. So $1=0$ in $R$, [[Al;Al-Ch-0 III.1.#Problem 1|hence]] $R$ is a zero ring.

---

### Problem 2

Let $R$ and $S$ be rings, and let $\varphi:R\rightarrow S$ be a function preserving both operations $+, \cdot$.
- Prove that if $\varphi$ is surjective, then necessarily $\varphi(1_{R})=1_{S}.$
- Prove that if $\varphi\ne 0$ and $S$ is an integral domain, then $\varphi(1_{R})=1_{S}$.

##### Solution

- Suppose $\varphi$ is surjective. Then for any $s\in S$, there is $r\in R$ such that $\varphi(r)=s$, and $$  s = \varphi(r)=\varphi(r1_{R})=\varphi(r)\varphi(1_{R})=s\varphi(1_{R}) = \varphi(1_{R})s.  $$
  Therefore $\varphi(1_{R})$ is a multiplicative identity in $S$, so $\varphi(1_{R})=1_{S}$.
- Suppose $\varphi\ne 0$, and for the sake of contradiction suppose $\varphi(1_{R})\ne 1_{S}$. Then for any $\varphi(r)\in S\setminus \left\{ 0 \right\}$, $$  \varphi(r)=\varphi(1_{R})\varphi(r)=1_{S}\varphi(r)\quad \Rightarrow \quad (1_{S}-\varphi(1_{R}))\varphi(r)= 0.  $$
  But $\varphi(r)\ne 0$ and $1_{S}-\varphi(1_{R})\ne 0$. So $S$ has zerodivisors and is not an integral domain.

---

### Problem 3

Let $S$ be a set, and consider the power set ring $\mathcal{P}(S)$ and the ring $(\mathbb{Z}/2\mathbb{Z})^{S}$ you constructed in Exercise 1.3. Prove that these two rings are isomorphic.

##### Solution

Define the following isomorphism $\varphi:\mathcal{P}(S)\to(\mathbb{Z}/2\mathbb{Z})^{S}$ with inverse $\psi:(\mathbb{Z}/2\mathbb{Z})^{S}\to \mathcal{P}(S)$: $$  \begin{align}
\forall X\in \mathcal{P}(S), \quad \varphi(X) & \coloneqq \chi_{X} \quad \text{where}\quad \forall s\in S,\quad \chi_{X}(s)=\begin{cases}
1 & \text{if }s\in X \\
0  & \text{if }s\not\in X
\end{cases}  \\
\forall \chi\in(\mathbb{Z}/2\mathbb{Z} )^{S},\quad \psi(\chi) & \coloneqq \chi ^{-1}\left\{ 1 \right\}\in \mathcal{P}(S).
\end{align} $$
Clearly they are inverses of each other. Moreover, $\varphi(\emptyset)=0$, the zero map, and $\varphi(S)=1$, the constant $1$ map. For any $A,B\in \mathcal{P}(S)$, $\varphi(A+B)=\chi_{A\Delta B}=\chi_{A}+\chi_{B}=\varphi(A)+\varphi(B)$. And for multiplication, $\varphi(A\cdot B)=\chi_{A\cap B}=\chi_{A}\chi_{B}=\varphi(A)\varphi(B)$. Therefore $\varphi$ is an isomorphism.

---

### Problem 4

Define functions $\mathbb{H}\rightarrow\mathfrak{gl}_{4}(\mathbb{R})$ and $\mathbb{H}\rightarrow\mathfrak{gl}_{2}(\mathbb{C})$ by
$$ a+bi+cj+dk\mapsto\begin{pmatrix}a&b&c&d\\ -b&a&-d&c\\ -c&d&a&-b\\ -d&-c&b&a\end{pmatrix} $$
$$ a+bi+cj+dk\mapsto\begin{pmatrix}a+bi&c+di\\ -c+di&a-bi\end{pmatrix} $$
for all $a, b, c, d\in\mathbb{R}$. Prove that both functions are injective ring homomorphisms.

##### Solution

Let the two functions be denoted $\varphi$ and $\psi$ respectively. Clearly both $\varphi$ and $\psi$ preserve addition. Moreover, $$  \begin{align}
\varphi(1) & = \varphi(1+0i+0j+0k)= \begin{pmatrix}  1 & 0 & 0 & 0\\0 & 1 & 0 & 0\\0 &  0 & 1 & 0\\0 & 0 & 0 & 1  \end{pmatrix}=I_{4},\text{ and} \\
\psi(1) & =\psi (1+0i+0j+0k)= \begin{pmatrix}  1+0i & 0+0i\\ -0+0i & 1-0i  \end{pmatrix}=I_{2}.
\end{align}  $$
And they preserve multiplication as well. Moreover, for two quaternions $q_{1},q_{2}\in \mathbb{H}$, if $\varphi(q_{1})=\varphi(q_{2})$, then from the matrix we see that $a_{1}=a_{2}$, $b_{1}=b_{2}$, $c_1=c_{2}$, $d_{1}=d_{2}$, hence $q_{1}=q_{2}$. Also in $\psi(q_{1})=\psi(q_{2})$ we also observe the same.

---

### Problem 5

The norm of a quaternion $w=a+bi+cj+dk$, with $a, b, c, d\in\mathbb{R}$ is the real number $N(w)=a^{2}+b^{2}+c^{2}+d^{2}$.
Prove that the function from the multiplicative group $\mathbb{H}^{*}$ of nonzero quaternions to the multiplicative group $\mathbb{R}^{+}$ of positive real numbers, defined by assigning to each nonzero quaternion its norm, is a homomorphism. Prove that the kernel of this homomorphism is isomorphic to $SU_{2}(\mathbb{C})$.

##### Solution

$$  \langle \text{it works trust me} \rangle   $$
We see that $\mathrm{ker}(N)=\left\{ q\in \mathbb{H}: N(q)=1 \right\}$. Applying the [[#Problem 4|previous]] embedding we see that they are all matrices of the form $$  Q=\begin{pmatrix}  a+bi & c+di\\ -c+di & a-bi  \end{pmatrix} \quad \text{and}\quad a^{2}+b^{2}+c^{2}+d^{2}=\det(Q)=1. $$
Any special unitary in $\mathrm{SU}_{2}(\mathbb{C})$ is of the form $\begin{pmatrix}\alpha & \omega\\ -\overline{\omega} & \overline{\alpha}\end{pmatrix}$, where $\lvert \alpha \rvert^{2}+\lvert \omega \rvert^{2}=1$. So we see that $$  \mathrm{ker}(N)\cong \mathrm{SU}_{2}(\mathbb{C}).  $$

---

### Problem 6

Verify the 'extension property' of polynomial rings, stated in Example 2.3.

*For a homomorphism $\alpha:R\to S$ and $s\in S$ commuting with every $\alpha(r)$, there is a unique homomorphism $\bar{\alpha}:R[x]\to S$ extending $\alpha$ and sending $x$ to $s$.*

##### Solution

We can indeed define a homomorphism $\bar{\alpha}:R[x]\to S$ such that for all constant polynomials $r\in R$, $\bar{\alpha}(r)=\alpha(r)\in S$, and since for the polynomial $x\in R[x]$, we define $\bar{\alpha}(x)\coloneqq s$, we see that for all polynomials $\sum a_{n}x^{n}\in R[x]$, $$\bar{\alpha}\left( \sum a_{k}x^{k} \right)=\bar{\alpha}(a_{0})+\sum_{k=1}^{n} \bar{\alpha}(a_{k})\bar{\alpha}(x)^{k}= \sum_{k\geq 0} \alpha(a_{k})s^{k}.    $$
This is a homomorphism because $$  \begin{align}
\bar{\alpha}\left( \sum a_{n}x^{n}+\sum b_{n}x^{n} \right) & =\bar{\alpha}\left( \sum (a_{n}+b_{n})x^{n} \right)= \sum \alpha(a_{n}+b_{n})s^{k} \\ & = \sum \alpha(a_{n})s^{n}+\sum \alpha(b_{n})s^{n} = \bar{\alpha}\left( \sum a_{n}x^{n} \right)+\bar{\alpha}\left( \sum b_{n}x^{n} \right). \\
\bar{\alpha}\left( \sum a_{n}x^{n} \right)\left( \sum b_{n}x^{n} \right) & = \bar{\alpha}\left( \sum_{n\geq 0} \sum_{k=0}^{n} a_{k}b_{n-k}x^{n}  \right)= \sum_{n\geq 0}\sum_{k=0}^{n} \alpha(a_{k} )s^{k}\alpha(b_{n-k})s^{n-k}\\ &  = \left( \sum \alpha(a_{n})s^{n} \right)\left( \sum \alpha(b_{n})s^{n} \right) = \bar{\alpha}\left( \sum a_{n}x^{n} \right)\bar{\alpha}\left( \sum b_{n}x^{n} \right).  
\end{align}  $$
Moreover, if there is another such homomorphism $\varphi$ then it is necessarily $\bar{\alpha}$ since the requirement that $x\mapsto s$ immediately gives $x^{n}\mapsto s^{n}$ for all $n\in \mathbb{N}$, so it will send any polynomial $\sum a_{n}x^{n}$ to $\sum\varphi(a_{n})s^{n}$ and since both $\bar{\alpha}$ and $\varphi$ extend $\alpha$, they $\varphi(a_{n})=\bar{\alpha}(a_{n})$, so they are the same.

---

### Problem 7

Let $R=\mathbb{Z}/2\mathbb{Z}$, and let $f(x)=x^{2}-x$; note $f(x)\ne 0$. What is the polynomial function $R\rightarrow R$ determined by $f(x)$?

##### Solution

The polynomial function $f:R\to R$ determined by $f(x)$ is the zero function since for all $x\in \mathbb{Z}/2\mathbb{Z}$, $x^{2}=x$, so $f(x)=0$.

---

### Problem 8

Prove that every subring of a field is an integral domain.

##### Solution

Suppose $R$ is a subring of a field $\mathbb{F}$. Then $0_{R}=0_{\mathbb{F}}$ and $1_{R}=1_{\mathbb{F}}$. For any $r,s\in R$ such that $r,s\ne 0$, we see that $r,s\in \mathbb{F}$ with $r,s\ne 0$, so $rs\ne 0$. Therefore $R$ is an integral domain.

---

### Problem 9

The center of a ring $R$ consists of the elements $a$ such that $ar=ra$ for all $r\in R$. Prove that the center is a subring of $R$.
Prove that the center of a division ring is a field.

##### Solution

Let the center of $R$ be $$  Z_{R}\coloneqq \left\{ r\in R\mid ar=ra,\;\forall a\in R \right\},  $$
and let $r,s\in Z_{R}$ and $a\in R$, $$  \begin{gather*}
a(r+s) =ar+as   = ra+sa = (r+s)a, \\
a(rs)  = (ar)s   = s(ar) = s(ra) = (sr)a = (rs)a ,\\
a(-r)   = -(ar)   = -(ra) = (-r)a, \\
0 a   =0  =a 0 ,\\
1a  =a  =a1.
\end{gather*}  $$
Therefore $(r+s),rs,-r,0,1\in Z_{R}$, hence $Z_{R}$ is a subring of $R$.

Suppose $S$ is a division ring. If let $s\in Z_{S}$ and $a\in S$, with $s\ne 0$. Then if $a=0$, then $$a s ^{-1} = 0 = s ^{-1}a.$$
And if $a\ne 0$ then $a=b ^{-1}$ with $b\in S$. Then $$  as ^{-1} = b ^{-1}s ^{-1} = (sb)^{-1}= (bs)^{-1} = s ^{-1} b ^{-1}=s ^{-1} a.  $$
Therefore, $s ^{-1}$ commutes with everything in $S$, so $s ^{-1}\in Z_{S}$ as well. Therefore $Z_{S}$ is a commutative division ring, i.e. a field.


---

### Problem 10

The centralizer of an element $a$ of a ring $R$ consists of the elements $r\in R$ such that $ar=ra$. Prove that the centralizer of $a$ is a subring of $R$, for every $a\in R$.
Prove that the center of $R$ is the intersection of all its centralizers.
Prove that every centralizer in a division ring is a division ring.

##### Solution

We define the centraliser as $$  Z_{a}\coloneqq \left\{ r\in R\mid ar=ra \right\}.  $$
Then for $r,s\in Z_{a}$, notice that $$  \begin{gather}
a(r+s) = ar+as=ra+sa=(r+s)a, \\
a(rs) = (ar)s = s(ar) = s(ra) = (sr )a = (rs)a, \\
a(-r) = -(ar) = -(ra) = (-r)a, \\
0a = 0=a 0, \\
1a = a = a 1.
\end{gather}  $$
Therefore $(r+s),rs,(-r),0,1\in Z_{a}$, hence $Z_{a}$ is a subring of $R$, for every $a\in R$.

Both conditions $r\in Z_{R}$ and $r\in \bigcap Z_{a}$ are equivalent to "$r$ commutes with everything in $R$."

Every centraliser is a subring already. Now suppose $S$ is a division ring and $s\in Z_{a}$ with $a\in S$. Then we know that $$  (s ^{-1}a)s = s ^{-1}(as) = s ^{-1}(sa) = a = (as ^{-1})s.  $$
Cancelling $s$ on both sides we see that $s ^{-1}$ commutes with $a$ as well, so $s ^{-1}\in Z_{a}$, making $Z_{a}$ a division ring as well.

---

### Problem 11

Let $R$ be a division ring consisting of $p^{2}$ elements, where $p$ is a prime. Prove that $R$ is commutative, as follows:
1. If $R$ is not commutative, then its center $C$ is a proper subring of $R$. Prove that $|C|$ would then consist of $p$ elements.
2. $r\in R, r\notin C$. Prove that the centralizer of $r$ contains both $r$ and $C$.
3. Deduce that the centralizer of $r$ is the whole of $R$.
4. Derive a contradiction, and conclude that $R$ had to be commutative (hence, a field).

This is a particular case of Wedderburn's theorem: *every finite division ring is a field.*

##### Solution

1. If $R$ is not commutative then its centre $C$ is a proper subring, hence a proper subgroup of $R$ under addition. So $\lvert C \rvert$ divides $\lvert R \rvert=p^{2}$ and $\lvert C \rvert\ne p^{2}$. Also $\lvert C \rvert\geq2$ since $0,1\in C$. Therefore necessarily $\lvert C \rvert=p$.
2. If $r\in R\setminus C$, then clearly $C\subseteq Z_{r}$, and $r\in Z_{r}$, since $r$ commutes with $r$, so $C\cup \left\{ r \right\}\subseteq Z_{r}$.
3. But $Z_{r}$ is a subring of $R$, hence a subgroup of $R$ as well, containing $C$. So $$  \lvert C \rvert =p\mid  \lvert Z_{r} \rvert \mid p^{2} = \lvert R \rvert .  $$
   Moreover, $\lvert Z_{r} \rvert>p$, so definitely $\lvert Z_{r} \rvert=p^{2}$, hence $Z_{r}=R$.
4. But then $r$ commutes with everything in $R$, so $r\in C$, but it was chosen as $r\in R\setminus C$. ($\rightarrow\leftarrow$)
   Therefore such an $r$ cannot exist, and necessarily $C=R$, so $R$ is commutative.

The proof is independent of the assumption that $R$ is a division ring. Therefore *every ring of order $p^2$ is commutative.*

---

### Problem 12

Consider the inclusion map $\iota:\mathbb{Z}\hookrightarrow\mathbb{Q}$. Describe the cokernel of $\iota$ in $\mathsf{Ab}$ and its cokernel in $\mathsf{Ring}$ (as defined by the appropriate universal property in the style of the one given in §II.8.6).

##### Solution

For the inclusion $\iota: \mathbb{Z}\hookrightarrow \mathbb{Q}$, the Abelian cokernel is given by $$  \mathrm{coker}_{\mathsf{Ab}}(\iota) = \frac{\mathbb{Q}}{\mathrm{im}(\iota)} = \frac{\mathbb{Q}}{\mathbb{Z}} \cong [0,1)\cap \mathbb{Q}  $$
where the last group is considered under  addition modulo $1$, like a rational circle. The canonical projection $\mu:\mathbb{Q}\twoheadrightarrow \mathbb{Q}/\mathbb{Z}$ is that of the quotient.

We define the cokernel of $\varphi:R\to R'$ in $\mathsf{Ring}$ as follows: for all $\rho:R'\to S$ such that $\rho\varphi=0$, there is a unique $\sigma:\mathrm{coker}_{\mathsf{Ring}}(\varphi)\to S$ such that $\rho=\sigma \pi$ with $\pi:R'\to \mathrm{coker}(\varphi)$.
But then since there is a zero homomorphism $\rho\varphi$ to $S$, it must be the zero ring, hence any cokernel in $\mathsf{Ring}$ has to be the zero ring as well.

---

### Problem 13

Verify that the 'componentwise' product $R_{1}\times R_{2}$ of two rings satisfies the universal property for products in a category.

##### Solution

Given the ring $R\coloneqq R_{1}\times R_{2}$ with componentwise addition and multiplication defined, we see that the two projections $\pi_{1}:R\to R_{1}$ and $\pi_{2}:R\to R_{2}$ are homomorphisms, since $$  \forall(r_{1},r_{2}),(s_{1},s_{2})\in R, \quad \begin{cases}
\pi_{1}(r_{1}+s_{1},r_{2}+s_{2}) = r_{1}+s_{1}=\pi_{1}(r_{1},r_{2} )+\pi_{1}(s_{1},s_{2})\\ \pi_{1}(r_{1}s_{1},r_{2}s_{2}) = r_{1}s_{1} = \pi_{1}(r_{1},r_{2})\pi_{1}(s_{1},s_{2}) \\
\pi_{1}(1,1)=1 \\
\pi_{2}(r_{1}+s_{1},r_{2}+s_{2}) = r_{2}+s_{2}=\pi_{2}(r_{1},r_{2} )+\pi_{2}(s_{1},s_{2})\\ \pi_{2}(r_{1}s_{1},r_{2}s_{2}) = r_{2}s_{2} = \pi_{2}(r_{1},r_{2})\pi_{2}(s_{1},s_{2}) \\
\pi_{2}(1,1)=1
\end{cases}  $$
Now, for any ring $S\in \mathsf{Ring}$ with homomorphisms $\varphi:S\to R_{1}$ and $\psi:S\to R_{2}$, there is $\sigma:S\to R$ given by $$  \forall s\in S,\quad \sigma(s)\coloneqq (\varphi(s),\psi(s))\in R.  $$
This is a homomorphism since for $s_{1},s_{2}\in S$, $$  \begin{gather}
\sigma(s_{1}+s_{2}) = (\varphi(s_{1}+s_{2}),\psi(s_{1},s_{2})) = (\varphi(s_{1})+\varphi(s_{2}),\psi(s_{1})+\psi(s_{2})) = \sigma(s_{1})+\sigma(s_{2}), \\
\sigma(s_{1}s_{2}) = (\varphi(s_{1}s_{2}),\psi(s_{1}s_{2}))=(\varphi(s_{1})\varphi(s_{2}),\psi(s_{1})\psi(s_{2}))=(\varphi(s_{1}),\psi(s_{1}))(\varphi(s_{2}),\psi(s_{2}))=\sigma(s_{1})\sigma(s_{2}), \\
\sigma(1_{S}) = (\varphi(1_{S}),\psi(1_{S}))=(1_{R_{1}},1_{R_{2}})=1_{R}.
\end{gather}  $$
Moreover, we see that $\pi_{1}\sigma=\varphi$ and $\pi_{2}\sigma=\psi$. Note that for any $\tau: S\to R$, $$  \tau(s) = (\pi_{1}(\tau(s)),\pi_{2}(\tau(s))), \quad \forall s\in S.  $$
Therefore any $\tau: S\to R$ such that $\pi_{1}\tau=\varphi$ and $\pi_{2}\tau=\psi$ is necessarily $\sigma$, so there is a unique such homomorphism $\sigma: S\to R$. This shows that $R=R_{1}\times R_{2}$ is indeed the product of $R_{1}$ and $R_{2}$ in $\mathsf{Ring}$.

---

### Problem 14

Verify that $\mathbb{Z}[x_{1},x_{2}]$ (along with the evident morphisms) satisfies the universal property for the coproduct of two copies of $\mathbb{Z}[x]$ in the category of commutative rings. Explain why it does not satisfy it in $\mathsf{Ring}$.

##### Solution

There are canonical inclusions $\iota_{1}:\mathbb{Z}[x]\hookrightarrow \mathbb{Z}[x,y]$ and $\iota_{2}:\mathbb{Z}[y]\hookrightarrow\mathbb{Z}[x,y]$. Let $R$ be any commutative ring and let $f,g: \mathbb{Z}[x]\to R$ be homomorphisms with $f(x)=r$ and $g(x)=s$. We define $h: \mathbb{Z}[x,y]\to R$ by $h(x)=r$ and $h(y)=s$. This uniquely defines $h$ as a ring homomorphism. $$  h\left( \sum_{m,n\geq 0} a_{m,n}x^{m}y^{n}  \right) = \sum_{m,n\geq  0} a_{m,n} r^{m}s^{n}.    $$
This also gives $h\circ \iota_{1}=f$ and $h\circ\iota_{2}=g$ (where $\iota_{2}(x)=y$). Also, if any map $\tilde{h}$ satisfies this then $\tilde{h}(x)=r$ and $\tilde{h}(y)=s$ is necessary, whence $h=\tilde{h}$. Therefore $\mathbb{Z}[x,y]$ is the coproduct of $\mathbb{Z}[x]$ and $\mathbb{Z}[y]$ in $\mathsf{CRing}$.

This does not work in $\mathsf{Ring}$ because if we choose $r,s\in R$ such that $rs\ne sr$ and $f,g: \mathbb{Z}[x]\to R$ with $f(x)=r$ and $g(x)=s$ then there is no map $h:\mathbb{Z}[x,y]\to R$ with $h(x)=r$ and $h(y)=s$, because $x \cdot y=xy=y \cdot x$ but $rs\ne sr$.

---

### Problem 15

For $m>1$, the abelian groups $(\mathbb{Z},+)$ and $(m\mathbb{Z},+)$ are manifestly isomorphic: the function $\varphi:\mathbb{Z}\rightarrow m\mathbb{Z}, n\mapsto mn$ is a group isomorphism. Use this isomorphism to transfer the structure of 'ring without identity' $(m\mathbb{Z},+,\cdot)$ back onto $\mathbb{Z}$: give an explicit formula for the 'multiplication' this defines on $\mathbb{Z}$ (that is, such that $\varphi(a\bullet b)=\varphi(a)\cdot\varphi(b))$. Explain why structures induced by different positive integers $m$ are nonisomorphic as 'rings without 1'.

##### Solution



---

### Problem 16

Prove that there is (up to isomorphism) only one structure of ring with identity on the abelian group $(\mathbb{Z},+)$.

##### Solution

Consider $\mathbb{Z}$ with the usual multiplication, and let $R$ be a ring with $(\mathbb{Z},+)$ being the underlying Abelian group, with multiplicative identity $e\in \mathbb{Z}$. 

---

### Problem 17

Let $R$ be a ring, and let $E=\mathrm{End}_{\mathsf{Ab}}(R)$ be the ring of endomorphisms of the underlying abelian group $(R,+)$. Prove that the center of $E$ is isomorphic to *a subring of* (see [error](https://www.math.fsu.edu/~aluffi/algebraerrata.2009/Errata.html)) the center of $R$.

##### Solution

#d

---

### Problem 18

Verify the statements made about right-multiplication $\mu$, following Proposition 2.7.

##### Solution

---

### Problem 19

Prove that for $n\in\mathbb{Z}$ a positive integer, $\mathrm{End}_{\mathsf{Ab}}(\mathbb{Z}/n\mathbb{Z})$ is isomorphic to $\mathbb{Z}/n\mathbb{Z}$ as a ring.

##### Solution

For any $f\in \mathrm{End}_{\mathsf{Ab}} (\mathbb{Z} /n\mathbb{Z})$ and $[k]\in \mathbb{Z} /n\mathbb{Z}$, notice that $f[k]=\overbrace{ f(k[1])=kf[1] }^{ k\text{ times sum} }=[k]f[1]$.
Consider the functions $\varphi: \mathrm{End}_{\mathsf{Ab}}(\mathbb{Z}/n\mathbb{Z})\to \mathbb{Z}/n\mathbb{Z}$ and $\psi: \mathbb{Z}/n\mathbb{Z}\to \mathrm{End}_{\mathsf{Ab}}(\mathbb{Z} /n\mathbb{Z})$ given by $$  \varphi: f\mapsto f[1]\quad \text{and}\quad \psi: k\mapsto f_{k} \text{ such that }f_{k}[1]=[k].  $$
We claim that $\varphi$ and $\psi$ are isomorphisms and inverses of each other.

For $\mathrm{id},f,g\in \mathrm{End}_{\mathsf{Ab}} (\mathbb{Z} /n\mathbb{Z})$, we see that $$  \begin{gather}
\varphi(f+g) = (f+g)[1] = f[1]+g[1]= \varphi(f)+\varphi(g), \\
\varphi(fg) = (fg)[1] = f(g[1]) = f[1]g[1] = \varphi(f)\varphi(g), \\
\varphi(\mathrm{id}) = \mathrm{id}[1] = [1]. 
\end{gather}  $$
Now we show that $\psi$ is a well-defined homomorphism. Firstly, if $[a]=[b]$, then let $\psi[a]=f$ and $\psi[b]=g$, where $f[1]=[a]$ and $g[1]=[b]$. Then for all $[k]\in \mathbb{Z}/n\mathbb{Z}$, we see that $$  f[k]=[k]f[1]=[k]g[1]=g[k] \quad \Rightarrow \quad \varphi[a]=f=g=\varphi[b].  $$
So $\psi$ is well-defined. For $[k],[m]\in \mathbb{Z} /n\mathbb{Z}$, let $f\coloneqq\psi[k]$, $g\coloneqq\psi[m]$ and $h\coloneqq\psi([k]+[m])$. Then we see that $h[1]=[k]+[m]=f[1]+g[1]$, so $h=f+g$, i.e. $\psi([k]+[m])=\psi[k]+\psi[m]$. Let $r\coloneqq \psi[km]$. Then $r[1]=[km]=[k][m]=f[1]g[1]$, so $r=fg$, i.e. $\psi([k][m])=\psi[k]\psi[m]$. And if $f\coloneqq\psi[1]$ then $f[1]=[1]=\mathrm{id}[1]$, so $\psi[1]=\mathrm{id}$. So $\psi$ is a homomorphism as well. Moreover, it is easy to see that $$  \varphi(\psi[k])=[k]\quad \text{and}\quad \psi(\varphi(f))=f  $$
for all $[k]\in \mathbb{Z} /n\mathbb{Z}$ and $f\in \mathrm{End}_{\mathsf{Ab}} (\mathbb{Z} /n\mathbb{Z})$. Therefore $\varphi \circ\psi=\mathrm{id}_{\mathbb{Z}/n\mathbb{Z}}$ and $\psi \circ\varphi=\mathrm{id}_{\mathrm{End}_{\mathsf{Ab}} (\mathbb{Z} /n\mathbb{Z})}$, and $$  \mathrm{End}_{\mathsf{Ab}} (\mathbb{Z} /n\mathbb{Z}) \cong \mathbb{Z}/n\mathbb{Z}.  $$

---