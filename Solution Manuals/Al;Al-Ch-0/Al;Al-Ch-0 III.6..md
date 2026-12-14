---
aliases:
  - Section 6
---
### Problem 1

Prove Claim 6.3.

*For a ring $R$ and set $A$, $$  F^{R}(A) \cong R^{\oplus A}.  $$*

##### Solution



---

### Problem 2

Prove or disprove that if $R$ is ring and $M$ is a nonzero $R$-module, then $M$ is not isomorphic to $M\oplus M$.

##### Solution

We can trivially see that $$  R^{\oplus \mathbb{N}}\cong R^{\oplus \mathbb{N}}\oplus R^{\oplus \mathbb{N}}  $$
for all rings $R$, by interlacing odd and even natural numbers.

---

### Problem 3

Let $R$ be a ring, $M$ an $R$-module, and $p:M\rightarrow M$ an $R$-module homomorphism such that $p^{2}=p$. Prove that $M\cong \mathrm{ker}(p)\oplus \mathrm{im}(p)$.

##### Solution

Let $x\in \mathrm{ker}(p)\cap \mathrm{im}(p)$. Then there is $y\in M$ such that $x=p(y)$. Therefore $$  x = p(y) =p(p(y) ) =p(x) = 0,  $$
since $x\in \mathrm{ker}(p)$. Therefore $\mathrm{ker}(p)\cap \mathrm{im}(p)=0$, i.e. $\mathrm{ker}(p)\oplus \mathrm{im}(p)\cong\mathrm{ker}(p)+\mathrm{im}(p)$.

Let $m\in M$. Then $m=(m-p(m))+p(m)$ where $m-p(m)\in \mathrm{ker}(p)$ and $p(m)\in \mathrm{im}(p)$. Therefore $M\subseteq \mathrm{ker}(p)+\mathrm{im}(p)$, so $$  \mathrm{ker}(p)\oplus \mathrm{im}(p)\cong M.  $$

---

### Problem 4

Let $R$ be a ring, and let $n>1$. View $R^{\oplus(n-1)}$ as a submodule of $R^{\oplus n}$, via the injective homomorphism $R^{\oplus(n-1)}\hookrightarrow R^{\oplus n}$ defined by $(r_{1},\dots,r_{n-1})\mapsto(r_{1},\dots,r_{n-1},0).$ Give a one-line proof that
$$ \frac{R^{\oplus n}}{R^{\oplus(n-1)}}\cong R. $$

##### Solution

Consider the projection $R^{\oplus n}\twoheadrightarrow R$ given by $(x_{i})\mapsto x_{n}$. We see that $$  \mathrm{ker}(R^{\oplus n}\twoheadrightarrow  R) = \mathrm{im}(R^{\oplus (n-1) }\hookrightarrow R^{\oplus n}),  $$
therefore $$  R\cong \frac{R^{\oplus n}}{R^{\oplus (n-1) }}.  $$

---

### Problem 5

For any ring $R$ and any two sets $A_{1}, A_{2}$, prove that $(R^{\oplus A_{1}})^{\oplus A_{2}}\cong R^{\oplus(A_{1}\times A_{2})}$.

##### Solution

We give an explicit isomorphism pair: $$  \varphi: \begin{cases}  (R^{\oplus A})^{\oplus B}\to R^{\oplus (A\times B) } \\ (b\mapsto (a\mapsto F(a,b)   ) ) \mapsto ((a,b) \mapsto F(a,b) )\end{cases} \quad \text{and}\quad \psi: \begin{cases}  R^{\oplus (A\times B) }\to (R^{\oplus A}) ^{\oplus B} \\ ((a,b) \mapsto G(a,b) ) \mapsto (b\mapsto (a\mapsto G(a,b) ) )   \end{cases}       $$
Both, if well-defined, are trivially $R$-linear and inverses of each other. To see that they are well-defined, we need to show that the images of each map of finite suppport has finite support. 

