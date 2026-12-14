---
aliases:
  - Section 1
---
### Problem 1

Prove that if $0=1$ in a ring $R$, then $R$ is a zero-ring.

##### Solution

If $0=1$, then for all $r\in R$, $r=1r=0r=0$, so $R=\left\{ 0 \right\}$. So $R$ is a zero-ring.

---

### Problem 2

Let $S$ be a set, and define operations on the power set $\mathcal{P}(S)$ of $S$ by setting $\forall A, B \in \mathcal{P}(S)$
$$ A+B:=(A\cup B)\backslash(A\cap B), \quad A\cdot B=A\cap B $$

Prove that $(\mathcal{P}(S),+,\cdot)$ is a commutative ring.

##### Solution

Note that $A+B=B+A$ and $A\cdot B=B\cdot A$ directly by the definition. Moreover, $A\cdot(B\cdot C)=(A\cdot B)\cdot C$, $A+\emptyset=\emptyset+A=A$, and $A\cdot S=S\cdot A=A$. For distributivity and associativity of addition, note that $A+(B+C)$ can be written as $$  (A\cap B^\mathrm{c}\cap C^\mathrm{c})\cup (A^\mathrm{c}\cap B\cap C^\mathrm{c})\cup (A^\mathrm{c}\cap B^\mathrm{c} \cap C)\cup (A\cap B\cap C),  $$
which is symmetric in $A,B,C$ so $C+(A+B)$ can also be written as such. Now suppose $x\in A\cdot(B+C)$. Then $x\in A$ and either $x\in B$ or $x\in C$ but not both, so $x\in A\cap B$ or $x\in A\cap C$ but not both, so $x\in(A\cdot B)+(A\cdot C)$. If $x\in(A\cdot B)+(A\cdot C)$, then $x\in A\cap B$ or $x\in A\cap C$ but not both. Either way, $x\in A$ and either $x\in B$ or $x\in C$ but not both, so $x\in A\cdot(B+C)$. Therefore multiplication distributes over the addition, and $(\mathcal{P}(S), +,\cdot)$ is a commutative unital ring.

---

### Problem 3

Let $R$ be a ring, and let $S$ be any set. Explain how to endow the set $R^{S}$ of set-functions $S\rightarrow R$ of two operations $+, \cdot$ so as to make $R^{S}$ into a ring, such that $R^{S}$ is just a copy of $R$ if $S$ is a singleton.

##### Solution

If $R$ is a ring, then $R^{S}$ can be given a ring structure as follows: for $f,g\in R^{S}$, define $$  f+g : s\mapsto f(s)+g(s)\quad \text{and}\quad f\cdot g: s\mapsto f(s)g(s).  $$
This is a ring, since commutativity, associativities, and distributivity come for free. The identities are the two constand functions $0:s\mapsto 0$ and $1: s\mapsto1$ respectively. If $S=\left\{ * \right\}$ is a singleton, then any function $f$ can be uniquely identified by the only element in its image, so $R^{S}\cong R$.

---

### Problem 4

The set of $n\times n$ matrices with entries in a ring $R$ is denoted $\mathcal{M}_{n}(R)$. Prove that componentwise addition and matrix multiplication make $\mathcal{M}_{n}(R)$ into a ring, for any ring $R$. The notation $\mathfrak{gl}_{n}(R)$ is also commonly used, especially for $R=\mathbb{R}$ or $\mathbb{C}$ (although this indicates one is considering them as Lie algebras) in parallel with the analogous notation for the corresponding groups of units. In fact, the parallel continues with the definition of the following sets of matrices:
- $\mathfrak{sl}_{n}(\mathbb{R})=\{M\in\mathfrak{gl}_{n}(\mathbb{R})\mid \mathrm{Tr}(M)=0\}$;
- $\mathfrak{sl}_{n}(\mathbb{C})=\{M\in\mathfrak{gl}_{n}(\mathbb{C})\mid \mathrm{Tr}(M)=0\}$;
- $\mathfrak{so}_{n}(\mathbb{R})=\{M\in\mathfrak{sl}_{n}(\mathbb{R})\mid M+M^{t}=0\}$;
- $\mathfrak{su}_{n}(\mathbb{C})=\{M\in\mathfrak{sl}_{n}(\mathbb{C})\mid M+M^{\dagger}=0\}$.
Here $\mathrm{Tr} (M)$ is the trace of $M$, that is, the sum of its diagonal entries. The other notation matches the notation used in Exercise II.6.1. Can we make rings of these sets by endowing them with ordinary addition and multiplication of matrices?

