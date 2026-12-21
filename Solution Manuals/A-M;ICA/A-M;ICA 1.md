---
aliases:
  - Chapter 1
  - Rings and Ideals
---
### Problem 1

Let $x$ be a nilpotent element of a ring $A$. Show that $1 + x$ is a unit of $A$. Deduce that the sum of a nilpotent element and a unit is a unit.

##### Solution

If $x^{n+1}=0$, then $(1+x)(1-x+\dots+(-1)^{n}x^{n})=1$, therefore $1+x$ is a unit. If $u\in A^{\times}$ and $x\in \mathfrak{N}_{A}$, and $x^{n+1}=0$, we have $$  (u+x) (u^{-1}-u^{-2 }x+\dots +(-1) ^{n}u^{-n-1}x^{n})=1,   $$
therefore $u+x\in A^{\times}$.

---

### Problem 2

Let $A$ be a ring and let $A[x]$ be the ring of polynomials in an indeterminate $x$, with coefficients in $A$. Let $f = a_0 + a_1 x + \cdots + a_n x^n \in A[x]$. Prove that
1. $f$ is a unit in $A[x]$ if and only if $a_0$ is a unit in $A$ and $a_1, \ldots, a_n$ are nilpotent. 
2. $f$ is nilpotent if and only if $a_0, a_1, \ldots, a_n$ are nilpotent.
3. $f$ is a zero-divisor if and only if there exists $a \neq 0$ in $A$ such that $af = 0$.
4. $f$ is said to be primitive if $(a_0, a_1, \ldots, a_n) = (1)$. Prove that if $f, g \in A[x]$, then $fg$ is primitive if and only if $f$ and $g$ are primitive.

##### Solution

1. ($\quad\Longrightarrow\quad$) If $A$ is an integral domain then the only units are constants, since if $\operatorname{deg}(f)=m>0$ and $f$ is a unit, with $g=b_{n}x^{n}+\cdots$ such that $fg=1$, then $a_{m}b_{n}=0$. ($\rightarrow\leftarrow$)
   For any prime $\mathfrak{p}\subseteq A$, the image of $f$ under $A[x]\twoheadrightarrow(A /\mathfrak{p})[x]$ is also a unit, hence $a_{1},\dots,a_{n}\in \mathfrak{p}$, for all primes $\mathfrak{p}$, hence $a_{1},\dots,a_{n}\in \mathfrak{N}_{A}$. Also $a_{0}$ is a unit since $a_{0}b_{0}=1$.
   ($\quad\Longleftarrow\quad$) If $a_{1},\dots,a_{n}\in \mathfrak{N}_{A}$, then $a_{k}x^{k}\in \mathfrak{N}_{A[x]}$ for all $k>0$. Therefore $f-a_{0}\in \mathfrak{N}_{A[x]}$. Therefore $f\in A[x]^{\times}$.
2. ($\quad\Longrightarrow\quad$) If $f$ is nilpotent then $a_{0}$ is nilpotent, and then $(f-a_{0}) /x$ is also nilpotent, so $a_{1}$ is nilpotent, and eventually we see that $a_{0},\dots,a_{n}\in \mathfrak{N}_{A}$.
   ($\quad\Longleftarrow\quad$) If $a_{0},\dots,a_{n}\in \mathfrak{N}_{A}$, then $a_{k}x^{k}\in \mathfrak{N}_{A[x]}$ for all $k\geq 0$. Therefore the sum $f=\sum a_{k}x^{k}\in \mathfrak{N}_{A[x]}$.