If there is finite $B_{0}\subseteq B$ such that for all $b\in B_{0}^\mathrm{c}$, the map $(a\mapsto F(a,b))$ is the zero map and if for all $b\in B_{0}$ there is finite $A_{b}\subseteq A$ such that $F(a,b)=0$ for all $a\in A_{b}$, then we see that $$  \forall(a,b) \in [ A\times B] \setminus \left[ \left( \bigcup_{b\in B_{0}}A_{b} \right) \times B_{0} \right],\quad F(a,b) =0,  $$
so the image under $\varphi$ also has finite support. Notably, since $B_{0}$ is finite and each $A_{b}$ is finite for every $b\in B_{0}$, the union $\bigcup A_{b}$ is also finite.

If there is finite $C\subseteq A\times B$ such that for all $(a,b)\in C^\mathrm{c}$, $G(a,b)=0$ then considering the projections $\pi_{1}: A\times B\twoheadrightarrow A$ and $\pi_{2}: A\times B\twoheadrightarrow B$, we see that for all $b\in \pi_{2}(C)^\mathrm{c}$ we the mapping $a\mapsto G(a,b)$ is the zero mapping, and for all $b\in \pi_{2}(C)$, for all $a\in \pi_{1}(C)^\mathrm{c}$, $G(a,b)=0$. Therefore the image under $\psi$ is also a map of finite support maps with finite support itself.

---

### Problem 6

Let $R$ be a ring, and let $F=R^{\oplus n}$ be a finitely generated free $R$-module. Prove that $\mathrm{Hom}_{R}(F,R)\cong F$. On the other hand, find an example of a ring $R$ and a nonzero $R$-module $M$ such that $\mathrm{Hom}_{R}(M,R)=0$.

##### Solution

Consider the canonical basis $\left\{ e_{1},\dots,e_{n} \right\}$ of $F=R^{n}$. We form the following basis of $\mathrm{Hom}_{R}(F, R)$, denoted $\left\{ \hat{e}_{1},\dots,\hat{e}_{n} \right\}$ where $\hat{e}_{i}(e_{j})=\delta_{ij}$ (which defines $\hat{e}_{i}:F\to R$). Consider any 

Note that $\mathbb{Z} / n\mathbb{Z}$ is a nonzero $\mathbb{Z}$-module and $\mathrm{Hom}_{\mathbb{Z}}(\mathbb{Z} /n\mathbb{Z}, \mathbb{Z})=0$ since $0$ is the only element in $\mathbb{Z}$ of finite order.

---

### Problem 7

Let $A$ be any set.
- For any family $\{M_{a}\}_{a\in A}$ of modules over a ring $R$, define the product $\prod_{a\in A}M_{a}$ and coproduct $\bigoplus_{a\in A}M_{a}$. If $M_{a}\cong R$ for all $a\in A$, these are denoted $R^{A}, R^{\oplus A}$ respectively.
- Prove that $\mathbb{Z}^{\mathbb{N}}\not\cong\mathbb{Z}^{\oplus\mathbb{N}}$.

##### Solution



---

### Problem 8

Let $R$ be a ring. If $A$ is any set, prove that $\mathrm{Hom}_{R}(R^{\oplus A},R)$ satisfies the universal property for the product of the family $\{R_{a}\}_{a\in A}$, where $R_{a}\cong R$ for all $a$; thus, $\mathrm{Hom}_{R}(R^{\oplus A},R)\cong R^{A}$. Conclude that $\mathrm{Hom}_{R}(R^{\oplus A},R)$ is not isomorphic to $R^{\oplus A}$ in general.

##### Solution



---

### Problem 9

Let $R$ be a ring, $F$ a nonzero free $R$-module, and let $\varphi:M\rightarrow N$ be a homomorphism of $R$-modules. Prove that $\varphi$ is onto if and only if for all $R$-module homomorphisms $\alpha:F\rightarrow N$ there exists an $R$-module homomorphism $\beta:F\rightarrow M$ such that $\alpha=\beta\circ\varphi$.

##### Solution

Choose a basis $\left\{ x_{i} \right\}_{i\in I}$ for $F$.

($\quad\Longrightarrow\quad$) If $\varphi$ is surjective then for all $i\in I$ there is $m_{i}\in M$ such that $\alpha(x_{i})=\varphi(m_{i})$. Define $\beta:F\to M$ by $\beta(x_{i})\coloneqq m_{i}$. (AoC has been used.)
($\quad\Longleftarrow\;\text{contrapositive}\quad$) If $n\in N\setminus \mathrm{im}(\varphi)$ then define $\alpha:F\to N$ by $\alpha(x_{i})=n$. Then there is no $\beta:F\to M$ such that $\alpha=\beta \circ\varphi$ since $$  \mathrm{im}(\varphi)\not\ni n = \alpha(x_{i}) = \varphi(\beta(x_{i}) ) \in \mathrm{im}(\varphi).  $$

