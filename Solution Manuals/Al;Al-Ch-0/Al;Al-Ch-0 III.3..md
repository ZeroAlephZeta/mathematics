---
aliases:
  - Section 3
---
### Problem 1

Prove that the image of a ring homomorphism $\varphi:R\rightarrow S$ is a subring of $S$. What can you say about $\varphi$ if its image is an ideal of $S$? What can you say about $\varphi$ if its kernel is a subring of $R$?

##### Solution

A ring homomorphism is also a map of underlying Abelian groups, the image $\mathrm{im}(\varphi)$ is a subgroup of $S$. If $s_{1},s_{2}\in \mathrm{im}(\varphi)$, then there are $r_{1},r_{2}\in R$ such that $s_i=\varphi(r_{i})$. Then $s_{1}s_{2}=\varphi(r_{1}r_{2})\in \mathrm{im}(\varphi)$, so $\mathrm{im}(\varphi)$ is closed under multiplication. Moreover, $1_{S}\in \mathrm{im}(\varphi)$ since $1_{S}=\varphi(1_{R})$. Associativity and distributivity of multiplication come for free from $S$. Therefore $\mathrm{im}(\varphi)$ is a subring of $S$.

The image of an ideal is not necessarily an ideal of $S$, for example the image of $2\mathbb{Z}$ under $\mathbb{Z}\hookrightarrow\mathbb{Q}$. But if the map is surjective, then for any ideal $I\subseteq R$, $\varphi(I)$ is also an ideal of $S$, since it is a subgroup and for any $j\in\varphi(I)$ and $s\in S$, there are $i\in I$ and $r\in R$ such that $\varphi(r)=s$ and $\varphi(i)=j$. So we see that $$  js = \varphi(ir) \in\varphi(I) \quad \text{and}\quad sj=\varphi(ri) \in\varphi(I) ,  $$
making $\varphi(I)$ an ideal of $S$.

Ideals are subrings, only when it is the ring itself. If $\mathrm{ker}(\varphi)=R$ then $1_{S}=\varphi(1_{R})=0_{S}$, therefore $S$ must be the zero ring.

---

### Problem 2

Let $\varphi:R\rightarrow S$ be a ring homomorphism, and let $J$ be an ideal of $S$. Prove that $I=\varphi^{-1}(J)$ is an ideal of $R$.

##### Solution

Since $J\subseteq S$ is a subgroup, $\varphi ^{-1}(J)\subseteq R$ is also a subgroup. Let $r\in R$ and $i\in \varphi ^{-1}(J)$. Then $\varphi(ri)=\varphi(r)\varphi(i)\in J$, so $ri\in\varphi ^{-1}(J)$ and simillarly $ir\in\varphi ^{-1}(J)$. Therefore $\varphi ^{-1}(J)$ is an ideal of $R$.

---

### Problem 3

Let $\varphi:R\rightarrow S$ be a ring homomorphism, and let $J$ be an ideal of $R$.
- Show that $\varphi(J)$ need not be an ideal of $S$.
- Assume that $\varphi$ is surjective; then prove that $\varphi(J)$ is an ideal of $S$.
- Assume that $\varphi$ is surjective, and let $I=ker~\varphi;$ thus we may identify $S$ with $R/I.$ Let $\overline{J}=\varphi(J)$, an ideal of $R/I$ by the previous point. Prove that
$$ \frac{R/I}{\overline{J}}\cong\frac{R}{I+J}. $$

##### Solution

