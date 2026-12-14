---
aliases:
  - Section 5
---
### Problem 1

Let $R$ be a ring. The opposite ring $R^{\circ}$ is obtained from $R$ by reversing the multiplication: that is, the product $a\bullet b$ in $R^{\circ}$ is defined to be $ba\in R$. Prove that the identity map $R\rightarrow R^{\circ}$ is an isomorphism if and only if $R$ is commutative. Prove that $\mathcal{M}_{n}(\mathbb{R})$ is isomorphic to its opposite. Explain how to turn right-$R$-modules into left-$R$-modules and conversely, if $R\cong R^{\circ}$.

##### Solution

If the identity map $\iota: R\to R^{\circ}$ is a homomorphism then $rs=s\bullet r=\iota(s)\bullet \iota(r)=\iota(sr)=sr$ holds for all $r,s\in R$.

The transpose map $(-)^{\mathrm{T}}:\mathcal{M}_{n}(\mathbb{R})\to \mathcal{M}_{n}(\mathbb{R})$ is invertible (self-inverse), and we know that $$  (AB) ^{\mathrm{T}} = B^{\mathrm{T}} A^{\mathrm{T}} = A^{\mathrm{T}} \bullet B^{\mathrm{T}} ,  $$
so it is a homomorphism too, i.e. an isomorphism. Therefore $\mathcal{M}_{n}(\mathbb{R})$ is isomorphic to its opposite.

Given isomorphism $(-)^{\mathrm{T}}:R\to R^{\circ}$, and a right-$R$-module $M$, define $m\bullet  r\coloneqq r ^{\mathrm{T}} m$ for all $r\in R$, $m\in M$ and notice that this operation defines an action, i.e. $$  \begin{gather}  m\bullet (rs) = (rs) ^{\mathrm{T}} m=s^{\mathrm{T}} r ^{\mathrm{T}} m = s^{\mathrm{T}} (m\bullet r) = (m\bullet r) \bullet s .\\ (m_{1}+m_{2}) \bullet r= r ^{\mathrm{T}} (m_{1}+m_{2}) = r ^{\mathrm{T}} m_{1}+ r ^{\mathrm{T}} m_{2}= m_{1}\bullet r+m_{2}\bullet r.\\ m\bullet (r+s) = (r+s) ^{\mathrm{T}} m=(r ^{\mathrm{T}} +s ^{\mathrm{T}} ) m = r ^{\mathrm{T}} m+s^{\mathrm{T}} m=m\bullet r+m\bullet s.    \end{gather}  $$

---

### Problem 2

Prove Claim 5.1.

##### Solution

No. #d

---

### Problem 3

Let $M$ be a module over a ring $R$. Prove that $0\cdot m=0$ and that $(-1)\cdot m=-m$, for all $m\in M$.

##### Solution

We see that $0\cdot m=(0+0)\cdot m=0\cdot m+0\cdot m$, so $0\cdot m=0$. Also $$  m + (-1) \cdot m= 1\cdot m+ (-1) \cdot m=(1-1) \cdot m=0\cdot m=0,  $$
so $(-1)\cdot m=-m$.

---

### Problem 4