---

### Problem 10

Let $M, N$, and $Z$ be $R$-modules, and let $\mu:M\rightarrow Z, \nu:N\rightarrow Z$ be homomorphisms of $R$-modules.
Prove that $R$-$\mathbf{Mod}$ has 'fibered products': there exists an $R$-module $M\times_{Z}N$ with $R$-module homomorhisms $\pi_{M}: M\times_{Z}N \rightarrow M, \pi_{N}: M\times_{Z}N \rightarrow N$, such that $\mu\circ\pi_{M}=\nu\circ\pi_{N}$, and which is universal with respect to this requirement.

##### Solution

We prove that such a fibred product $M\times_{Z}N$ exists, and equals $\mathrm{ker}(\mu \pi_{M}-\nu \pi_{N})$ where $\pi_{M}:M\times N\twoheadrightarrow M$ and $\pi_{N}:M\times N\twoheadrightarrow N$ are the canonical projections.

Let $P$ be any $R$-module with maps $\varphi:P\to M$ and $\psi:P\to N$ such that $\mu \circ\varphi=\nu \circ\psi$, then we have a unique map $(\varphi,\psi):P\to M\times N$ such that $(\mu \pi_{M}-\nu \pi_{N})\circ(\varphi,\psi)=\mathbf{0}$. Therefore by the universal property of kernels, we see that $(\varphi,\psi)$ factors through the kernel $\mathrm{ker}(\mu\pi_{M}-\nu \pi_{N})$, hence $M\times_{Z}N\coloneqq\mathrm{ker}(\mu \pi_{M}-\nu \pi_{N})$ satisfies the property of fibred product.

---

### Problem 11