[[#Solution|First two parts]].

We have the two projection maps $$  R\overset{ \varphi }{ \twoheadrightarrow } \frac{R}{I}\overset{ \pi }{ \twoheadrightarrow } \frac{R /I}{\bar{J}}.  $$
We show that the kernel of the composition  is $I+J$. Indeed, the kernel is given by $$  \mathrm{ker}(\pi\circ \varphi) = (\pi\circ \varphi) ^{-1}\left\{ 0 \right\} = \varphi^{-1}(\mathrm{ker}(\pi)) = \varphi^{-1}(\bar{J}) .  $$
If $i+j\in I+J$, then $$\varphi(i+j)=\varphi(i)+\varphi(j)=\varphi(j)\in \bar{J},$$
so $i+j\in \varphi^{-1}(\bar{J})$, and $I+J\subseteq \varphi^{-1}(\bar{J})$. If $\varphi(r)\in \bar{J}$, then there is $j\in J$ such that $\varphi(r)=\varphi(j)$, so $r-j\in\varphi ^{-1}\left\{ 0 \right\}=I$, so $r\in I+J$, hence $\varphi ^{-1}(\bar{J})\subseteq I+J$. Therefore $\mathrm{ker}(\pi \circ\varphi)=I+J$. Since $\pi \circ\varphi$ is surjective, we conclude that $$  \frac{R}{I+J}\cong \frac{R /I}{\bar{J}}.  $$

---

### Problem 4

Let $R$ be a ring such that every subgroup of $(R,+)$ is in fact an ideal of $R$. Prove that $R\cong\mathbb{Z}/n\mathbb{Z}$, where $n$ is the characteristic of $R$.

##### Solution

Consider the subgroup $\langle 1 \rangle$. Since it is an ideal and contains the unit, $R=\langle 1 \rangle$. In the terminology of characteristics, $$  R = \langle 1 \rangle \cong \frac{\mathbb{Z}}{\mathrm{ord_{R}(1) \mathbb{Z} }}=\frac{\mathbb{Z}}{\mathrm{char}(R) \mathbb{Z}}.  $$

---

### Problem 5

Let $J$ be a two-sided ideal of the ring $\mathcal{M}_{n}(R)$ of $n\times n$ matrices over a ring $R$. Prove that a matrix $A\in\mathcal{M}_{n}(R)$ belongs to $J$ if and only if the matrices obtained by placing any entry of $A$ in any position, and 0 elsewhere, belong to $J$. Hint: Carefully contemplate the operation $$\begin{pmatrix}0&0&0\\ 0&0&0\\ 1&0&0\end{pmatrix}\begin{pmatrix}a&b&c\\ d&e&f\\ g&h&i\end{pmatrix}\begin{pmatrix}0&0&0\\ 1&0&0\\ 0&0&0\end{pmatrix}=\begin{pmatrix}0&0&0\\ 0&0&0\\ b&0&0\end{pmatrix}.$$

##### Solution

Let $A=(a_{ij})$, and let $E_{pq}$ be the matrix with $(p,q)$-th entry being $1$ and rest $0$. Then $AE_{pq}$ has $A_{*p}$ (the $p$-th column of $A$) as its $q$-th column and all other columns are $0$. And $E_{pq}A$ has $A_{q*}$ (the $q$-th row of $A$) as its $p$-th row, and all other rows are $0$. Therefore we see that $$  E_{pi}AE_{jq}=a_{ij}E_{pq},  $$
because the $q$-th column of $AE_{jq}$ is $A_{*j}$ while the rest is $0$, and so the $p$-th row of $E_{pi}AE_{jq}$ is $(AE_{jq})_{i*}$, and the rest is $0$. But the $i$-th row of $AE_{jq}$ only contains $a_{ij}$ at the $q$-th position. Therefore the $(p,q)$-th entry of $E_{p i}AE_{jq}$ is $a_{ij}$ and the rest is $0$.

Therefore if $A\in J$, then $E_{p i}AE_{jq}\in J$ as well, i.e. all rearrangements and deletions at any position of any matrix in $J$ also belongs to $J$.

---

### Problem 6

Let $J$ be a two-sided ideal of the ring $\mathcal{M}_{n}(R)$ of $n\times n$ matrices over a ring $R$, and let $I\subseteq R$ be the set of $(1,1)$ entries of matrices in $J$. Prove that $I$ is a two-sided ideal of $R$ and $J$ consists precisely of those matrices whose entries all belong to $I$.

##### Solution

If $i\in I$ where $i=a_{11}$ with $A=(a_{ij})$, then $E_{11}AE_{11}=iE_{11}\in J$. Then for all $r\in R$, we see that $$  (rE_{11}) (iE_{11}) =riE_{11}\in J\quad \text{and}\quad (iE_{11}) (rE_{11}) =irE_{11}\in J,  $$
and therefore $ir,ri\in I$. Moreover, $\pi_{11}:\mathcal{M}_{n}(R)\to R$ is a map of the Abelian groups, so $I=\pi_{11}(J)$ is a subgroup of $R$ as well, and therefore $I\subseteq R$ is an ideal.

Moreover, we want to show that $\pi_{ij}(J)=I$ for all $i,j\in \left\{ 1,\dots,n \right\}$. This is true because If $r=\pi_{ij}(A)$ for some $A\in J$, then $$  E_{1i}AE_{j1} = rE_{11},  $$
so $r\in I$, i.e. $\pi_{ij}(J)\subseteq I$. And of course if $r\in I$ then $\pi_{11}(A)=r$ for some $A\in J$. Then $$  \pi_{ij} (E_{i1}AE_{1j})=\pi_{ij}(rE_{ij}) =r\in \pi_{ij}(J) ,  $$
so $I\subseteq \pi_{ij}(J)$. Therefore we conclude that $\pi_{ij}(J)=I$. This means that all entries of matrices in $J$ are precisely from $I$, i.e. $J=\mathcal{M}_{n}(I)$.

---

### Problem 7

Let $R$ be a ring, and let $a\in R.$ Prove that $Ra$ is a left-ideal of $R$ and $aR$ is a right-ideal of $R$. Prove that $a$ is a left-, resp. right-, unit if and only if $R=aR,$ resp. $R=Ra$.

##### Solution

For $ra\in Ra$, $ar\in aR$, and $s\in R$, we see that $$  s(ra) =(sr)a\in Ra \quad \text{and}\quad (ar) s=a(rs) \in aR.  $$
Also, $aR$ and $Ra$ are subgroups of $R$, making them right and left ideals of $R$ respectively.

($\quad\Longleftarrow\quad$) If $a$ is a left-unit, then there is $b\in R$ with $ab=1$. Therefore we see that $$  r\in R\implies a(br) =r\in aR,  $$
so $R=aR$. Similarly, if $a$ is a right-unit then $R=Ra$.
($\quad\Longleftarrow\quad$) Suppose $R=aR$. Then there is $b\in R$ such that $ab=1$, so $a$ is a left-unit. Similarly if $R=Ra$ then $a$ is a right-unit.

---

### Problem 8

Prove that a ring $R$ is a division ring if and only if its only left-ideals and right-ideals are $\{0\}$ and $R$.
In particular, a commutative ring $R$ is a field if and only if the only ideals of $R$ are $\{0\}$ and $R$.

##### Solution

Note that $\left\{ 0 \right\}$ is an ideal in every ring.

($\quad\Longrightarrow\quad$) Consider any nonzero left-ideal $I\subseteq R$ and $a\in I\setminus \left\{ 0 \right\}$. Then for any $r\in R$ we have $r= (ra^{-1}) a\in I$, so $R=I$. Similarly, if $J$ is a nonzero right-ideal with $b\in J\setminus \left\{ 0 \right\}$ then for $s\in R$ we have $b(b ^{-1}s)=s\in J$, so $R=J$.
($\quad\Longleftarrow\quad$) Suppose $R$ is the only nonzero left-ideal and right-ideal of $R$. Let $a\in R\setminus \left\{ 0 \right\}$. Then $Ra$ is a left-ideal of $R$, hence $Ra=R$, so $a$ is right-unit, and $aR$ is a right-ideal of $R$, hence $aR=R$, so $a$ is a left-unit. Therefore every $a\in R\setminus \left\{ 0 \right\}$ is a unit, making $R$ a division ring.

---

### Problem 9

Counterpoint to [[#Problem 8|Exercise 3.8]]: It is not true that a ring $R$ is a division ring if and only if its only two-sided ideals are $\{0\}$ and $R$. A nonzero ring with this property is said to be simple; by Exercise 3.8, fields are the only simple commutative rings.

Prove that $\mathcal{M}_{n}(\mathbb{R})$ is simple.

##### Solution

If $\mathcal{M}_{n}(\mathbb{R})$ has an ideal $J$, [[#Problem 6|then]] there is an ideal $I$ of $\mathbb{R}$ such that $J=\mathcal{M}_{n}(I)$. But the only ideals of $\mathbb{R}$ are $\left\{ 0 \right\}$ and $\mathbb{R}$, so $J$ can only be $\mathcal{M}_{n}\left\{ 0 \right\}=\left\{ 0 \right\}$ or $\mathcal{M}_{n}(\mathbb{R})$. Therefore $\mathcal{M}_{n}(\mathbb{R})$ is simple.

---

### Problem 10

Let $\varphi:k\rightarrow R$ a ring homomorphism, where $k$ is a field and $R$ is a nonzero ring. Prove that $\varphi$ is injective.

##### Solution

We know that $\mathrm{ker}(\varphi)$ is a proper ideal of $k$ since $R\ne \left\{ 0 \right\}$. Therefore $\mathrm{ker}(\varphi)=\left\{ 0 \right\}$, hence $\varphi$ is injective.

---

### Problem 11

Let $R$ be a ring containing $\mathbb{C}$ as a subring. Prove that there are no ring homomorphisms $R\rightarrow\mathbb{R}$.

##### Solution

We show that there is no homomorphism $\varphi:\mathbb{C}\to \mathbb{R}$. Indeed, if there was one, it will have a trivial kernel and will be injective. But we see that since $\varphi(i)^{4}=1$, we see that $\varphi(i)=\pm 1$, so $\varphi(-1)=\varphi(1)=1$. ($\rightarrow\leftarrow$)

If $\mathbb{C}\hookrightarrow R$ is a subring then any map $R\to \mathbb{R}$ gives, by composition, a map $\mathbb{C}\to \mathbb{R}$. Therefore no such map $R\to \mathbb{R}$ can exist.

---

### Problem 12

Let $R$ be a commutative ring. Prove that the set of nilpotent elements of $R$ is an ideal of $R$. Find a noncommutative ring in which the set of nilpotent elements is not an ideal.

##### Solution

Denote by $\mathfrak{N}\subseteq R$ the set of nilpotent elements of $R$. If $a,b\in \mathfrak{N}$ have index $m$ and $n$ respectively, then $$  \begin{align} (a-b)^{m+n-1} & = \sum_{i+j=m+n-1} \binom{m+n-1}{j} a^{i}(-b) ^{j} \\ & = \sum_{\stackrel{i+j=m+n-1}{i\geq m}  }\binom{m+n-1}{j}a^{i}(-b) ^{j} + \sum_{\stackrel{i+j=m+n-1} {j\geq n} } \binom{m+n-1}{j}a^{i}(-b) ^{j}\\ & = 0 +0=0.  \end{align}    $$
Therefore $\mathfrak{N}$ is a subgroup of $R$. Also, if $a\in \mathfrak{N}$ has index $n$ and $r\in R$ then $(ar)^{n}=a^{n}r^{n}=0$, so $ar\in \mathfrak{N}$. Therefore $\mathfrak{N}\subseteq R$ is an ideal, called the *nilradical* of $R$.

---

### Problem 13

Let $R$ be a commutative ring, and let $N$ be its nilradical (cf. Exercise 3.12). Prove that $R/N$ contains no nonzero nilpotent elements.

##### Solution

If $[a]\in R /N$ is nilpotent with index $n$, then for any $a\in[a]$ we see that $a^{n}\in N$, so $a\in N$, i.e. $[a]=0$. Therefore $R /N$ has no nonzero nilpotents.

---

### Problem 14

Prove that the characteristic of an integral domain is either 0 or a prime integer. Do you know any ring of characteristic 1?

##### Solution

If an integral domain $R$ has nonzero characteristic $n$, then we have an injection $$  \mathbb{Z} /n\mathbb{Z}\hookrightarrow R\quad \text{given by}\quad 1\mapsto 1.  $$
If $n$ is not prime then $\mathbb{Z} /n\mathbb{Z}$ has zerodivisors, whose images are also zerodivisors in $R$. Therefore $n$ has to be a prime.

The zero ring has characteristic $1$.

---

### Problem 15

A ring $R$ is Boolean if $a^{2}=a$ for all $a\in R$. Prove that $\mathcal{P}(S)$ is Boolean, for every set $S$. Prove that every Boolean ring is commutative, and has characteristic 2. Prove that if an integral domain $R$ is Boolean, then $R\cong\mathbb{Z}/2\mathbb{Z}$.

##### Solution

The power set ring $\mathcal{P}(S)$ with $\cap$ as multipliation is Boolean since $A\cap A=A$ for all $A\in \mathcal{P}(S)$ for any set $S$.

First we show that a nonzero Boolean ring $R$ has characteristic 2. Notice that $$  a = a^{2}=(-a) ^{2}=-a,  $$
so $a+a=0$ for all $a\in R$, and $\mathrm{char}(R)=2$. Now we show that it is commutative. We see that $$  \forall x,y\in R,\quad 0=(x+y) ^{2}-(x+y) = x^{2}+xy+yx+y^{2}-x -y = xy+yx = xy-yx,     $$
so $xy=yx$ for all $x,y\in R$, and we see that $R$ is commutative.

Let $R$ be a Boolean ring. We see that $a(a-1)=0$ for all $a\in R$. Since $R$ is an integral domain, we conclude that $a=0$ or $a=1$, so $R\cong\mathbb{Z}/2\mathbb{Z}$.

---

### Problem 16

Let $S$ be a set and $T\subset S$ a subset. Prove that the subsets of $S$ contained in $T$ form an ideal of the power set ring $\mathcal{P}(S)$. Prove that if $S$ is finite, then every ideal of $\mathcal{P}(S)$ is of this form. For $S$ infinite, find an ideal of $\mathcal{P}(S)$ that is not of this form.

##### Solution

Since $\mathcal{P}(T)=T\mathcal{P}(S)=\left\{ T\cap A\mid A\in \mathcal{P}(S) \right\}$, it is the ideal generated by $T$. If we have an ideal $I\subseteq \mathcal{P}(S)$, consider $X\coloneqq \bigcup I$. Since $S$ is finite, so is $I$, hence this union can be written as a finite expression in $\Delta,\cap$, hence $X\in I$, and we see that $A\in I$ if and only if $A\subseteq X$, i.e. $A\in  \mathcal{P}(X)$. Therefore $I=\mathcal{P}(X)$.

Suppose $S$ is an infinite set. Then consider $\mathcal{P}^{0}(S)$, the collection of all finite subsets of $S$. This is an ideal since it is closed under symmetric difference and the intersection of any set with a finite set is also finite. But $\mathcal{P}^{0}(S)$ is not a power set since it has no greatest element.

---

### Problem 17

Let $I, J$ be ideals of a ring $R$. State and prove a precise result relating the ideals $(I+J)/I$ of $R/I$ and $J/(I\cap J)$ of $R/(I\cap J)$.

##### Solution

#d

---