---
aliases:
  - Chapter 0
  - Hello!
---

### Problem 1

Let $A$ be any ring, and consider the polynomial ring $A[T]$. Prove that $T$ is not a zerodivisor in $A[T]$. Generalise the argument to prove that a monic polynomial $$  f(T)=T^{n}+ a_{n-1}T^{n-1}+\dots +a_{0}  $$
(a polynomial with leading coefficient $1$) is not a zerodivisor in $A[T]$.

##### Solution

If $T$ is a zerodivisor, then there is some $f(T)=\sum a_{k}T^{k}$ such that $Tf(T)=0$ or $f(T)T=0$. We know that $f(T)T=Tf(T)=\sum_{k\geq 1} a_{k-1}T^{k}=0$, so $a_{k-1}=0$ for all $k\in \mathbb{N}$, and hence $f=0$. ($\rightarrow\leftarrow$)

If a monic polynomial $f(T)=T^{n}+\dots$ is a zerodivisor then there is some polynomial $g(T)=\sum a_{k}T^{k}$ such that the leading term is $a_{m}T^{m}$ and $a_{m}\ne 0$. The leading term in the product $f(T)g(T)$ is $a_{m}T^{m+n}$, which is nonzero, so $f(T)g(T)\ne 0$. ($\rightarrow\leftarrow$)

---

### Problem 2

Let $A$ be any ring, $a\in A$ and $f\in A[T]$. Prove that there exists an expression $f=(T-a)q+r$ with $q\in A[T]$ and $r\in A$. By substituting $T=a$, show that $r=f(a)$.
##### Solution

If $a=0$, then we can obtain such expression by factoring a $T$ out of the non-constant terms.
We prove this by induction on the degree of the polynomial. If $f\in A[T]$ has degree $0$ then it is constant and with $q=0$ it can be written in the form $f=(T-a)q+f$ with $f\in A$. Suppose this expression can be obtained for all polynomials of degree $n\in \mathbb{N}_{0}$.
Let $f\in A[T]$ have degree $n+1$, and say $$  f(T)=c_{n+1}T^{n+1}+c_{n}T^{n}+\cdots +c_{0}.  $$
Then we can write $$  f(T) = (T-a) \underbrace{ (c_{n+1}T^{n}+\dots +c_{1}) }_{ q_{0} }+ \underbrace{ ac_{n+1}T^{n}+\dots +ac_{1}+c_{0} }_{ f_{0} }= (T-a)q_{0}+f_{0}.  $$
Since $f_{0}$ has degree $n$ we see that there is $q_{1}\in A[T]$ and $r\in A$ such that $f_{0}=(T-a)q_{1}+r$. Therefore $$  f(T)= (T-a)(\underbrace{ q_{0}+q_{1} }_{ q })+r = (T-a)q+r , $$
and the required expression has been obtained.

---

### Problem 3

Remind yourself that
1. $\mathbb{Z}$ and $k[T]$ are Euclidean rings, that is, they have division with remainder.
2. a ring having division with remainder is a PID, and
3. a PID is a UFD

##### Solution