Define a notion of fibered coproduct of two $R$-modules $M, N$, along an $R$-module $A$, in the style of [[#Problem 10|Exercise 6.10]]. Prove that fibered coproducts exist in $R$-$\mathbf{Mod}$.

##### Solution

Suppose we are given $\mu:Z\to M$ and $\nu:Z\to N$. We prove that such a fibred coproduct $M \oplus_{Z}N$ exists, and equals $\operatorname{coker}(\iota_{M}\mu -\iota_{N}\nu)$ where $\iota_{M}:M\hookrightarrow M\oplus N$ and $\iota_{N}: N\hookrightarrow M\oplus N$ are the canonical inclusions.

Let $P$ be any $R$-module with maps $\varphi:M\to P$ and $\psi:N\to P$ such that $\varphi \circ\mu=\psi \circ\nu$, then we have a unique map $\varphi \oplus\psi: M\oplus N\to P$ such that $(\varphi \oplus\psi)\circ(\iota_{M}\mu -\iota_{N}\nu )=\mathbf{0}$. Therefore by the universal property of cokernels, we see that $\varphi \oplus\psi$ factors through the cokernel $\operatorname{coker}(\iota_{M}\mu-\iota_{N}\nu)$, hence $M\oplus_{Z}N\coloneqq\operatorname{coker}(\iota_{M}\mu-\iota_{N}\nu)$ satisfies the property of fibred coproduct.

---

### Problem 12

Prove Proposition 6.2.

##### Solution

---

### Problem 13

Prove that every homomorphic image of a finitely generated module is finitely generated.

##### Solution

If we have $M\twoheadrightarrow N$ and $R^{n}\twoheadrightarrow M$ then composing them we have $R^{n}\twoheadrightarrow N$.

---

### Problem 14

Prove that the ideal $(x_{1},x_{2},\ldots)$ of the ring $R=\mathbb{Z}[x_{1},x_{2},\ldots]$ is not finitely generated.

##### Solution

Suppose for the sake of contradiction that $(x_{1},x_{2},\dots)\subseteq \mathbb{Z}[x_{1},x_{2},\dots]$ is finitely generated, let the generators be $f_{1},\dots,f_{k}$ with $k\in \mathbb{N}$. Since every $f_{i}$ has only finitely many variables, there is $n\in \mathbb{N}$ such that $x_{n}$ does not appear in any $f_{i}$, so $x_{n}\in(x_{1},x_{2},\dots)$ but $x_{n}\not\in(f_{1},\dots,f_{k})$.

---

### Problem 15

Let $R$ be a commutative ring. Prove that a commutative $R$-algebra $S$ is finitely generated as an algebra over $R$ if and only if it is finitely generated as a commutative algebra over $R$.

##### Solution

If we have a map $R\langle x_{1},\dots,x_{n} \rangle\twoheadrightarrow S$ and $S$ is commutative, then this map factors through the commutator projection $R\langle x_{1},\dots,x_{n} \rangle\twoheadrightarrow R[x_{1},\dots,x_{n}]$, and since the first map is surjective, the map from the polynomial algebra is also surjective, hence $S$ is finitely generated as a commutative $R$-algebra.

---

### Problem 16

Let $R$ be a ring. A (left-) $R$-module $M$ is cyclic if $M=\langle m \rangle$ for some $m\in M$. Prove that simple modules are cyclic. Prove that an $R$-module $M$ is cyclic if and only if $M\cong R/I$ for some (left-)ideal $I$. Prove that every quotient of a cyclic module is cyclic.

##### Solution

If $M$ is generated by one element $m\in M$, then there is a surjection $R\twoheadrightarrow M$. If $I\subseteq R$ is the kernel of this map, then $M\cong R/I$.

Furher, any quotient is just a surjection, so if $M$ is cyclic and we have quotient $M\twoheadrightarrow N$ then composing with $R\twoheadrightarrow M$ we get $R\twoheadrightarrow N$, so $N$ is cyclic as well. In other words, any ideal (which is the kernel of the quotient of $M$) $\bar{J}\subseteq R /I$ corresponds to an ideal $J\subseteq R$ containing $I$. Then $$  N\cong \frac{R /I}{\bar{J}}\cong \frac{R}{J},  $$
so $N$ is cyclic.

---

### Problem 17

Let $M$ be a cyclic $R$-module, so that $M\cong R/I$ for a (left-)ideal $I$, and let $N$ be another $R$-module.
- Prove that $\mathrm{Hom}_{R}(M,N)\cong\{n\in N\mid \forall a\in I,\,an=0\}$.
- For $a,b\in\mathbb{Z}$, prove that $\mathrm{Hom}_{\mathsf{Ab}}(\mathbb{Z}/a\mathbb{Z},\mathbb{Z}/b\mathbb{Z})\cong\mathbb{Z}/\gcd(a,b)\mathbb{Z}.$

##### Solution

- Notice that every $R$-linear map from $R$ is a multiplication by some scalar, i.e. the kernel is the annihilator of the image of $1$. $$  \mathrm{Hom}_{R}\left( R /I, N \right) \cong \left\{ \varphi\in \mathrm{Hom}_{R}(R, N) \mid I\subseteq \operatorname{ker}(\varphi) \right\} \cong  \left\{ n\in N\mid an=0\,\forall a\in I \right\}.  $$

---

### Problem 18

Let $M$ be an $R$-module, and let $N$ be a submodule of $M$. Prove that if $N$ and $M/N$ are both finitely generated, then $M$ is finitely generated.

##### Solution

Let $N=\langle x_{1},\dots,x_{m} \rangle$ and let $M /N=\langle \bar{y}_{1},\dots,\bar{y}_{n} \rangle$ where $y_{i}\in M$ such that $y_{i}\mapsto \bar{y}_{i}$ under the projection $\pi:M\twoheadrightarrow M /N$. We claim that $M=\langle x_{1},\dots,x_{m},y_{1},\dots,y_{n} \rangle$.

Let $m\in M$, and let $\pi(m)=\sum b_{i}\bar{y}_{i}$. Then we see that $\pi\left( \sum b_{i}y_{i} \right)=\pi(m)$, so $m-\sum b_{i}y_{i}\in \mathrm{ker}(\pi)=N$, so $m-\sum b_{i}y_{i}=\sum a_{j}x_{j}$, hence $m=\sum a_{j}x_{j}+\sum b_{i}y_{i}$, so $m\in \langle x_{1},\dots,x_{m},y_{1},\dots,y_{n} \rangle$.

---