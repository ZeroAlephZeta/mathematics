---
tags:
  - algebra
  - abstract-algebra
  - polynomials
---

## Polynomial rings

Polynomials and power series rings are special cases of 

>[!definition]+ Polynomial ring
> Given a [[Ring#Unital rings|unital ring]] $R$ and an *indeterminate variable* $x$, the *polynomial ring* $R[x]$ is defined as the ring of formal finite sums as follows: $$  R[x]\coloneqq \left\{ \sum_{n\geq 0} a_{n}x^{n}\mid  a:\omega \to R\text{ has finite support} \right\} . $$
> For $p(x),q(x)\in R[x]$ given by $p(x)=\sum a_{n}x^{n}$ and $q(x)=\sum b_{n}x^{n}$, addition and multiplication are defined as follows: $$  p(x)+q(x) \coloneqq \sum_{n\geq 0} (a_{n}+b_{n})x^{n}\quad \text{and}\quad p(x)q(x)\coloneqq \sum_{n\geq 0} \left( \sum_{k=0}^{n} a_{k}b_{n-k} \right)x^{n}.   $$
> The additive identity is the zero polynomial $0$ (with all coefficients zero) and the multiplicative identity is the constant polynomial $1$.

>[!definition]+ Power series ring
> Given a [[Ring#Unital rings|unital ring]] $R$ and an *indeterminate variable* $x$, the *power series ring* $R[[x]]$ is defined as the ring of formal sums as follows: $$  R[[x]]\coloneqq \left\{ \sum_{n\geq 0} a_{n}x^{n}\mid  a:\omega \to R \right\} . $$
> For $p(x),q(x)\in R[[x]]$ given by $p(x)=\sum a_{n}x^{n}$ and $q(x)=\sum b_{n}x^{n}$, addition and multiplication are defined as follows: $$  p(x)+q(x) \coloneqq \sum_{n\geq 0} (a_{n}+b_{n})x^{n}\quad \text{and}\quad p(x)q(x)\coloneqq \sum_{n\geq 0} \left( \sum_{k=0}^{n} a_{k}b_{n-k} \right)x^{n}.   $$
> The additive identity is $0$ (with all coefficients zero) and the multiplicative identity is the constant $1$.

>[!proof]-
> The obvious requisition is to show that these are indeed rings.
> $R[x]$ under addition is an Abelian group since $R$ is Abelian under addition, and if $a,b:\omega \to R$ have finite support then $(a+b):\omega \to R$ also has finite support.
> 
> Under multiplication, for the coefficient sequence $u:\omega \to R$ is given by $u_{n}\coloneqq \chi_{\left\{ 0 \right\}}(n)$, we see that for any $\sum a_{n}x^{n}\in R[x]$, the product is given by $$  \left( \sum u_{n}x^{n} \right)\left( \sum a_{n}x^{n} \right) = \sum_{n\geq 0}\underset{ u_{k}=0 \text{ if }k\ne 0 }{ \left( \sum_{k=0}^{n} u_{k}a_{n-k}  \right)x^{n} = \sum_{n\geq 0} (u_{0}a_{n})x^{n} }=\sum a_{n}x^{n},  $$
> and it similarly holds for right-multiplication.
> 
> Regarding associativity, for $\sum a_{n}x^{n},\sum b_{n}x^{n},\sum c_{n}x^{n}$, we see that $$  \begin{align}  \left( \sum a_{n}x^{n} \right)\left[ \left( \sum b_{n}x^{n} \right)\left( \sum c_{n}x^{n} \right) \right]  & = \left( \sum a_{n}x^{n}  \right)\left( \sum_{n\geq 0} \left( \sum_{i+j=n} b_{i}c_{j}  \right)x^{n}  \right) \\  = \sum_{n\geq 0} \left[ \sum_{k+l=n} a_{k}\left( \sum_{i+j=l}b_{i}c_{j}  \right)  \right]x^{n}  & = \sum_{n\geq 0} \left( \sum_{i+j+k=n} a_{i}b_{j}c_{k}  \right)x^{n}.     \end{align}  $$
> This expression is symmetric in the order of $a,b,c$ since multiplication in $R$ is associative. Therefore associativity of multiplication holds as well.
> 
> For distributivity, for polynomials $\sum a_{n}x^{n}$, $\sum b_{n}x^{n}$, and $\sum c_{n}x^{n}$, we see that $$  \begin{align} \left( \sum a_{n}x^{n} \right)\left( \sum b_{n}x^{n}+\sum c_{n}x^{n} \right) & =  \sum_{n\geq 0} \left( \sum_{k=0}^{n} a_{k}(b_{n-k}+c_{n-k}) \right)x^{n} \\ = \sum_{n\geq 0} \left( \sum_{k=0}^{n} a_{n}b_{n-k} + \sum_{k=0}^{n} a_{k}c_{n-k} \right)x^{n}  & = \left( \sum a_{n}x^{n}  \right)\left( \sum b_{n}x^{n} \right)+\left( \sum a_{n}x^{n} \right)\left( \sum c_{n}x^{n} \right).  \end{align}  $$
> Similarly, distributivity holds on the right as well. 
> 
> Same proof applies for $R[[x]]$ as well.<p align="Right">$\blacksquare$</p>

>[!remark]+ Equality
> Two polynomials $\sum a_{n}x^{n}$ and $\sum b_{n}x^{n}$ in $R[x]$ are equal if and only if their coefficients are equal, i.e. $a_{n}=b_{n}$ for all $n\geq 0$.

### Properties obtained from the base ring

>[!proposition]+ Commutativity
> For a unital ring $R\in \mathsf{Ring}$, the following are equivalent:
>1. $R$ is commutative.
>2. $R[x]$ is commutative.
>3. $R[[x]]$ is commutative.

>[!proof]-
> ($1\Rightarrow 2,3$) Suppose $R$ is commutative. Then for $\sum a_{n}x^{n},\sum b_{n}x^{n}$ in $R[x]$ or $R[[x]]$, we see that $$  \left( \sum a_{n}x^{n} \right)\left( \sum b_{n}x^{n} \right) = \sum_{n\geq 0}\left( \sum_{i+j=n} a_{i}b_{j} \right)x^{n} = \sum_{n\geq 0}\left( \sum_{j+i=n} b_{j}a_{i} \right)x^{n} = \left( \sum b_{n}x^{n} \right)\left( \sum a_{n}x^{n} \right).   $$
> So $R[x]$ and $R[[x]]$ are commutative.
> ($2/3 \Rightarrow 1$) Suppose $R[x]$ or $R[[x]]$ is commutative. Then for $r,s\in R$, consider the two constant polynomials/constant series $r,s\in R[x]$ or $r,s\in R[[x]]$. Then clearly $rs=sr$ and $R$ is commutative. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Integral domain 
> For a unital ring $R\in \mathsf{Ring}$, the following are equivalent:
>1. $R$ is an [[Ring#Integral domains|intergal domain]].
>2. $R[x]$ is an integral domain.
>3. $R[[x]]$ is an integral domain.

>[!proof]-
> ($1\Rightarrow 2,3$) Suppose $R$ is an integral domain, and consider $\sum a_{n}x^{n}$ and $\sum b_{n}x^{n}$ in either $R[x]$ or $R[[x]]$, both nonzero. Since $a,b:\omega \to R$ are neither identically the zero function, both have non-empty supports and therefore have a least element by the well-ordering of $\omega$, say $k,l\in\omega$ respectively. Then we see that the coefficient of $x^{k+l}$ in $\left( \sum a_{n}x^{n} \right)\left( \sum b_{n}x^{n} \right)$ is given by $$  \sum_{i+j=k+l} a_{i}b_{j} = \sum_{i+j=k+l}^{i<k} a_{i}b_{j}+\sum_{i+j=k+l}^{j<l} + a_{k}b_{l} \ne 0.  $$
> Therefore $\left( \sum a_nx^{n} \right)\left( \sum b_{n}x^{n} \right)\ne 0$, and both $R[x]$ and $R[[x]]$ are integral domains.
> ($2/3\Rightarrow 1$) Suppose either $R[x]$ or $R[[x]]$ is an integral domain. Then for any $r,s\in R\setminus \left\{ 0 \right\}$, they are constants in both $R[x]$ and $R[[x]]$, so $rs\ne 0$, hence $R$ is also an integral domain. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Ring algebras $R[x]$ and $R[[x]]$
> For any unital ring $R$, both $R[x]$ and $R[[x]]$ can be seen as both left and right modules over $R$, and all four modules are free. If $R$ is unital then they are isomorphic.
> The ring $R$ being commutative, $R[x]$ being an algebra over $R$ and $R[[x]]$ being an algebra over $R$ are all equivalent, and in the case of them being true, these algebras are associative and commutative.

### General properties

>[!proposition]+ Polynomial and power-series [[Module|modules]]
> In $R\text{-}\mathsf{Mod}$, we have the isomorphisms $$  R[x] \cong \bigoplus_{\omega}R\quad \text{and}\quad R[[X] ]\cong \prod_{\omega} R.   $$

>[!proof]-
> With each polynomial in $R[x]$ comes a function $a: \omega\to R$ of finite support, which is an element of $\bigoplus_{\omega}R$ and for each such element, since it is a function $c: \omega\to R$ of finite support, it gives us a polynomial in $R[x]$. These correspondences are inverses of each other, and both are $R$-linear quite trivially by the way polynomials are defined.
> 
> Similarly, each power series uniquely corresponds to a function $\omega\to R$ and each such function gives us a power series in $R[[x]]$. These correspondences are again mutual inverses and $R$-linear by the definition of $R[[x]]$. <p align="Right">$\blacksquare$</p>

>[!remark]+ Extraction of coefficients
> Extracting coefficients from polynomials and formal power series is an important process which is not a ring homomorphism, because the product in $R[x]$ and $R[[x]]$ are convolutions and not pointwise products. The extraction of coefficients is therefore an $R$-linear process. The embedding $\bigoplus R\hookrightarrow \prod R$ gives us the embedding $R[x]\hookrightarrow R[[x]]$. The $R$-linear coordinate projections $\pi_{k}: \prod R\to R$ composed with the respective isomorphisms give us the $R$-linear coefficient maps $\mathrm{coef}_{k}: R[[x]]\to R$ and $\mathrm{coef}_{k}: R[x]\to R$.

>[!proposition]+ Functorial constructions
> Both mappings $R\mapsto R[x]$ and $R\mapsto R[[x]]$ are functorial $\mathsf{Ring}\to \mathsf{Ring}$. In both cases, for a homomorphism $\varphi:R\to S$, the induced homomorphism is taken to be $\varphi_{*}:R[x]\to S[x]$ and $\varphi_{*}:R[[x]]\to S[[x]]$ given by $\varphi_{*}\left( \sum a_{n}x^{n} \right)\coloneqq\sum\varphi(a_{n})x^{n}$.

>[!proof]-
> The given $\varphi_{*}$ is a homomorphism since $$  \begin{align} \varphi_{*}\left( \sum a_{n}x^{n}+\sum b_{n}x^{n} \right) &  = \varphi_{*}\left( \sum (a_{n}+b_{n})x^{n} \right) = \sum \varphi(a_{n}+b_{n})x^{n}\\ &  = \sum \varphi(a_{n})x^{n}+\sum \varphi(b_{n})x^{n} = \varphi_{*}\left( \sum a_{n}x^{n} \right)+\varphi_{*}\left( \sum b_{n}x^{n} \right). \\
 \varphi_{*}\left( \sum a_{n}x^{n} \right)\left( \sum b_{n}x^{n} \right) & = \varphi_{*}\left( \sum_{n\geq 0} \sum_{k=0}^{n} a_{k}b_{n-k} x^{n} \right) = \sum_{n\geq 0} \left( \sum_{k=0}^{n} \varphi(a_{k})\varphi(b_{n-k}) \right)x^{n} \\ & = \left( \sum \varphi(a_{n})x^{n} \right)\left( \sum \varphi(b_{n})x^{n} \right)=\varphi_{*}\left( \sum a_{n}x^{n} \right)\varphi_{*}\left( \sum b_{n}x^{n} \right).   \end{align}  $$
> Also,  if $a:\omega \to R$ has finite support then so does $\varphi \circ a:\omega \to S$.
> And for $\varphi:R\to S$ and $\psi:S\to T$, and $\sum a_{n}x^{n}$ in $R[x]$ or $R[[x]]$, we see that $$  (\psi\varphi)_{*}\left( \sum a_{n}x^{n} \right) = \sum \psi(\varphi(a_{n}))x^{n} = \psi_{*}\left( \sum \varphi(a_{n})x^{n} \right)=\psi_{*}\varphi_{*}\left( \sum a_{n}x^{n} \right).  $$
> So $(\psi\varphi)_{*}=\psi_{*}\varphi_{*}$. Therefore these mappings $R\mapsto R[x]$ and $R\mapsto R[[x]]$ are indeed functorial. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Power series as limit
> Given a ring $R$, the power series ring $R[[x]]$ is the limit of the following chain: $$  \cdots \twoheadrightarrow \frac{R[x]}{(x^{3}) } \twoheadrightarrow \frac{R[x] }{(x^{2}) }\twoheadrightarrow \frac{R[x] }{(x) }.  $$
> Namely, there are homomorphisms $p_{n}: R[[x]]\twoheadrightarrow R[x] /(x^{n})$ for any ring $S$ with homomorphisms $f_{n}: S\to R[x]/(x^{n+1})$ which commute with the projections, then there is a unique homomorphism $f: S\to R[[x]]$ such that $f_{n}=p_{n}\circ f$ for all $n\in \omega$.

>[!proof]+

First we define the maps $\pi_{n}$. For each $n\in \mathbb{N}$ and $\sum a_kx^{k}\in R[[x]]$, define $p_{n}\coloneqq \sum a^{(n)}_{k}x^{k}$ where $$  a^{(n) }_k\coloneqq a_{k}\chi_{k< n}(k) =\begin{cases}  a_{k} & \text{if } k<n\\ 0 & \text{otherwise}  \end{cases}   $$
These are indeed ring homomorphisms, as may be easily verified. Then $p_{n}$'s give us the $n$-th partial polynomial of each power series.
Suppose we have maps $f_{n}: S\to R[x] /(x^{n})$ which commute with the given projections $$R[x] /(x^{k})\twoheadrightarrow R[x] /(x^{k-1}).$$
For $s\in S$, construct $a^{s}: \omega\to R$ as $a^{s}(k)\coloneqq\mathrm{coef}_{k}\circ f_{k}(s)$.

## Polynomial functions

For a [[Ring#Unital rings|unital ring]] $R$, every polynomial in $R[x]$ can be seen as a function $R\to R$, with the trivial definition that for $p(x)=\sum a_{n}x^{n}\in R[x]$, $p:R\to R$ is defined by $$  \forall r\in R, \quad p(r)\coloneqq \sum_{n\geq 0} a_{n}r^{n}.  $$
This gives us an evaluation function $\mathrm{eval}:R[x]\times R\to R$, where $\mathrm{eval}(p,r)\coloneqq p(r)$. Currying it another way, we see that for every $r\in R$ there is a function $\mathrm{ev}_{r}:R[x]\to R$. If $R$ is commutative then $\mathrm{ev}_{r}$ is a homomorphism for all $r\in R$.

>[!proposition]+ Evaluation homomorphism
> Given a unital ring $R$, for each $r\in R$, define $\mathrm{ev}_{r}:R[x]\to R$ by $\mathrm{ev}_{r}:p\mapsto p(r)$. Then $R$ is commutative if and only if $\mathrm{ev}_{r}$ is a homomorphism for all $r\in R$.

Note that $\mathrm{ev}_{r}$ always preserves addition, i.e. is a homomorphism $R[x]\to R$ in $\mathsf{Ab}$.

>[!proof]-
> ($\quad\Longrightarrow\quad$) Suppose $R$ is commutative. Then for any $r\in R$, if $p,q\in R[x]$ with $p(x)=\sum a_{n}x^{n}$ and $q(x)=\sum b_{n}x^{n}$, then $$  \begin{align} \mathrm{ev}_{r}(p)\mathrm{ev}_{r}(q) & = \left( \sum a_{n}r^{n} \right)\left( \sum b_{n}r^{n} \right) = \sum_{m,n\geq 0} a_{m}r^{n}b_{n}r^{n} \\  &= \sum_{n\geq 0} \sum_{k=0}^{n} a_{k}r^{k}b_{n-k}r^{n-k}  = \sum_{n\geq 0} \sum_{k=0}^{n} a_{k}b_{n-k}r^{n} = \mathrm{ev}_{r}(pq).     \end{align}  $$
> Also, $\mathrm{ev}_{r}(1)=1$. So $\mathrm{ev}_{r}:R[x]\to R$ is a homomorphism in $\mathsf{CRing}$.
> 
> ($\quad\Longleftarrow\quad$) Suppose $\mathrm{ev}_{r}$ is a homomorphism for all $r\in R$. Let $r,s\in R$. Let $p,q\in R$ with $p(x)=x$ (*i.e. $a_{n}=\delta_{1,n}$*) and $q(x)=s$ (*i.e. $b_{n}=s\delta_{0,n}$*). Then $p(x)q(x)=sx\in R[x]$. Now, we see that $$  rs = \mathrm{ev}_{r}(p)\mathrm{ev}_{r}(q) = \mathrm{ev}_{r}(pq) = sr.  $$
> Therefore $rs=sr$ for all $r,s\in R$, and $R$ is commutative. <p align="Right">$\blacksquare$</p>