1. Let $\operatorname{deg}$ be the Euclidean norm. Let $f,g\in k[T]$. We show that there are unique $q,r\in k[T]$ such that $f=gq+r$ and either $r=0$ or $\operatorname{deg}(r)<\operatorname{deg}(g)$. If $\operatorname{deg}(f)<\operatorname{deg}(g)$ then $q=0$ and $r=f$ works. If $\operatorname{deg}f=\operatorname{deg}(g)$, and the leading terms are $a_{n}T^{n}$ and $b_{n}T^{n}$ respectively then letting $q(T)= \frac{a_{n}}{b_{n}}$ and $r=f-gq$ gives us $\operatorname{deg}(r)<\operatorname{deg}(g)$ (if $r\ne 0$) since the coefficient of $T^{n}$ or higher terms is zero in $r$. If $\operatorname{deg}(f)>\operatorname{deg}(g)$ then define $f_{0}\coloneqq f$ and let the leading term be $a_{0}T^{m+n_{0}}$ while $g$ has leading term $bT^{m}$. Define $q_{0}\coloneqq \frac{a_{0}}{b}T^{n_{0}}$ and $f_{1}\coloneqq f_{0}-gq_{0}$. Having defined $f_{k}$, if $\operatorname{deg}(f_{k})\geq g$ with leading term $a_{k}T^{m+n_{k}}$, then define $q_{k}\coloneqq \frac{a_{k}}{b}T^{n_{k}}$ and $f_{k+1}\coloneqq f_{k}-gq_{k}$. We obtain a strictly decreasing sequence $(n_{k})$ of natural numbers, hence the process must terminate at some $f_{N}$, and define $q\coloneqq \sum q_{k}$ and $r\coloneqq f_{N}$. Clearly, $$  f = q_{0}g+f_{0} = (q_{0}+q_{1}) g+f_{2}=\dots = qg+r,  $$
   and $\operatorname{deg}(r)<\operatorname{deg}(f_{N})$ if $r\ne 0$. To show that these are unique, if $f=gq_{1}+r_{1}=gq_{2}+r_{2}$ then we have $(q_{1}-q_{2})g=(r_{2}-r_{1})$, where $$\operatorname{deg}(r_{2}-r_{1})<\max\left\{ \operatorname{deg}(r_{1}),\operatorname{deg}(r_{2}) \right\}<\operatorname{deg}(g)\leq \operatorname{deg}(q_{1}-q_{2})g$$ if $q_{1}-q_{2}\ne 0$. Therefore necessarily $q_{1}=q_{2}$ and $r_{1}=r_{2}$.