##### Solution

Addition of matrices is the addition in $R^{n^{2}}$. For matrices $A=(a_{ij})$ and $B=(b_{ij})$, the multiplication is given by $$  (AB)_{ij} \coloneqq \sum_{k=1}^{n} a_{ik}b_{kj}.  $$
So for $C=(c_{ij})$, we see that $$  [C(A+B)]_{ij} = \sum_{k=1}^{n} c_{ik}(a_{kj}+b_{kj}) = \sum_{k=1}^{n} c_{ik}a_{kj}+\sum_{k=1}^{n} c_{ik}b_{kj} = [CA+CB]_{ij}.  $$
Similarly distribution on the right holds. The associativity of multiplication is given as follows: $$  [A(BC)]_{ij} = \sum_{k=1}^{n} a_{ik}\left(  \sum_{m=1}^{n} b_{km}c_{mj} \right) = \sum_{k=1}^{n} \sum_{m=1}^{n} a_{ik}b_{km}c_{mj} = \sum_{m=1}^{n} \left( \sum_{k=1}^{n} a_{ik}b_{km} \right)c_{mj}=[(AB)C]_{ij}.   $$
The additive identity is the obviously the zero matrix $0_{n\times n}$. The multiplicative identity is the identity matrix $I_{n}$, since $$  (AI)_{ij} = \sum_{k=1}^{n} a_{ik}\delta_{k,j} = a_{ij}\delta_{j,j} = A_{ij} = (IA)_{ij}.  $$
Therefore, $\mathcal{M}_{n}(R)$ is a ring under the usual matrix addition and multiplication.

Ordinary multiplication of matrices does not give a ring structure on $\mathfrak{sl}_{n}$, $\mathfrak{so}_{n}$, or $\mathfrak{su}_{n}$, because
- If $\mathrm{Tr}(A)=\mathrm{Tr}(B)=0$ then it is not necessary that $\mathrm{Tr}(AB)=0$.
- If $A=-A^{\mathrm{T}}$ and $B=-B^{\mathrm{T}}$, then $AB=A^{\mathrm{T}}B^{\mathrm{T}}$, which is not in general equal to $-B^{\mathrm{T}}A^{\mathrm{T}}$ since $AB+BA$ is not in general zero.
- This does not work for the same reason as above.

---

### Problem 5

Let $R$ be a ring. If $a, b$ are zero-divisors in $R$, is $a+b$ necessarily a zero-divisor?

##### Solution

No. Consider the following matrices: $$  \begin{pmatrix}  0 & 1 \\ 0 & 0  \end{pmatrix}  ,\begin{pmatrix}  0 & 0 \\1 & 0  \end{pmatrix}\in \mathcal{M}_{n}(\mathbb{R}) .$$
Both are nilpotent hence zerodivisors, but their sum $\begin{pmatrix}0 & 1\\ 1 & 0\end{pmatrix}$ is an involute.

---

### Problem 6

An element $a$ of a ring $R$ is nilpotent if $a^{n}=0$ for some $n$.
- Prove that if $a$ and $b$ are nilpotent in $R$ and $ab=ba$, then $a+b$ is also nilpotent.
- Is the hypothesis $ab=ba$ in the previous statement necessary for its conclusion to hold?

##### Solution

Suppose $a^{k}=b^{m}=0$, and $ab=ba$. Then the binomial theorem holds and $$  (a+b)^{m+k-1} = \sum_{n=0}^{m+k-1} \binom{m+k}{n} a^{n}b^{m+k-1-n}=0.  $$
If $n\leq m+k$ then either $n\geq k$ or $m+k-1-n\geq m$. Either way, all terms in the above sum are zero. Moreover, $m+k-1$ is the least such power $p$ such that $(a+b)^{p}=0$.