Let $R$ be a ring. A nonzero $R$-module $M$ is simple (or irreducible) if its only submodules are $\{0\}$ and $M$. Let $M, N$ be simple modules, and let $\varphi:M\rightarrow N$ be a homomorphism of $R$-modules. Prove that either $\varphi=0$ or $\varphi$ is an isomorphism. (Schur's lemma.)

##### Solution

Suppose $M$ and $N$ have no non-trivial proper submodules, and we have $R$-linear $\varphi: M\to N$. Then $\mathrm{ker}(\varphi)\in \left\{ 0,M \right\}$ and $\mathrm{im}(\varphi)\in \left\{ 0,N \right\}$. The combinations $$  \begin{cases}  \mathrm{ker}(\varphi)= 0\\ \mathrm{im}(\varphi) =0  \end{cases}\quad \text{or}\quad \begin{cases}  \mathrm{ker}(\varphi)=M\\ \mathrm{im}(\varphi) =N  \end{cases}  $$
are both impossible. If $\mathrm{ker}(\varphi)=M$ and $\mathrm{im}(\varphi)=0$ then $\varphi$ is the zero map, and otherwise $\mathrm{ker}(\varphi)=0$ and $\mathrm{im}(\varphi)=N$, so $\varphi$ is an isomorphism.

---

### Problem 5

Let $R$ be a ring, viewed as an $R$-module over itself, and let $M$ be an $R$-module. Prove that $\mathrm{Hom}_{R}(R,M)\cong M$ as $R$-modules.

##### Solution

Define $\mathrm{ev}_{1}:\mathrm{Hom}_{R}(R, M)\to M$ by $\mathrm{ev}_{1}(f)\coloneqq f(1)$. This is $R$-linear since $$  \begin{gather} \mathrm{ev}_{1}(f+g) = (f+g) (1) = f(1) +g(1) = \mathrm{ev}_{1}(f) +\mathrm{ev}_{1}(g) ; \\
\mathrm{ev}_{1}(rf) = rf(1) = r\mathrm{ev}_{1}(f).  \end{gather}  $$
Moreover, if $f(1)=0$ then $f(r)=rf(1)=0$ for all $r\in R$ so $f=0$, i.e. $\mathrm{ker}(\mathrm{ev}_{1})=0$. Moreover for any $m\in M$, we can define $f:R\to M$ by $f(1)=m$, so $\mathrm{im}(\mathrm{ev}_{1})=M$. Therefore $\mathrm{ev}_{1}$ is an isomorphism and $\mathrm{Hom}_{R}(R, M)\cong M$ for all $R$-modules $M$.

---

### Problem 6

Let $G$ be an abelian group. Prove that if $G$ has a structure of $\mathbb{Q}$-vector space, then it has only one such structure.

##### Solution

The inclusion $\mathbb{Z}\hookrightarrow\mathbb{Q}$ is an epimorphism. Since there is only one map $\mathbb{Z}\to \mathrm{End}_{\mathsf{Ab}} (G)$, we see that for any two maps $\mathbb{Q}\to \mathrm{End}_{\mathsf{Ab}} (G)$, the compositions with $\mathbb{Z}\hookrightarrow\mathbb{Q}$ must be the same, so the two maps $\mathbb{Q}\to \mathrm{End}_{\mathsf{Ab}} (G)$ are equal as well.

---

### Problem 7

Let $K$ be a field, and let $k\subseteq K$ be a subfield of $K$. Show that $K$ is a vector space over $k$ (and in fact a $k$-algebra) in a natural way.

##### Solution

The inclusion map $k\hookrightarrow K$ gives a $k$-algebra structure on $K$, hence turns $K$ into a $k$-module i.e. a $k$ vector space.

---

### Problem 8

What is the initial object of the category $R$-$\mathsf{Alg}$?

##### Solution

An initial object is $R$ with the identity $\mathrm{id}_{R}: R\to R$. For any (associative) $R$-algebra $S$ with $\varphi: R\to S$, we see that for any $R$-algebra homomorphism $f: R\to S$ we have $f(1)=1$, so necessarily $f(r)=\varphi(r)\cdot f(1)=\varphi(r)$. Hence there is a unique $R$-algebra homomorphism $R\to S$ for any $R$-algebra $S$.

---

### Problem 9

Let $R$ be a commutative ring, and let $M$ be an $R$-module. Prove that the operation of composition on the $R$-module $\mathrm{End}_{R}(M)$ makes the latter an $R$-algebra in a natural way.

Prove that $\mathcal{M}_{n}(R)$ is an $R$-algebra, in a natural way.

##### Solution

The datum of a module is a homomorphism $\sigma: R\to \mathrm{End}_{\mathsf{Ab}} (M)$. The image $\mathrm{im}(\sigma)$ consists of the "scalar multiplication" maps. These maps are $R$-linear, so $\mathrm{im}(\sigma)\subseteq \mathrm{End}_{R} (M)$, hence we have the same map (corestricted) as $\sigma: R\to \mathrm{End}_{R} (M)$ giving a natural $R$-algebra structure to $\mathrm{End}_{R} (M)$.

Take the free $R$-module $R^{n}$ and we see that with respect to the canonical basis $\left\{ e_{1},\dots,e_{n} \right\}$ we can identify $\mathrm{End}_{R} (R^{n})$ with $\mathcal{M}_{n}(R)$. Therefore $\mathcal{M}_{n}(R)$ is naturally an $R$-algebra.

---

### Problem 10

Let $R$ be a commutative ring, and let $M$ be a simple $R$-module (cf. [[#Problem 4|Exercise 5.4]]). Prove that $\mathrm{End}_{R} (M)$ is a division $R$-algebra.

##### Solution

Any map in $\mathrm{End}_{R} (M)$ has to be the zero map or an isomorphism. Since the zero map $0\in \mathrm{End}_{R} (M)$ is unique, all nonzero maps are invertible, so $\mathrm{End}_{R} (M)$ is a division algebra.

---

### Problem 11

Let $R$ be a commutative ring, and let $M$ be an $R$-module. Prove that there is a bijection between the set of $R[x]$-module structure on $M$ (extending the given $R$-module structure) and $\mathrm{End}_{R} (M)$.

##### Solution

This is the universal property of the polynomial algebra: $$  \mathrm{End}_{R} (M) \cong \mathrm{Hom}_{\mathsf{Set}}(1, \mathrm{End}_{R} (M) ) \cong \mathrm{Hom}_{R}(R[x] , \mathrm{End}_{R} (M) ) ,  $$
where all the isomorphisms are in $\mathsf{Set}$. Since an $R[x]$-module structure on $M$ (that restricts to the given $R$-module structure on $M$) is just an $R$-algebra homomorphism $R[x]\to \mathrm{End}_{R} (M)$.

---

### Problem 12

Let $R$ be a ring. Let $M, N$ be $R$-modules, and let $\varphi:M\rightarrow N$ be a homomorphism of $R$-modules. Assume $\varphi$ is a bijection, so that it has an inverse $\varphi^{-1}$ as a set-function. Prove that $\varphi^{-1}$ is a homomorphism of $R$-modules. Conclude that a bijective $R$-module homomorphism is an isomorphism of $R$-modules.

##### Solution

Given $M,N\in R\text{-}\mathsf{Mod}$ with $R$-linear bijection $\varphi:M\to N$. Let $n_{1},n_{2}\in N$ and $r\in R$. Since $\varphi$ is surjective we know that there are $m_{1},m_{2}\in M$ such that $\varphi(m_{1})=n_{1}$ and $\varphi(m_{2})=n_{2}$. Therefore $$  \varphi ^{-1}(rn_{1}+n_{2}) = \varphi ^{-1}[r\varphi(m_{1}) +\varphi(m_{2}) ] =\varphi ^{-1}(\varphi(rm_{1}+m_{2}) )=r m_{1}+m_{2}=r\varphi ^{-1}(n_{1}) +\varphi ^{-1}(n_{2}) .   $$
This shows that $\varphi ^{-1}$ is also $R$-linear.

---

### Problem 13

Let $R$ be an integral domain, and let $I$ be a nonzero principal ideal of $R$. Prove that $I$ is isomorphic to $R$ as an $R$-module.

##### Solution

Let $I=(a)$ with $a\in R$. Since $R$ is an integral domain, the map $\varphi_{a}:R \to R$ given by $r \mapsto ar$ is injective. Moreover, this is $R$-linear. The image is precisely $I=(a)=aR$. Therefore $\varphi_{\alpha}: R\to I$ is an $R$-linear bijection, hence an isomorphism.

---

### Problem 14

Prove Proposition 5.18.

*Let $N$ and $P$ be submodules of an $R$-module $M$. Then*
- *$N+P$ is a submodule of M;*
- *$N\cap P$ is a submodule of $P$, and $$  \frac{N+P}{N}\cong \frac{P}{N\cap P}.  $$*

##### Solution



---

### Problem 15

Let $R$ be a commutative ring, and let $I, J$ be ideals of $R$. Prove that $I\cdot(R/J)\cong(I+J)/J$ as $R$-modules.

##### Solution



---

### Problem 16

Let $R$ be a commutative ring, $M$ an $R$-module, and let $a\in R$ be a nilpotent element, determining a submodule $aM$ of $M$. Prove that $M=0\iff aM=M.$

##### Solution

($\quad\Longrightarrow\quad$) Trivially if $M=0$ then $aM=\left\{ a\cdot 0 \right\}=\left\{ 0 \right\}=M$.
($\quad\Longleftarrow\quad$) If $aM=M$, i.e. if for all $m\in M$ there is $m'\in M$ such that $m=am'$ then let $m_{0}\in M$. There is $m_{1}\in M$ such that $m_{0}=am_{1}$. Proceeding inductively, we see that there is $m_{k}\in M$ such that $m_{0}=a^{k}m_{k}$ for all $k\in \mathbb{N}$. Since $a\in R$ is nilpotent, we see that $m_{0}=0$. Therefore $M=0$.

---

### Problem 17

Let $R$ be a commutative ring, and let $I$ be an ideal of $R$. Noting that $I^{j}I^{k}\subseteq I^{j+k}$, define a ring structure on the direct sum
$$ \mathrm{Rees}_{R}(I):=\bigoplus_{j\ge 0}I^{j}=R\oplus I\oplus I^{2}\oplus I^{3}\oplus\cdots. $$
The homomorphism sending $R$ identically to the first term in this direct sum makes $\mathrm{R ees}_{R}(I)$ into an $R$-algebra, called the Rees algebra of $I$. Prove that if $a\in R$ is a non-zero-divisor, then the Rees algebra of $(a)$ is isomorphic to the polynomial ring $R[x]$ (as an $R$-algebra).

##### Solution



---

### Problem 18

With notation as in [[#Problem 17|Exercise 5.17]] let $a\in R$ be a non-zero-divisor, let $I$ be any ideal of $R$, and let $J$ be the ideal $aI$. Prove that $\mathrm{R ees}_{R}(J)\cong \mathrm{R ees}_{R}(I)$.

##### Solution

---