2. Let $R$ have a Euclidean norm $\lambda$ and let $I\subseteq R$ be an ideal. Let $r\in I$ be an element of least norm, i.e. such that $\lambda(r)=\min \lambda(I)$. Clearly $(r)\subseteq I$. If $s\in I\setminus(r)$ then there is $q,r'\in R$ such that $r'=s-qr\in I$ and $\lambda(r')<\lambda(r)$, since $r'\ne 0$ as $s\not\in(r)$. This contradicts $r$ having least norm in $I$. ($\rightarrow\leftarrow$) Therefore $I=(r)$, hence $R$ is a PID.
3. 

---

### Problem 4

Let $A[T]$ be the polynomial ring over a ring $A$, and $B$ any ring. Suppose that $\varphi: A\to B$ is a given ring homomorphism; Show that ring homomorphisms $\psi:A[T]\to B$ extending $\varphi$ are in one-to-one correspondence with the elements of $B$.

##### Solution

Let $\iota: A\hookrightarrow A[T]$ be the inclusion such that $\psi \circ \iota=\varphi$. We take the set of such homomorphisms $$  \mathrm{Hom}_{R}(A[T] , B) \coloneqq \left\{ \psi: A[T] \to B\mid \varphi=\psi \circ \iota \right\} . $$
We establish that $\operatorname{ev}_{T}: \mathrm{Hom}_{R}(A[T], B)\to B$ is a bijection. For every $b\in B$ we can define $\psi_{b}: A[T]\to B$ by $\psi_{b}: \sum a_{k}T^{k}\mapsto \sum a_{k}b^{k}$. This is a homomorphism since $B$ is commutative. Also, if $\operatorname{ev}_{T}(\psi_{1})=\operatorname{ev}_{T}(\psi_{2})$, i.e. $\psi_{1}(T)=\psi_{2}(T)$, then for any $\sum a_{k}T^{k}\in A[T]$, we have $$  \psi_{1}\left( \sum a_{k}T^{k} \right) = \sum a_{k}\psi_{1}(T) ^{k}= \sum a_{k}\psi_{2}(T) ^{k}=\psi_{2}\left( \sum a_{k}T^{k} \right) ,  $$
so $\psi_{1}=\psi_{2}$. Therefore $\operatorname{ev}_{T}$ is both surjective and injective, hence bijective.

---

### Problem 5

Remind yourself that 
1. a nonzero prime ideal $m\subseteq k[T]$ is of the form $(f)$ with $f$ an irreducible polynomial, and the quotient ring $k[T]/m$ is a finite algebraic extension field of $k$ in which $f$ has a root, and
2. if $A$ is a ring containing a field $k$ and $\alpha\in A$ any element then the subring $k[\alpha]\subseteq A$ generated by $k$ and $\alpha$ is isomorphic to $k[T]$, or is a field extension of the form $k[T]/(f)$ with $f$ irreducible.

##### Solution

1. Given a non-zero prime ideal $m\subseteq k[T]$, choose $f\in m$ which is monic and of least degree. If $g\in m$, then $k[T]$ being a Euclidean domain with the degree norm, we can find $q,r\in k[T]$ such that $r=g-fq\in m$, and the degree of $r$ is strictly less than the degree of $f$ if $r$ is nonzero. So $r=0$, and every $g\in m$ is a multiple of $f$, so $m=(f)$.
   To show that $f$ is irreducible, suppose $f=f_{1}f_{2}$ with $f_{1},f_{2}\in k[T]$. Since $m$ is a prime ideal and $f_{1}f_{2}\in m$, either $f_{1}\in m$ or $f_{2}\in m$, so one of $f_{1}$ or $f_{2}$ has the same degree as $f$, and the other is a constant, so $f$ is irreducible in $k[T]$.
   First we show that $k[T]/m$ is a field, i.e. $m=(f)$ is maximal. Since $k[T]$ is a PID, if $m$ is contained in any other ideal $(g)$ then $(f)\subseteq(g)$, meaning $g$ divides $f$, which is only possible if $f$ divides $g$ as well, since $f$ is irreducible. So $(g)\subseteq(f)$ and the two ideals are equal, so $m$ is maximal and $k[T]/m$ is a field.
   This field is a finite extension as well. If $\mathrm{deg}(f)=n$ then the cosets of $1,T,\dots,T^{n-1}$ forms a linear basis of $k[T]/m$, and the degree of extension is exactly $n-1$.
2. Given $k\subseteq A$ and $\alpha\in A$, There is a homomorphism $\mathrm{ev}_{\alpha}:k[T]\to A$ given by $\mathrm{ev}_{\alpha}(f)\coloneqq f(\alpha)$. The image of this homomorphism is precisely the subring $k[\alpha]$. By the first isomorphism theorem, $k[T]/\mathrm{ker}(\mathrm{ev}_{\alpha})\cong k[\alpha]$. Now, if $\mathrm{ker}(\mathrm{ev}_{\alpha})$ is trivial, i.e. there is no polynomial $f\in k[T]$ such that $f(\alpha)=0$, then we see that $k[\alpha]\cong k[T]$. Otherwise, since $k[T]$ is a PID, there is $f\in k[T]$ such that $\mathrm{ker}(\mathrm{ev}_{\alpha})=(f)$. If $f$ can be written as $f(T)=g(T)h(T)$, then $$  g(\alpha)h(\alpha)=f(\alpha)=0\quad \Rightarrow \quad g(\alpha)=0\text{ or }h(\alpha)=0.  $$
   So either $g\in \mathrm{ker}(\mathrm{ev}_{\alpha})$ or $h\in \mathrm{ker}(\mathrm{ev}_{\alpha})$, so one of them is a multiple of $f$, forcing the other to be a constant in $k[T]$. Therefore $f$ is irreducible as well.
   

---

### Problem 6

Let $B=k[T]$ with $k$ being a field; a *$k$-automorphism* of $B$ is a ring homomorphism $\varphi: B\to B$ that is identity on $k$ and is an automorphism of $B$.
1. Describe the group $\mathrm{Aut}_{k} (B)$ of $k$-automorphisms of $B$.
2. Now do the same for the field $K=k(T)$ of rational functions. 

##### Solution

1. Let $f\in \mathrm{Aut}_{k} (B)$. Since $f$ is uniquely determined by $f(T)$, to make $f$ injective it is enough that $f(T)$ is a nonconstant polynomial. If $\operatorname{deg}f(T)>1$ then we see that $\operatorname{im}(f)$ will have no element of degree $1$, so $f$ will not be surjective. Therefore $f(T)=aT+b$ for some $a\in K^{\times}$ and $b\in K$. Moreover if we have $g(T)=cT+d$ then $g\circ f(T)=caT+bc+d$. Consider the group $k^{\times}\ltimes k$ where the action is multiplication. We show that $k^{\times}\ltimes k\cong \operatorname{Aut}_{k} k[T]$, with the isomorphism given by $\varphi:(a,b)\mapsto(T\mapsto aT+b)$. Any map $\varphi_{a,b}: k[T]\to k[T]$ is an automorphism since it is injective, and $T=\varphi_{a,b}\left( \frac{T-b}{a} \right)$, so it is surjective as well. Clearly $\varphi$ is injective. By our initial argument, we see that every automorphism of $k[T]$ is of the form $\varphi_{a,b}$ for $(a,b)\in k^{\times}\ltimes k$. Therefore $\varphi$ is an isomorphism.
2. We show that $\operatorname{PGL}_{2}(k)\cong\operatorname{Aut}_{k} k(T)$ with the isomorphism being $$  \varphi: \begin{bmatrix}  a & b \\ c & d   \end{bmatrix}\mapsto \left( T\mapsto \frac{aT+b}{cT+d} \right) .  $$
   This map consequentially sends any rational function $p(T) /q(T)$ to $p\left( \frac{aT+b}{cT+d} \right) /q\left( \frac{aT+b}{cT+d} \right)$. To need to show that the $\varphi$ is well-defined we must show that this map is a $k$-automorphism of $k(T)$.

---

### Problem 7

Let $A$ be a UFD, $K$ its field of fractions and $f\in A[T]$ a monic polynomial. Prove that if $f$ has a root $\alpha\in K$ then in fact $\alpha\in A$.

##### Solution

Suppose 

---

### Problem 8

Let $A$ be a UFD and $K$ its field of fractions. A polynomial $$  g(T)= b_{n}T^{n}+ b_{n-1}T^{n-1}+\dots +b_{0}\in A[T]  $$
is *primitive* if its coefficients $b_{i}$ have no common factors in $A$ (other than units). Prove Gauss' Lemma: the product of two primitive polynomials is primitive. 
A polynomial $f\in K[T]$ has a *reduced expression* $f=\alpha f_{0}$ where $\alpha\in A$ and $f_{0}$ is primitive, unique upto multiplying by a unit. The point of Gauss' lemma is that if $f=\alpha f_{0}$ and $g=\beta g_{0}$ are reduced expressions for $f$ and $g$ then $fg=(\alpha \beta)(f_{0}g_{0})$ is a reduced expression for $fg$.

##### Solution

Given a UFD $A$ and two primitive polynomials $f,g\in A[T]$, defined by $$  f(T)=a_{0}+\dots +a_{m}T^{m}\quad \text{and}\quad g(T)=b_{0}+\cdots +b_{n}T^{n}.  $$
Then their product is given by $fg(T)=\sum_{k=0}^{m+n}\left( \sum_{i=0}^{k} a_{i}b_{k-i} \right)T^{k}$ (*if $i>m$ or $k-i>n$ then we define $a_{i}=0$ and $b_{k-i}=0$ respectively*). Suppose for the sake of contradiction that $fg$ is not primitive. Suppose there is $p\in A$ (a prime element) which is a common factor of all coefficients of $fg$. Since $p$ does not divide all coefficients of $f$ or $g$, let $a_{r}$ and $b_{s}$ be the first coefficients (lowest index) of $f$ and $g$ such that $p$ divides neither. Consider the coefficient of $T^{r+s}$ in $fg$: $$  \sum_{k=0}^{r+s} a_{k}b_{r+s-k} = a_{r}b_{s}+\sum_{k=0}^{r-1} a_{k}b_{r+s-k}+ \sum_{j=0}^{s-1} a_{r+1-j}b_{j}.  $$
Here $p$ divides, the LHS, and both summation terms in RHS by the minimality of $r$ and $s$, but does not divide $a_{r}b_{s}$ so does not divide the RHS, which is the contradiction. ($\rightarrow\leftarrow$)

---

### Problem 9

Prove that $A$ being UFD implies $A[T]$ being UFD. Deduce that the polynomial rings $\mathbb{Z}[x_{1},\dots,x_{n}]$ and $k[x_{1},\dots,x_{n}]$ are UFDs.

##### Solution

---

### Problem 10

Let $k= \mathbb{F}_{p}\cong \mathbb{Z}/(p)$ be the finite field with $p$ elements. Compare the two rings $k[T]/(T^{n})$ and $\mathbb{Z}/(p^{n})$ for $n\geq 2$. Show that their elements can be written respectively in the form $$  a_{0}+\cdots +a_{n-1}T^{n-1}\quad \text{or} \quad a_{0}+\cdots +a_{n-1}p^{n-1}  $$
with $a_{i}\in \mathbb{F}_{p}$ for $i\in \left\{ 0,\dots,n-1 \right\}$; determine the addition and multiplication of these power series in the two rings, and note that they differ only by the $p$-adic "carry".

##### Solution

---

### Problem 11

Prove that the ring $\mathbb{Z}/(p^{n})$ for $n\geq 2$ does not contain a field, and cannot be made into a vector space over $\mathbb{F}_{p}$ in a way compatible with its Abelian group structure.

##### Solution

Suppose $\mathbb{Z} /(p^{n})$ does contain a field $k$. Then the additive group of $k$ is a proper subgroup of $\mathbb{Z} /(p^{n})$ since it is not a field. But the only proper subgroups of $\mathbb{Z} /(p^{n})$ are generated by muliples of $[p]$ which are zerodivisors hence do not form a field.
Suppose there is such a vector space structure. Then we see that $$  [0]\ne [p]= \sum_{i=1}^{p} [1]= \sum_{i=1}^{p} 1\cdot [1]= \left( \sum_{i=1}^{p} 1 \right)\cdot [1]=0 \cdot [1]=[0].  $$
Therefore $\mathbb{Z} /(p^{n})$ is not a vector space over $\mathbb{F}_{p}$.

---


### Problem 12

Show that it makes sense to take infinite power series $$  a_{0}+a_{1}T+\cdots \quad \text{or}\quad a_{0}+a_{1}p+\cdots   $$
and add and multiply them according to the rules you worked out in Ex.10. The ring of all such power seires are respectively called the *formal power series ring*$j$ in one variable $k[[T]]$ and the *ring of $p$-adic integers* $\mathbb{Z}_{p}$.

##### Solution

---

### Problem 13

Use quadratic reciprocity to prove that $-3$ is a quadratic residue mod $p$ if and only if $p=2$ or $p=1$ mod $6$. Deduce that $$  \mathbb{Z}[\sqrt{ -3 }]/(p) \cong  \begin{cases}
\mathbb{F}_{p}\oplus \mathbb{F}_{p} & \text{if }p \equiv 1\pmod 6  \\
\mathbb{F}_{p^{2}} & \text{if }p\equiv 5\pmod{6} 
\end{cases}  $$

##### Solution

---

### Problem 14

Prove that a prime number $p\equiv1\pmod{6}$ is of the form $3a^{2}+b^{2}$ with $a,b\in \mathbb{Z}$.

##### Solution

---

### Problem 15

Prove that the ring of Gaussian integers $\mathbb{Z}[i]$, where $i^{2}=-1$ has division with remainder with respect to the function "absolute value squared" $d(x+iy)=x^{2}+y^{2}$. Deduce that it is a PID hence a UFD.

##### Solution

---

### Problem 16

Prove that the ring $\mathbb{Z}[\omega]$ is a UFD, where $\omega^{2}+\omega+1=0$.

##### Solution

---

### Problem 17

Use the Ex.16 to deduce another proof of the fact that any prime $p\equiv 1\pmod{6}$ is of the form $3a^{2}+b^{2}$.

##### Solution



---

### Problem 18

Prove the cases $n=3$ and $n=4$ of Fermat's last theorem.

##### Solution

---

### Problem 19

Study the ring $B=\mathbb{Z}[\sqrt{ 5 }]$ in the spirit of Ex.7. $A$ maximal ideal $P$ of $B$ lies over a prime $(p)=P\cap \mathbb{Z}$ of $\mathbb{Z}$. If $p\ne 2,5$ then either
1. $5$ is a quadratic residue mod $p$, and then $p$ factors in $B$ as a product of two elements $p=f_{1}f_{2}$ and $B /(f_{1})\cong B /(f_{2})\cong \mathbb{F}_{p}$, so that $f_{1}$ and $f_{2}$ are prime elements of $B$; or
2. $5$ is a quadratic nonresidue mod $p$, and then $\frac{B}{(p)}\cong \mathbb{F}_{p}[\sqrt{ 5 }]$ is a quadratic field extension of $\mathbb{F}_{p}$, so that $p$ remains a prime element in $B$.

Also, $\sqrt{ 5 }$ is a prime element of $B$ over $5$ because $(\sqrt{ 5 })=\mathbb{Z}5\oplus \mathbb{Z}\sqrt{ 5 }\subseteq B$, giving $B/(\sqrt{ 5 })=\mathbb{F}_{5}$. However $2$ is bad in $B$: it is an irreducible element, because $$  (a\sqrt{ 5 }+b)(a\sqrt{ 5 }-b)= 5a^{2}-b^{2}\ne 2,\quad \text{for any }a,b\in \mathbb{Z},  $$
but not a prime element since $2^{2}=(\sqrt{  5}+1)(\sqrt{ 5 }-1)$. Thus the prime ideal over $2$ in $B$ is $(2,\sqrt{ 5 }+1)$, which needs two generators.

##### Solution

---

### Problem 20

Consider the ring $B'=\mathbb{Z}[\phi]$ where $\phi=(1+\sqrt{ 5 })/2$ satisfying $\phi^{2}=\phi+1$. Show that every maximal ideal of $B'$ is principal.

##### Solution

Note that $\mathbb{Z}[\phi]\cong \mathbb{Z}[x] /(x^{2}-x-1)$. Any maximal ideal of $\mathbb{Z}[\phi]$ corresponds to a maximal ideal of $\mathbb{Z}[x]$ containing $(x^{2}-x-1)$. 

---

### Problem 21

Show that an element $a+b\phi$ is a unit of $B'$ if and only if $N(a+b\phi)=a^{2}+ab-b^{2}=\pm 1$. prove that the multiplicative group of units of $B'$ is generated by $\pm1$ and $\phi$.

##### Solution

---

### Problem 22

Prove that $\mathbb{Z}[\phi]$ is a UFD.

##### Solution

---

### Problem 23

Let $f\in A$; if $f$ is reducible then the principal ideal $(f)$ is contained in a bigger principal ideal $(f_{1})$. Consider the following conditions on a ring $A$:
1. $A$ is a UFD;
2. every increasing chain $(f_{1})\subseteq(f_{2})\subseteq \cdots$ of principal ideals is eventually stationary, that is $(f_{k})=(f_{k+1})=\cdots$ for some $k$;
3. any element can be written as a product of irreducible elements.

Prove that $1 \Rightarrow 2,3$, and that $2\Rightarrow 3$. Find counterexamples to the implications $3\Rightarrow 1$ and $2\Rightarrow 1$. Find a ring not satisfying $3$. Find a counterexample to the implication $3\Rightarrow 2$.

##### Solution

($1\Rightarrow 2$) Suppose $A$ is a UFD and we have an infinite chain of principal ideals $$  (f_{1})\subsetneq (f_{2}) \subsetneq \cdots   $$
Then there are $g_{1},g_{2},\dots\in A$, none of which are units such that $f_{k}=g_{k}f_{k+1}$. So $f_{1}$ in particular has infinitely many divisors $g_{k}$, but has a finite factorisation as a product of irreducibles, which is impossible.
($2\Rightarrow 3$) Consider any $x\in A$. Either $x$ is irreducible or $(x)\subset(x_{1})$. Similarly, each $x_{k}$ is either irreducible or there is $x_{k+1}$ with $(x_{k})\subset(x_{k+1})$. There is $n\in \mathbb{N}$ such that $(x_{n+1})=(x_{n})$, by the given condition, so necessarily $x_{n}$ is irreducible. So there is an irreducible $p_{1}$ with $x=p_{1}r_{1}$. Either $r_{1}$ is irreducible (and we are done) or there is irreducible $p_{2}$ such that $r_{1}=p_{2}r_{2}$. Subsequently, for each reducible $r_k$ there is irreducible $p_{k+1}$ such that $r_{k}=p_{k+1}r_{k+1}$. The claim is that there is some $n\in \mathbb{N}$ such that $r_{n}$ is irreducible. Otherwise, we have an infinite chain of strictly increasing principal ideals $$  (x)\subset (r_{1}) \subset (r_{2}) \subset \cdots  $$
which is not possible. ($\rightarrow\leftarrow$)



---