The condition of commutativity is necessary because the [[#Problem 5|previous]] solution gives a counterexample, whence $$  \begin{pmatrix}  0 & 1 \\ 0 & 0  \end{pmatrix}\begin{pmatrix}   0 & 0\\ 1 & 0  \end{pmatrix} = \begin{pmatrix}  1 & 0\\ 0 & 0  \end{pmatrix}\quad \text{but}\quad \begin{pmatrix}  0 & 0\\1 & 0   \end{pmatrix}\begin{pmatrix}  0 & 1 \\0 & 0  \end{pmatrix}= \begin{pmatrix}  0 & 0\\0 & 1  \end{pmatrix}.   $$

---

### Problem 7

Prove that $[m]$ is nilpotent in $\mathbb{Z}/n\mathbb{Z}$ if and only if $m$ is divisible by all prime factors of $n$.

##### Solution

($\quad\Longrightarrow\quad$) Suppose $[m]$ is nilpotent is nilpotent in $\mathbb{Z}/n\mathbb{Z}$. Then there is $k\in \mathbb{N}$ such that $n\mid m^{k}$. Then for any prime $p\mid n$, we see that $p\mid m^{k}$, so necessarily $p\mid m$. So $m$ is divisible by all prime factors of $n$.
($\quad\Longleftarrow\quad$) Suppose every prime dividing $n$ divides $m$ as well. Suppose $$n=p_{1}^{\alpha_{1}}\cdots p_{r}^{\alpha_{r}}.$$
Then $m^{\max\{\alpha_{i}\}}$ is certainly divisible by every $p_{i}^{\alpha_{i}}$, hence by $n$, so $[m]$ is nilpotent in $\mathbb{Z}/n\mathbb{Z}$.

---

### Problem 8

Prove that $x=\pm 1$ are the only solutions to the equation $x^{2}=1$ in an integral domain. Find a ring in which the equation $x^{2}=1$ has more than 2 solutions.

##### Solution

Suppose $R$ is commutative and there is $x\in R$ such that $x\not\in \left\{ 1,-1 \right\}$ and $x^{2}=1$. Then the factorisation holds and $(x-1)(x+1)=0$. But $(x-1)\ne 0$ and $(x+1)\ne 0$. So $R$ is not an integral domain.

One such ring would be $\mathbb{Z}/8\mathbb{Z}$, where $3,5$ are also solutions other than $1$ and $-1=7$.

---

### Problem 9

Prove Proposition 1.12.

*In a ring $R$:*
- *$u$ is a left- (resp., right-) unit if and only if left- (resp., right-) multiplication by $u$ is a surjective functions $R\to R$;*
- *if $u$ is a left- (resp., right-) unit, then right- (resp., left-) multiplication by $u$ is injective; that is, $u$ is not a right- (resp., left-) zero-divisor;*
- *the inverse of a two-sided unit is unique;*
- *two-sided units form a group under multiplication.*

##### Solution

($\quad\Longrightarrow\quad$) Suppose $u$ is a left-unit, i.e. there is $r\in R$ such that $ur=1$. Then for any $r'\in R$, we see that $u\cdot(rr')=r'$, so left-multiplication by $u$ is a surjection. Similar result holds for a right-unit.
($\quad\Longleftarrow\quad$) If left-multiplication by $u$ is surjective then there is $r\in R$ such that $ur=1$, so $u$ is a left-unit. Similar result holds for a right-unit.

Supose $u$ is a left unit and $ur=1$ and suppose $r_{1}u=r_{2}u$. Then $$  r_{1} = r_{1}1=r_{1}ur=r_{2}ur=r_{2}1=r_{2}.  $$
Similar result for right-units immediately follows.

Suppose $u$ is a two-sided unit, and $r_{1}u=ur_{2}=1$. Then $$  r_{1}=r_{1}1=r_{1}ur_{2}=1r_{2}=r_{2}.  $$
Take the set $R^{\times}$ of two-sided units of $R$. Then $1\in R^{\times}$. If $u_{1},u_{2}\in R^{\times}$ then $u_{1}u_{2}\in R^{\times}$ as well with inverse $u_{2}^{-1}u_{1}^{-1}$. Associativity comes for free, and if $u\in R^{\times}$ then $u^{-1}$ is also a unit, so $u^{-1}\in R^{\times}$.

---

### Problem 10

Let $R$ be a ring. Prove that if $a\in R$ is a right-unit and has two or more left-inverses, then $a$ is not a left-zero-divisor and is a right-zero-divisor.

##### Solution

If $a\in R$ is a right-unit, then left-multiplication by $a$ is injective so, if $ra=0$ then $r=0$. Moreover, if $r_{1}a=r_{2}a=1$ where $r_{1}\ne r_{2}$, then $(r_{1}-r_{2})a=0$, so $a$ is a right-zero-divisor.

---

### Problem 11

Construct a field with 4 elements: as mentioned in the text, the underlying abelian group will have to be $\mathbb{Z}/2\mathbb{Z}\times\mathbb{Z}/2\mathbb{Z}$; $(0,0)$ will be the zero element, and $(1, 1)$ will be the multiplicative identity. The question is what $(0,1)\cdot(0, 1)$, $(0, 1)\cdot(1,0)$, $(1,0)\cdot(1,0)$ must be, in order to get a field.

##### Solution

Since the only idempotents can be $(0,0)$ and $(1,1)$, we see that necessarily $(0,1)^{2}=(1,0)$ and $(1,0)^{2}=(0,1)$. Then it is also necessary that $(0,1)(1,0)=(1,1)$. The multiplication table is given by $$  \begin{array}{c | c| c| c|c}
            & (0,0) & (1,0) & (0,1) & (1,1) \\
\hline (0,0) & (0,0) & (0,0) & (0,0) & (0,0) \\
\hline (1,0) & (0,0) & (0,1) & (1,1) & (1,0) \\
\hline (0,1) & (0,0) & (1,1) & (1,0) & (0,1) \\
\hline (1,1) & (0,0) & (1,0) & (0,1) & (1,1)
\end{array}  $$
Or using better notation, $$  \begin{array}{c|c|c|c|c}
         & 0 & 1 & x & y \\
\hline 0 & 0 & 0 & 0 & 0 \\
\hline 1 & 0 & 1 & x & y \\
\hline x & 0 & x & y & 1 \\
\hline y & 0 & y & 1 & x
\end{array}  $$
Even better, omitting obvious entries, $$  \begin{array}{c|c|c}
 & x & y \\
\hline x & y & 1 \\
\hline y & 1 & x
\end{array}  $$

---

### Problem 12

Just as complex numbers may be viewed as combinations $a+bi$ where $a, b\in\mathbb{R}$ and $i$ satisfies the relation $i^{2}=-1$ (and commutes with $\mathbb{R}$), we may construct a ring $\mathbb{H}$ by considering linear combinations $a+bi+cj+dk$ where $a, b, c, d\in\mathbb{R}$ and $i, j, k$ commute with $\mathbb{R}$ and satisfy the following relations:
$$i^{2}=j^{2}=k^{2}=-1, \quad ij=-ji=k, \quad jk=-kj=i, \quad ki=-ik=j.$$
Addition in $\mathbb{H}$ is defined componentwise, while multiplication is defined by imposing distributivity and applying the relations.
1. Verify that this prescription does indeed define a ring.
2. Compute $(a+bi+cj+dk)(a-bi-cj-dk)$, where $a, b, c, d\in\mathbb{R}$.
3. Prove that $\mathbb{H}$ is a division ring.
Elements of $\mathbb{H}$ are called quaternions. Note that $Q_{8}:=\{\pm 1,\pm i,\pm j,\pm k\}$ forms a subgroup of the group of units of $\mathbb{H}$; it is a noncommutative group of order 8, called the quaternionic group.
4. List all subgroups of $Q_{8}$, and prove that they are all normal.
5. Prove that $Q_{8}, D_{8}$ are not isomorphic.
6. Prove that $Q_{8}$ admits the presentation $\langle x,y \mid x^{2}y^{-2}, y^{4}, xyx^{-1}y \rangle$.

##### Solution

1. No.
2. $$  \begin{align}  (a+bi+cj+dk)(a-bi-cj-dk)  & = a^{2}+b^{2}+c^{2}+d^{2}\\ &  +(-ab+ba-cd+dc)i\\ &  + (-ac+bd+ca-db)j\\ & +(-ad-bc+cb+da)k \\ & =  a^{2}+b^{2}+c^{2}+d^{2}\end{align}  $$
3. If $q\in \mathbb{H}$ is nonzero, $q\ne 0$, then $a\ne 0$ or $b\ne 0$ or $c\ne 0$ or $d\ne 0$, so $a^{2}+b^{2}+c^{2}+d^{2}\ne 0$. Then the multiplicative inverse (both-sided) of $q$ is given by $$  \frac{\bar{q}}{q \bar{q}} = \frac{a-bi-cj-dk}{a^{2}+b^{2}+c^{2}+d^{2}}.  $$
4. We list each cyclic subgroup of each individual element: $$  \begin{align} \langle 1 \rangle   & = \left\{ 1 \right\}\\ \langle -1 \rangle  & = \left\{ -1,1 \right\}\\ \langle i \rangle  & = \left\{ i, -1, -i, 1 \right\}\\ \langle j \rangle  & =\left\{ j,-1,-j,1 \right\}\\ \langle k \rangle  & = \left\{ k,-1,-k,1 \right\}\\ \langle -i \rangle  & = \langle -i, -1, i, 1 \rangle = \langle i \rangle \\ \langle -j \rangle  & = \langle j \rangle ,\quad \langle -k \rangle = \langle k \rangle .  \end{align}  $$
   Then clearly, $\langle 1,i \rangle$, $\langle -1,i \rangle$ are both just $\langle i \rangle$ and similar for $j,k$. Then each $-1$ commutes with every elemement so $\langle -1 \rangle$ is normal. $ij=j(-i)$, $ik=k(-i)$ and similar for all other elements, so $\langle i \rangle$ is normal, and similarly so are $\langle j \rangle$ and $\langle k \rangle$. Now, $$  \langle i,j \rangle = \left\{ \pm 1, \pm i,\pm j, \pm k \right\}=Q_{8}  $$
   so it is normal as well, and so are $\langle j,k \rangle$ and $\langle k,i \rangle$. Therefore all subgroups of $Q_{8}$ are given by $$  \begin{align} \langle 1 \rangle  & , \langle -1 \rangle \\ \langle i \rangle  & = \langle -i \rangle = \langle -1,i \rangle= \langle -1,-i \rangle   \\ \langle j \rangle  & = \langle -j \rangle = \langle -1,j \rangle= \langle -1,-j \rangle \\ \langle k \rangle  & = \langle -k \rangle = \langle -1,k \rangle = \langle -1,-k \rangle \\ \langle i,j \rangle  & = \langle j,k \rangle = \langle k,i \rangle  =\cdots = Q_{8}.    \end{align}    $$
   And all have been shown to be normal.
5. There is a unqie element $-1\in Q_{8}$ of order 2, whereas $s, rs,r^{2}s,r^{3}s$ are all of order 2 in $D_{8}$.
6. #d This is doable but I will wait for a better method than that I have now.


---

### Problem 13

Verify that the multiplication defined in $R[x]$ is associative.

##### Solution

The multiplication in $R[x]$ is defined as follows: if $p(x)=\sum a_{n}x^{n}$ and $q(x)=\sum b_{n}x^{n}$, then $$  pq(x) = \sum_{n\geq  0} \left( \sum_{k=0}^{n} a_{k}b_{n-k} \right)x^{n}.  $$
Then for $r(x)=\sum c_{n}x^{n}$, we see that $$ [p(qr)](x) = \sum_{n\geq 0} \left( \sum_{k=0}^{n} a_{k}\sum_{m=0}^{n-k} b_{m}c_{n-k-m} \right) x^{n} = \sum_{n\geq 0} \left( \sum_{i+j+k=n} a_{i}b_{j}c_{k}  \right) x^{n} . $$
The coefficients in the last expression are symmetric in $a,b,c$ hence associativity holds, and in fact shows that all permutations $$  p(qr),p(rq), (qr)p, (rq)p, q(pr),q(rp),(pr)q, (rp)q, r(pq),r(qp),(pq)r,(qp)r  $$
of multiplication are equal to $pqr$.

---

### Problem 14

Let $R$ be a ring, and let $f(x),g(x)\in R[x]$ be nonzero polynomials. Prove that $$\deg(f(x)+g(x))\le \max(\deg(f(x)),\deg(g(x))).$$
Assuming that $R$ is an integral domain, prove that $\deg(f(x)\cdot g(x))=\deg(f(x))+\deg(g(x))$.

##### Solution

Suppose the polynomials are given by $$  f(x)=\sum_{k=0}^{m} a_{k}x^{k}\quad \text{and}\quad g(x)=\sum_{k=0}^{n} b_{k}x^{k}, \quad a_{m},b_{n}\ne 0.  $$
Then the sum is given by $$  (f+g)(x) = \sum_{k=0}^{\max\left\{ m,n \right\}} (a_{k}+b_{k})x^{k},  $$
where for $k>m$, we define $a_{k}=0$ and for $k>n$, we define $b_{k}=0$. Then clearly, $$  \mathrm{deg}(f(x)+g(x)) \leq \max\left\{ m,n \right\}= \max \left\{ \mathrm{deg}(f(x)) , \mathrm{deg}(g(x))  \right\}.   $$

Suppose $R$ is an integral domain, and $f(x)=\sum a_{k}x^{k}$ and $g(x)=\sum b_{k}x^{k}$ with degrees $m$ and $n$ respectively. Then $$  f(x)g(x) = \sum_{k\geq 0} \left( \sum_{i=0}^{k} a_{i}b_{k-i} \right)x^{k}.   $$
Now, if $k> m+n$, then either $i>m$ or $k-i>n$, either way, $a_{i}b_{k-i}=0$ for all $i\leq k$. So the degree is at most $m+n$. Now, for $k=m+n$, we see that the only $i$ for which $a_{i}b_{k-i}\ne 0$ is $i=m$, with $a_{i}b_{k-i}=a_{m}b_{n}\ne 0$ since $R$ is an integral domain. Then $$  \sum_{i=0}^{m+n} a_{i}b_{m+n-i}= a_{m}b_{n}\ne 0.  $$
Therefore $\mathrm{deg}(f(x)g(x))\geq m+n$, so necessarily $$  \mathrm{deg}(f(x)g(x)) = \mathrm{deg}(f(x)) +\mathrm{deg}(g(x)) .  $$

---

### Problem 15

Prove that $R[x]$ is an integral domain if and only if $R$ is an integral domain.

##### Solution

($\quad\Longrightarrow\quad$) Suppose $R$ is an integral domain. And consider non-zero polynomials $f(x),g(x)\in R[x]$. Being non-zero, both have a defined degree, say $m$ and $n$. Suppose $$  f(x)=\sum_{k=0}^{m} a_{k}x^{k}\quad \text{and}\quad g(x)=\sum_{k=0}^{n} b_{k}x^{k}.  $$
Here $a_m\ne 0$ and $b_{n}\ne 0$. Then we see that $$  f(x)g(x) = \sum_{k=0}^{m+n} \left( \sum_{i=0}^{k} a_{i}b_{k-i} \right)x^{k},  $$
where the coefficient of $x^{m+n}$ is $a_{m}b_{n}\ne 0$. Therefore $f(x)g(x)\ne 0$, hence $R[x]$ is an integral domain.
($\quad\Longleftarrow\quad$) If $R[x]$ is an integral domain, any $r_{1},r_{2}\in R$ are polynomials in $R[x]$ with degree $0$, and if $r_{1},r_{2}\ne 0$ then they are non-zero polynomials, so $r_{1}r_{2}\ne 0$, and $r_{1}r_{2}\in R$. Therefore $R$ is also an integral domain.

---

### Problem 16

Let $R$ be a ring, and consider the ring of power series $R[[x]]$.
1. Prove that a power series $a_{0}+a_{1}x+a_{2}x^{2}+\cdots$ is a unit in $R[[x]]$ if and only if $a_{0}$ is a unit in $R$. What is the inverse of $1-x$ in $R[[x]]$?
2. Prove that $R[[x]]$ is an integral domain if and only if $R$ is.

##### Solution

1. ($\quad\Longrightarrow\quad$) Suppose $\sum a_{n}x^{n}$ is a unit with inverse $\sum b_{n}x^{n}$. Then we see that $$  \sum_{k=0}^{0} a_{k}b_{0-k} = a_{0}b_{0} = 1 = b_{0}a_{0} = \sum_{k=0}^{0} b_{k}a_{0-k}  $$
   So $a_{0}$ is a unit as well.
   ($\quad\Longleftarrow\quad$) Suppose $a_{0}$ has inverse $b_{0}\in R$. Then for all $n\in \mathbb{N}$, define $$  b_{n}\coloneqq -b_{0}\sum_{k=1}^{n} a_{k}b_{n-k}.  $$
   Then the coefficient of $x^{n}$ in the product is given by $$  \sum_{k=0}^{n} a_{k}b_{n-k} = a_{0}b_{n}+ \sum_{k=1}^{n} a_{k}b_{n-k} = -a_{0}b_{0}\sum_{k=1}^{n} a_{k}b_{n-k} + \sum_{k=1}^{n} a_{k}b_{n-k} = 0, \quad \forall n\in \mathbb{N}.  $$
   And the coefficient of $x^{0}$ is $a_{0}b_{0}=1$. Therefore indeed $\left( \sum a_{n}x^{n} \right)\left( \sum b_{n}x^{n} \right)=1$, the multiplicative unit in $R[[x]]$, constant polynomial $1$.
   The inverse of $1-x$ is given by $1+x+x^{2}+\cdots=\sum x^{n}$.
2. Suppose $R$ is an integral domain. Suppose $f(x),g(x)\in R[[x]]$, both nonzero, with $f(x)=\sum a_{n}x^{n}$ and $g(x)=\sum b_{n}x^{n}$. Then there are least $m,n\geq 0$ such that $a_{m}\ne 0$ and $b_{n}\ne 0$, by the well-ordering principle. Then we see that the coefficient of $x^{m+n}$ in $f(x)g(x)$ is given by $$  \sum_{k=0}^{m+n} a_{k}b_{m+n-k}.  $$
   Now if $k<m$ then $a_{k}=0$, and if $k>m$ then $m+n-k<n$, so $b_{m+n-k}=0$. So the sum is necessarily the only term $a_{m}b_{n}\ne 0$ since $R$ is an integral domain. Therefore, $f(x)g(x)$ is also a non-zero power series.
   Trivially again, if $R[[x]]$ is an integral domain, then any $r_{1},r_{2}\in R$ are constant power series. If $r_{1},r_{2}\ne 0$ then $r_{1}r_{2}\ne 0$ as well, so $R$ is an integral domain.

---

### Problem 17

Explain in what sense $R[x]$ agrees with the monoid ring $R[\mathbb{N}]$.

##### Solution

We take the following isomorphism: $\varphi: R[x]\to R[\mathbb{N}]$ given by $$  \varphi\left( \sum a_{n}x^{n} \right) \coloneqq \sum a_{n}\cdot n.  $$
It has an inverse $\psi:R[\mathbb{N}]\to R[x]$ given by $$  \psi\left( \sum a_{n}\cdot n \right) \coloneqq \sum a_{n}x^{n}.  $$
Both are homomoprhisms quite trivially:
- $$  \varphi\left( \sum a_{n}x^{n}+\sum b_{n}x^{n} \right)=\varphi\left( \sum (a_{n}+b_{n})x^{n} \right)= \sum (a_{n}+b_{n})\cdot n = \sum a_{n}\cdot n + \sum b_{n}\cdot n, $$
- $$  \psi \left( \sum a_{n}\cdot n + \sum b_{n}\cdot n \right) = \psi\left( \sum (a_{n}+b_{n})\cdot n \right)= \sum (a_{n}+b_{n})x^{n}= \sum a_{n}x^{n}+\sum b_{n}x^{n}.  $$
- $$  \begin{align} \varphi \left[ \left( \sum a_{n}x^{n} \right)\left( \sum b_{n}x^{n} \right) \right] &  = \varphi\left( \sum \left( \sum_{k=0}^{n} a_{k}b_{n-k} \right)x^{n} \right)\\ &  = \sum \left( \sum_{k+m=n} a_{k}b_{m}  \right) \cdot n = \left( \sum a_{n} \cdot n \right)\left( \sum b_{n}\cdot n \right). \end{align}  $$
- $$  \begin{align} \psi \left[ \left( \sum a_{n}\cdot n \right)\left( \sum b_{n}\cdot n \right) \right] &  = \psi\left( \sum \left( \sum_{k+m=n} a_{k}b_{m} \right)\cdot n \right)\\ &  = \sum \left( \sum_{k=0 }^{n} a_{k}b_{n-k}  \right) x^{n} = \left( \sum a_{n} x^{n} \right)\left( \sum b_{n}x^{n} \right). \end{align}  $$
- $$  \varphi(1\cdot 0) = x^{0}=1\quad \text{and}\quad \psi(1)=\psi(x^{0})= 1\cdot 0.  $$

Therefore $R[x]\cong R[\mathbb{N}]$. In fact, the isomorphism can be thought of as a "repackaging" of the monoid elements as exponents, i.e. powers of an indeterminate $x$.

---