3. See [[Al;Al-Ch-0 III.4.#Problem 9|this]]. 
4. If $(a_{0},\dots,a_{n})\ne A$ then there is some maximal ideal containing all $a_{i}$, and no maximal ideal contain $A$, so we see that a $f\in A[x]$ is primitive if and only if no maximal ideal contains all of its coefficients, i.e. $\pi_{\mathfrak{m}}(f)\ne 0$ for all $\pi_{\mathfrak{m}}:A[x]\twoheadrightarrow (A /\mathfrak{m})[x]$ with $\mathfrak{m}\subseteq A$ maximal. Now we see that for all $\mathfrak{m}\subseteq A$ maximal, $\pi_{\mathfrak{m}}(fg)=\pi_{\mathfrak{m}}(f)\pi_{\mathfrak{m}}(g)\ne 0$ if and only if $\pi_{\mathfrak{m}}(f)\ne 0$ and $\pi_{\mathfrak{m}}(g)\ne 0$, since every field is an integral domain. Therefore $fg$ is primitive if and only if $f$ and $g$ are primitive.

---

### Problem 3

Generalize the results of [[#Problem 2|Exercise 2]] to a polynomial ring $A[x_1, \ldots, x_r]$ in several indeterminates.

##### Solution

We consider the following generalisations:
1. A polynomial $f\in A[x_{1},\dots,x_{r}]$ is a unit if and only if the constant coefficient is a unit and all other coefficients are nilpotent.
2. A polynomial $f\in A[x_{1},\dots,x_{r}]$ is nilpotent if and only if all coefficients of $f$ are nilpotent.
3. A polynomial $f\in A[x_{1},\dots,x_{r}]$ is a zerodivisor if and only if there is $a\in A$ such that $af=0$.
4. We say $f\in A[x_{1},\dots,x_{r}]$ is primitive if and only if $A$ is the smallest ideal containing all coefficients of $f$. Under this definition, $fg$ is primitive if and only if $f$ and $g$ are both primitive.

*Proofs.* We proceed by induction on $r$. The common base case is [[#Problem 2|exercise 2]].
1. ($\quad\Longrightarrow\quad$) Suppose $f=\sum p_{k}x_{r}^{k}\in A[x_{1},\dots,x_{r}]=A[x_{1},\dots,x_{r-1}][x_{r}]$ is a unit, where $p_{k}\in A[x_{1},\dots,x_{r-1}]$. Then we know that $p_{k}$ is nilpotent for all $k>0$ and $p_{0}$ is a unit. By induction hypothesis, Only the constant coefficient of $p_{0}$ is a unit (which is the constant coefficient of $f$) and all other coeffiicients of all $p_{k}$ are nilpotent.
   ($\quad\Longleftarrow\quad$) Suppose the constant coefficient of $f$ is a unit and rest are nilpotent. Then if we write $f=\sum p_{k}x_{r}^{k}$ where $p_{k}\in A[x_{1},\dots,x_{r-1}]$, then $p_{0}$ is a unit and $p_{k}$ is nilpotent for all $k>0$.
2. ($\quad\Longrightarrow\quad$) Suppose $f=\sum p_{k}x_{r}^{k}$ is nilpotent. Then every $p_{k}$ is nilpotent. By the induction hypothesis, all coefficients of $f$ are nilpotent.
   ($\quad\Longleftarrow\quad$) Suppose all coefficients of $f$ are nilpotent. If we write $f=\sum p_{k}x^{k}_{r}$ where $p_{k}\in A[x_{1},\dots,x_{r-1}]$, then we see that all coefficients of all $p_{k}$ are nilpotent, hence all $p_{k}$ are nilpotent by induction hypothesis, so $f$ is nilpotent.
3. A polynomial $f=\sum p_{k}x_{r}^{k}$ is a zerodivisor if and only if $p_{k}$ are zerodivisors for every $k$, hence all coefficients of $f$ are zerodivisors by induction hypothesis, and taking their product, we find $a\in A$ such that $af=0$.
4. A polynomial is primitive if and only if $\pi_{\mathfrak{m}}(f)$ is nonzero for $\pi_{\mathfrak{m}}: A[x_{1},\dots,x_{r}]\twoheadrightarrow(A /\mathfrak{m})[x_{1},\dots,x_{r}]$ for all $\mathfrak{m}\subseteq A$ maximal. And $\pi_{\mathfrak{m}}(fg)=\pi_{\mathfrak{m}}(f)\pi_{\mathfrak{m}}(g)$.

---

### Problem 4

In the ring $A[x]$, the Jacobson radical is equal to the nilradical.

##### Solution

We need to show that $\mathfrak{R}_{A[x]}\subseteq \mathfrak{N}_{A[x]}$. If $1+xf$ is an unit then we see that all coefficients of $f$ are nilpotents, and therefore $f$ is also nilpotent.

---

### Problem 5

Let $A$ be a ring and let $A[[x]]$ be the ring of formal power series $\displaystyle{  f(x)= \sum_{n=0}^{\infty} a_n x^n   }$ with coefficients in $A$. Show that
1. $f$ is a unit in $A[[x]] \iff a_0$ is a unit in $A$.
2. If $f$ is nilpotent, then $a_n$ is nilpotent for all $n \ge 0$. Is the converse true? (See Chapter 7, Exercise 2.)
3. $f$ belongs to the Jacobson radical of $A[[x]] \iff a_0$ belongs to the Jacobson radical of $A$.
4. The contraction of a maximal ideal $\mathfrak{m}$ of $A[[x]]$ is a maximal ideal of $A$, and $\mathfrak{m}$ is generated by $\mathfrak{m}^\mathrm{c}$ and $x$.
5. Every prime ideal of $A$ is the contraction of a prime ideal of $A[[x]]$.

##### Solution

1. If $fg=1$, with $f=\sum a_{k}x^{k}$ and $g=\sum b_{k}x^{k}$, then $a_{0}b_{0}=1$. If $a_{0}b_{0}=1$, then we proceed by induction. Having defined $b_{k}$ for $k\geq 0$, we define $$  b_{k+1}\coloneqq -b_{0} \sum_{i=0}^{k} a_{k-i+1} b_{i}.  $$
   Then defining $g(x)\coloneqq\sum b_{k}x^{k}$, we see that $fg=1$.
2. If some $a_{k}$ is not nilpotent then there is prime $\mathfrak{p}\subseteq A$ such that $a_{k}\not\in \mathfrak{p}$, so $\pi(a_{k})\ne 0$ under $\pi: A\twoheadrightarrow A /\mathfrak{p}$, so we see that $\tilde{\pi}(f)\ne 0$ with $\tilde{\pi}: A[[x]]\twoheadrightarrow(A /\mathfrak{p})[[x]]$, which means $f$ is not nilpotent in $A[[x]]$. #d 
3. If $f\in \mathfrak{R}_{A[[x]]}$, then $1+af$ is a unit for all $a\in A$, hence $1+aa_{0}$ is a unit for all $a\in A$, hence $a_{0}\in \mathfrak{R}_{A}$. If $a_{0}\in \mathfrak{R}_{A}$ then consider $1+(b_{0}+xg)f$ with $g\in A[[x]]$. The constant term is $1+b_{0}a_{0}$ which is a unit, hence $1+(b_{0}+xg)f$ is a unit, and every element of $A[[x]]$ is of the form $b_{0}+xg$ with $g\in A[[x]]$.
4. If $\mathfrak{p}\subseteq A$ is prime then $\mathfrak{p}A[[x]]+(x)$ is also prime in $A[[x]]$, since $$  \frac{A[[x] ]}{\mathfrak{p}A[[x] ]+(x)  } \cong \frac{A}{\mathfrak{p}}   $$
   is an integral domain. And the contraction of $\mathfrak{p}A[[x]]+(x)$ to $A$ is $\mathfrak{p}$.

---

### Problem 6

A ring $A$ is such that every ideal not contained in the nilradical contains a non-zero idempotent (that is, an element $e$ such that $e^2 = e \neq 0$). Prove that the nilradical and Jacobson radical of $A$ are equal.

##### Solution

Suppose for the sake of contradiction that there is $x\in A$ such that $x$ is not nilpotent but $1-xy\in A^{\times}$ for all $y\in A$. Then $(x)\not\subseteq \mathfrak{N}_{A}$, so there is $z\in A$ such that $(xz)^{2}=xz$, so $$  1-xz=1-(xz) ^{2}=(1-xz) (1+xz) \implies xz=-1\ne 1=(xz) ^{2},   $$
which is impossible. ($\rightarrow\leftarrow$)

---

### Problem 7

Let $A$ be a ring in which every element $x$ satisfies $x^n = x$ for some $n > 1$ (depending on $x$). Show that every prime ideal in $A$ is maximal.

##### Solution

Suppose $\mathfrak{p}\subseteq A$ is prime. Then for all $x\in A /\mathfrak{p}$ there is $n\in \mathbb{N}$ such that $x^{n}=x$, i.e. $x(x^{n-1}-1)=0$. Since $A/\mathfrak{p}$ is integral, either $x=0$ or $x^{n-1}=1$, i.e. $x$ is a unit. Therefore every nonzero element of $A /\mathfrak{p}$ is a unit, making it a field. Therefore $\mathfrak{p}$ is maximal.

---

### Problem 8

Let $A$ be a ring $\neq 0$. Show that the set of prime ideals of $A$ has minimal elements with respect to inclusion.

##### Solution

Take any chain $P\subseteq \operatorname{Spec}A$. We claim that $xy\in \bigcap P$, then for every $\mathfrak{p}\in P$, either $x\in \mathfrak{p}$ or $y\in \mathfrak{p}$. Suppose for the sake of contradiction that $x,y\not\in \bigcap P$. Then there are $\mathfrak{p},\mathfrak{q}\in P$ such that $x\not\in \mathfrak{p}$ and $y\not\in \mathfrak{q}$. If $\mathfrak{p}\subseteq \mathfrak{q}$ then $x,y\not\in \mathfrak{p}$ and if $\mathfrak{q}\subseteq \mathfrak{p}$ then $x,y\not\in \mathfrak{q}$. ($\rightarrow\leftarrow$)

---

### Problem 9

Let $\mathfrak{a}$ be an ideal $\neq (1)$ in a ring $A$. Show that $\mathfrak{a} = r(\mathfrak{a}) \iff \mathfrak{a}$ is an intersection of prime ideals.

##### Solution

Suppose $\mathfrak{a}=\sqrt{ a }$. Let $\pi: A\twoheadrightarrow A/\mathfrak{a}$ be the projection. Then we see that $$  \mathfrak{a} = \sqrt{ a } = \pi ^{-1}\mathfrak{N}_{A /\mathfrak{a}} = \pi ^{-1}\bigcap \operatorname{Spec} A /\mathfrak{a} = \bigcap _{\mathfrak{p}\in \operatorname{Spec} A /\mathfrak{a} } \pi ^{-1}(\mathfrak{p}) ,   $$
where every $\pi ^{-1}\mathfrak{p}$ is prime in $A$.

---

### Problem 10

Let $A$ be a ring, $\mathfrak{N}$ its nilradical. Show that the following are equivalent:
1. $A$ has exactly one prime ideal;
2. every element of $A$ is either a unit or nilpotent;
3. $A/\mathfrak{N}$ is a field.

##### Solution

Let $\pi: A\twoheadrightarrow A /\mathfrak{N}$ be the projection.

($1\Rightarrow 3$) If $A$ has only one prime ideal then that is the only maximal ideal. Also, since $\mathfrak{N}$ is the intersection of all primes, we see that $\mathfrak{N}$ is that unique prime, hence $A /\mathfrak{N}$ is a field.
($3\Rightarrow 2$) If $A /\mathfrak{N}$ is a field, then $\pi(x)$ is a unit for any $x\not\in \mathfrak{N}$, i.e. there is $y\in A$ such that $\pi(xy)=1$, i.e. $1-xy\in \mathfrak{N}$. Therefore $xy=1-(1-xy)$ is a unit, hence $x$ is a unit. Therefore $A=\mathfrak{N}\sqcup A^{\times}$.
($2\Rightarrow 1$) We see that $A\setminus A^{\times}=\mathfrak{N}$ is an ideal. Therefore $\mathfrak{N}$ is maximal, hence it is necessarily the unique prime.

---

### Problem 11

A ring $A$ is Boolean if $x^2 = x$ for all $x \in A$. In a Boolean ring $A$, show that
1. $2x = 0$ for all $x \in A$;
2. every prime ideal $\mathfrak{p}$ is maximal, and $A/\mathfrak{p}$ is a field with two elements;
3. every finitely generated ideal in $A$ is principal.

##### Solution

1. We see that $$ 2x= x+x = x^{2}+x=(-x) ^{2}-(-x) = 0 . $$
2. Suppose $\mathfrak{p}\subseteq A$ is prime. Then $A /\mathfrak{p}$ is integral and Boolean. Therefore $x\in A /\mathfrak{p}$ implies $x(x-1)=0$ so $x=0$ or $x=1$. Therefore $A /\mathfrak{p}=\mathbb{F}_{2}$. Therefore $\mathfrak{p}$ is maximal.
3. #d

---

### Problem 12

A local ring contains no idempotent $\neq 0, 1$.

##### Solution

Let $A$ be local with $\mathfrak{m}\subseteq A$ maximal. Then $A^{\times}=\mathfrak{m}^\mathrm{c}$. If $x\ne 1$ is idempotent, then $x\not\in A^{\times}$, so $x\in \mathfrak{m}$. Then we see that $1-x\not\in \mathfrak{m}$ (as $\mathfrak{m}\ne A$) so $1-x$ is a unit and idempotent, so $1-x=1$, i.e. $x=0$.

---

### Problem 13

Let $K$ be a field and let $\Sigma$ be the set of all irreducible monic polynomials $f$ in one indeterminate with coefficients in $K$. Let $A$ be the polynomial ring over $K$ generated by indeterminates $x_f$, one for each $f \in \Sigma$. Let $\mathfrak{a}$ be the ideal of $A$ generated by the polynomials $f(x_f)$ for all $f \in \Sigma$. Show that $\mathfrak{a} \neq (1)$.

Let $\mathfrak{m}$ be a maximal ideal of $A$ containing $\mathfrak{a}$, and let $K_1 = A/\mathfrak{m}$. Then $K_1$ is an extension field of $K$ in which each $f \in \Sigma$ has a root. Repeat the construction with $K_1$ in place of $K$, obtaining a field $K_2$, and so on. Let $L = \bigcup_{n=1}^{\infty} K_n$. Then $L$ is a field in which each $f \in \Sigma$ splits completely into linear factors. Let $\bar{K}$ be the set of all elements of $L$ which are algebraic over $K$. Then $\bar{K}$ is an algebraic closure of $K$.

##### Solution

#d

---

### Problem 14

In a ring $A$, let $\Sigma$ be the set of all ideals in which every element is a zero-divisor. Show that the set $\Sigma$ has maximal elements and that every maximal element of $\Sigma$ is a prime ideal. Hence the set of zero-divisors in $A$ is a union of prime ideals.

##### Solution

Let $Z\subseteq A$ be the set of zero-divisors of $A$. The complement $Z^\mathrm{c}$ is a multiplicative subset of $A$, since $1$ is not a zerodivisor, and if $xy\in Z$ then there is some $z\in A$ such that $xyz=0$. So either $x(yz)=0$ where $yz\ne 0$ or $yz=0$, so $x\in Z$ or $y\in Z$.

[[SL;Alg 2#Problem 1|Therefore]] the maximal ideal contained in $Z$ is prime. Let $x\in Z$. Then $(x)\subseteq Z$ and is contained in some maximal element in $\Sigma$. So there is some prime $\mathfrak{p}\subseteq Z$ such that $x\in \mathfrak{p}$. Therefore $Z=\bigcup P$ such that $P\subseteq \operatorname{Spec} A$.

---

### Problem 15

Let $A$ be a ring and let $X$ be the set of all prime ideals of $A$. For each subset $E$ of $A$, let $V(E)$ denote the set of all prime ideals of $A$ which contain $E$. Prove that
1. If $\mathfrak{a}$ is the ideal generated by $E$, then $V(E) = V(\mathfrak{a}) = V(r(\mathfrak{a}))$.
2. $V(0) = X$, $V(1) = \emptyset$.
3. If $(E_i)_{i \in I}$ is any family of subsets of $A$, then $$V\left(\bigcup_{i \in I} E_i\right) = \bigcap_{i \in I} V(E_i).$$
4. $V(\mathfrak{a} \cap \mathfrak{b}) = V(\mathfrak{a}\mathfrak{b}) = V(\mathfrak{a}) \cup V(\mathfrak{b})$ for any ideals $\mathfrak{a}, \mathfrak{b}$ of $A$.

These results show that the sets $V(E)$ satisfy the axioms for closed sets in a topological space. The resulting topology is called the Zariski topology. The topological space $X$ is called the prime spectrum of $A$, and is written $\operatorname{Spec}(A)$.

##### Solution

1. If a prime $\mathfrak{p}\subseteq A$ contains $E$ then (being an ideal) $\mathfrak{p}$ contains $\mathfrak{a}\coloneqq(E)$. Also, since $\mathfrak{p}$ is prime, we see that $\mathfrak{p}$ also contains $\sqrt{ \mathfrak{a} }$. If a prime $\mathfrak{p}$ contains $\sqrt{ \mathfrak{a} }$ then $E\subseteq \mathfrak{p}$ as well. Therefore $$  V(E) =V(\mathfrak{a}) =V(\sqrt{ a }) .    $$
2. Every prime ideal contains $0$, so $V(0)=X\coloneqq\operatorname{Spec}(A)$. Prime ideals are necessarily proper, hence do not contain $1$, so $V(1)=\emptyset$.
3. Suppose $\mathfrak{p}\in V\left( \bigcup E_{i} \right)$. Then $E_{i}\subseteq \mathfrak{p}$ i.e. $\mathfrak{p}\in V(E_{i})$ for all $i\in I$. So $V\left( \bigcup E_{i} \right)\subseteq \bigcap V(E_{i})$. If $\mathfrak{p}\in \bigcap V(E_{i})$ then $E_{i}\subseteq \mathfrak{p}$ for all $i\in I$, so $\bigcup E_{i}\subseteq \mathfrak{p}$, hence $\mathfrak{p}\in V\left( \bigcup E_{i} \right)$.
4. We know that $$  V(\mathfrak{a}\cap \mathfrak{b}) = V(\sqrt{ \mathfrak{a}\cap \mathfrak{b} }) =V(\sqrt{ \mathfrak{a}\mathfrak{b} })  = V(\mathfrak{a}\mathfrak{b}) .  $$
   Suppose $\mathfrak{p}\in V(\mathfrak{a}\cap \mathfrak{b})$. Then $\mathfrak{a}\cap \mathfrak{b}\subseteq \mathfrak{p}$, so either $\mathfrak{a}\subseteq \mathfrak{p}$ or $\mathfrak{b}\subseteq \mathfrak{p}$, so $\mathfrak{p}\in V(\mathfrak{a})\cup V(\mathfrak{b})$.

---

### Problem 16

Draw pictures of $\operatorname{Spec}\mathbb{Z}$, $\operatorname{Spec}\mathbb{R}$, $\operatorname{Spec}\mathbb{C}[x]$, $\operatorname{Spec}\mathbb{R}[x]$, $\operatorname{Spec}\mathbb{Z}[x]$.

##### Solution



---

### Problem 17

For each $f \in A$, let $X_f$ denote the complement of $V(f)$ in $X = \operatorname{Spec}(A)$. The sets $X_f$ are open. Show that they form a basis of open sets for the Zariski topology, and that

1. $X_f \cap X_g = X_{fg}$;
2. $X_f = \emptyset \iff f$ is nilpotent;
3. $X_f = X \iff f$ is a unit;
4. $X_f = X_g \iff r((f)) = r((g))$;
5. $X$ is quasi-compact (that is, every open covering of $X$ has a finite subcovering).
6. More generally, each $X_f$ is quasi-compact.
7. An open subset of $X$ is quasi-compact if and only if it is a finite union of sets $X_f$.

The sets $X_f$ are called basic open sets of $X = \operatorname{Spec}(A)$.

\[To prove (5), remark that it is enough to consider a covering of $X$ by basic open sets $X_{f_i}$ ($i \in I$). Show that the $f_i$ generate the unit ideal and hence that there is an equation of the form $$1 = \sum_{i \in J} g_i f_i \qquad (g_i \in A)$$
where $J$ is some finite subset of $I$. Then the $X_{f_i}$ ($i \in J$) cover $X$.\]

##### Solution



---

### Problem 18

For psychological reasons it is sometimes convenient to denote a prime ideal of $A$ by a letter such as $x$ or $y$ when thinking of it as a point of $X = \operatorname{Spec}(A)$. When thinking of $x$ as a prime ideal of $A$, we denote it by $\mathfrak{p}_x$ (logically, of course, it is the same thing). Show that
1. the set $\{x\}$ is closed (we say that $x$ is a "closed point") in $\operatorname{Spec}(A) \iff \mathfrak{p}_x$ is maximal;
2. $\overline{\{x\}} = V(\mathfrak{p}_x)$;
3. $y \in \overline{\{x\}} \iff \mathfrak{p}_x \subseteq \mathfrak{p}_y$;
4. $X$ is a $T_0$-space (this means that if $x, y$ are distinct points of $X$, then either there is a neighborhood of $x$ which does not contain $y$, or else there is a neighborhood of $y$ which does not contain $x$).

##### Solution

---

### Problem 19

A topological space $X$ is said to be irreducible if $X \neq \emptyset$ and if every pair of non-empty open sets in $X$ intersect, or equivalently if every non-empty open set is dense in $X$. Show that $\operatorname{Spec}(A)$ is irreducible if and only if the nilradical of $A$ is a prime ideal.

##### Solution

---

### Problem 20

Let $X$ be a topological space.
1. If $Y$ is an irreducible (Exercise 19) subspace of $X$, then the closure $\overline{Y}$ of $Y$ in $X$ is irreducible.
2. Every irreducible subspace of $X$ is contained in a maximal irreducible subspace.
3. The maximal irreducible subspaces of $X$ are closed and cover $X$. They are called the irreducible components of $X$. What are the irreducible components of a Hausdorff space?
4. If $A$ is a ring and $X = \operatorname{Spec}(A)$, then the irreducible components of $X$ are the closed sets $V(\mathfrak{p})$, where $\mathfrak{p}$ is a minimal prime ideal of $A$ (Exercise 8).

##### Solution

---

### Problem 21

Let $\phi: A \to B$ be a ring homomorphism. Let $X = \operatorname{Spec}(A)$ and $Y = \operatorname{Spec}(B)$. If $\mathfrak{q} \in Y$ then $\phi^{-1}(\mathfrak{q})$ is a prime ideal of $A$, i.e., a point of $X$. Hence $\phi$ induces a mapping $\phi^*: Y \to X$. Show that
1. If $f \in A$ then $\phi^{*-1}(X_f) = Y_{\phi(f)}$, and hence that $\phi^*$ is continuous.
2. If $\mathfrak{a}$ is an ideal of $A$, then $\phi^{*-1}(V(\mathfrak{a})) = V(\mathfrak{a}^e)$.
3. If $\mathfrak{b}$ is an ideal of $B$, then $\phi^*(V(\mathfrak{b})) = V(\mathfrak{b}^c)$.
4. If $\phi$ is surjective, then $\phi^*$ is a homeomorphism of $Y$ onto the closed subset $V(\operatorname{Ker}(\phi))$ of $X$. (In particular, $\operatorname{Spec}(A)$ and $\operatorname{Spec}(A/\mathfrak{N})$ (where $\mathfrak{N}$ is the nilradical of $A$) are naturally homeomorphic.)
5. If $\phi$ is injective, then $\phi^*(Y)$ is dense in $X$. More precisely, $\phi^*(Y)$ is dense in $X \iff \operatorname{Ker}(\phi) \subseteq \mathfrak{N}$.
6. Let $\psi: B \to C$ be another ring homomorphism. Then $(\psi \circ \phi)^* = \phi^* \circ \psi^*$.
7. Let $A$ be an integral domain with just one non-zero prime ideal $\mathfrak{p}$, and let $K$ be the field of fractions of $A$. Let $B = (A/\mathfrak{p}) \times K$. Define $\phi: A \to B$ by $\phi(x) = (\bar{x}, x)$, where $\bar{x}$ is the image of $x$ in $A/\mathfrak{p}$. Show that $\phi^*$ is bijective but not a homeomorphism.

##### Solution

---

### Problem 22

Let $A = \prod_{i=1}^n A_i$ be the direct product of rings $A_i$. Show that $\operatorname{Spec}(A)$ is the disjoint union of open (and closed) subspaces $X_i$, where $X_i$ is canonically homeomorphic with $\operatorname{Spec}(A_i)$.

Conversely, let $A$ be any ring. Show that the following statements are equivalent:
1. $X = \operatorname{Spec}(A)$ is disconnected.
2. $A \cong A_1 \times A_2$ where neither of the rings $A_1, A_2$ is the zero ring.
3. $A$ contains an idempotent $\neq 0, 1$.

In particular, the spectrum of a local ring is always connected (Exercise 12).

##### Solution

---

### Problem 23

Let $A$ be a Boolean ring (Exercise 11), and let $X = \operatorname{Spec}(A)$.
1. For each $f \in A$, the set $X_f$ (Exercise 17) is both open and closed in $X$.
2. Let $f_1, \ldots, f_n \in A$. Show that $X_{f_1} \cup \cdots \cup X_{f_n} = X_f$ for some $f \in A$.
3. The sets $X_f$ are the only subsets of $X$ which are both open and closed. \[Let $Y \subseteq X$ be both open and closed. Since $Y$ is open, it is a union of basic open sets $X_f$. Since $Y$ is closed and $X$ is quasi-compact (Exercise 17), $Y$ is quasi-compact. Hence $Y$ is a finite union of basic open sets; now use (ii) above.\]
4. $X$ is a compact Hausdorff space.

##### Solution

---

### Problem 24

Let $L$ be a lattice, in which the sup and inf of two elements $a, b$ are denoted by $a \vee b$ and $a \wedge b$ respectively. $L$ is a Boolean lattice (or Boolean algebra) if
1. $L$ has a least element and a greatest element (denoted by $0, 1$ respectively).
2. Each of $\vee, \wedge$ is distributive over the other.
3. Each $a \in L$ has a unique "complement" $a' \in L$ such that $a \vee a' = 1$ and $a \wedge a' = 0$. (For example, the set of all subsets of a set, ordered by inclusion, is a Boolean lattice.)

Let $L$ be a Boolean lattice. Define addition and multiplication in $L$ by the rules
$$a + b = (a \wedge b') \vee (a' \wedge b), \qquad ab = a \wedge b.$$
Verify that in this way $L$ becomes a Boolean ring, say $A(L)$.

Conversely, starting from a Boolean ring $A$, define an ordering on $A$ as follows: $a \le b$ means that $a = ab$. Show that, with respect to this ordering, $A$ is a Boolean lattice. \[The sup and inf are given by $a \vee b = a + b + ab$ and $a \wedge b = ab$, and the complement by $a' = 1 - a$.\] In this way we obtain a one-to-one correspondence between (isomorphism classes of) Boolean rings and (isomorphism classes of) Boolean lattices.

##### Solution

---

### Problem 25

From the last two exercises deduce Stone's theorem, that every Boolean lattice is isomorphic to the lattice of open-and-closed subsets of some compact Hausdorff topological space.

##### Solution

---

### Problem 26

Let $A$ be a ring. The subspace of $\operatorname{Spec}(A)$ consisting of the maximal ideals of $A$, with the induced topology, is called the maximal spectrum of $A$ and is denoted by $\operatorname{Max}(A)$. For arbitrary commutative rings it does not have the nice functorial properties of $\operatorname{Spec}(A)$ (see Exercise 21), because the inverse image of a maximal ideal under a ring homomorphism need not be maximal.

Let $X$ be a compact Hausdorff space and let $C(X)$ denote the ring of all real-valued continuous functions on $X$ (add and multiply functions by adding and multiplying their values). For each $x \in X$, let $\mathfrak{m}_x$ be the set of all $f \in C(X)$ such that $f(x) = 0$. The ideal $\mathfrak{m}_x$ is maximal, because it is the kernel of the (surjective) homomorphism $C(X) \to \mathbf{R}$ which takes $f$ to $f(x)$. If $\tilde{X}$ denotes $\operatorname{Max}(C(X))$, we have therefore defined a mapping $\mu: X \to \tilde{X}$, namely $x \mapsto \mathfrak{m}_x$. We shall show that $\mu$ is a homeomorphism of $X$ onto $\tilde{X}$.

1. Let $\mathfrak{m}$ be any maximal ideal of $C(X)$, and let $V = V(\mathfrak{m})$ be the set of common zeros of the functions in $\mathfrak{m}$: that is, $$V = \{x \in X : f(x) = 0 \text{ for all } f \in \mathfrak{m}\}.$$
   Suppose that $V$ is empty. Then for each $x \in X$ there exists $f_x \in \mathfrak{m}$ such that $f_x(x) \neq 0$. Since $f_x$ is continuous, there is an open neighborhood $U_x$ of $x$ in $X$ on which $f_x$ does not vanish. By compactness a finite number of the neighborhoods, say $U_{x_1}, \ldots, U_{x_n}$, cover $X$. Let $$f = f_{x_1}^2 + \cdots + f_{x_n}^2.$$
   Then $f$ does not vanish at any point of $X$, hence is a unit in $C(X)$. But this contradicts $f \in \mathfrak{m}$, hence $V$ is not empty. 
	   Let $x$ be a point of $V$. Then $\mathfrak{m} \subseteq \mathfrak{m}_x$, hence $\mathfrak{m} = \mathfrak{m}_x$ because $\mathfrak{m}$ is maximal. Hence $\mu$ is surjective.
2. By Urysohn's lemma (this is the only non-trivial fact required in the argument) the continuous functions separate the points of $X$. Hence $x \neq y \implies \mathfrak{m}_x \neq \mathfrak{m}_y$, and therefore $\mu$ is injective.
3. Let $f \in C(X)$; let $$U_f = \{x \in X : f(x) \neq 0\}$$
   and let $$\tilde{U}_f = \{\mathfrak{m} \in \tilde{X} : f \notin \mathfrak{m}\}.$$
   Show that $\mu(U_f) = \tilde{U}_f$. The open sets $U_f$ (resp. $\tilde{U}_f$) form a basis of the topology of $X$ (resp. $\tilde{X}$) and therefore $\mu$ is a homeomorphism.

Thus $X$ can be reconstructed from the ring of functions $C(X)$.

##### Solution

---

### Problem 27

Let $k$ be an algebraically closed field and let $$f_\alpha(t_1, \ldots, t_n) = 0$$
be a set of polynomial equations in $n$ variables with coefficients in $k$. The set $X$ of all points $x = (x_1, \ldots, x_n) \in k^n$ which satisfy these equations is an affine algebraic variety.

Consider the set of all polynomials $g \in k[t_1, \ldots, t_n]$ with the property that $g(x) = 0$ for all $x \in X$. This set is an ideal $I(X)$ in the polynomial ring, and is called the ideal of the variety $X$. The quotient ring

$$P(X) = k[t_1, \ldots, t_n]/I(X)$$

is the ring of polynomial functions on $X$, because two polynomials $g, h$ define the same polynomial function on $X$ if and only if $g - h$ vanishes at every point of $X$, that is, if and only if $g - h \in I(X)$.

Let $\xi_i$ be the image of $t_i$ in $P(X)$. The $\xi_i$ ($1 \le i \le n$) are the coordinate functions on $X$: if $x \in X$, then $\xi_i(x)$ is the $i$th coordinate of $x$. $P(X)$ is generated as a $k$-algebra by the coordinate functions, and is called the coordinate ring (or affine algebra) of $X$.

As in Exercise 26, for each $x \in X$ let $\mathfrak{m}_x$ be the ideal of all $f \in P(X)$ such that $f(x) = 0$; it is a maximal ideal of $P(X)$. Hence, if $\tilde{X} = \operatorname{Max}(P(X))$, we have defined a mapping $\mu: X \to \tilde{X}$, namely $x \mapsto \mathfrak{m}_x$.

It is easy to show that $\mu$ is injective: if $x \neq y$ we must have $x_i \neq y_i$ for some $i$ ($1 \le i \le n$), and hence $\xi_i - x_i$ is in $\mathfrak{m}_x$ but not in $\mathfrak{m}_y$, so that $\mathfrak{m}_x \neq \mathfrak{m}_y$. What is less obvious (but still true) is that $\mu$ is surjective. This is one form of Hilbert's Nullstellensatz (see Chapter 7).

##### Solution

---

### Problem 28

Let $f_1, \ldots, f_m$ be elements of $k[t_1, \ldots, t_n]$. They determine a polynomial mapping $\phi: k^n \to k^m$: if $x \in k^n$, the coordinates of $\phi(x)$ are $f_1(x), \ldots, f_m(x)$.

Let $X, Y$ be affine algebraic varieties in $k^n, k^m$ respectively. A mapping $\phi: X \to Y$ is said to be regular if $\phi$ is the restriction to $X$ of a polynomial mapping from $k^n$ to $k^m$.

If $\eta$ is a polynomial function on $Y$, then $\eta \circ \phi$ is a polynomial function on $X$. Hence $\phi$ induces a $k$-algebra homomorphism $P(Y) \to P(X)$, namely $\eta \mapsto \eta \circ \phi$.

Show that in this way we obtain a one-to-one correspondence between the regular mappings $X \to Y$ and the $k$-algebra homomorphisms $P(Y) \to P(X)$.

##### Solution

---