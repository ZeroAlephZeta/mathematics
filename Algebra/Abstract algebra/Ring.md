---
context:
  - "[[Abstract algebra]]"
  - "[[Ring theory]]"
tags:
  - algebra
  - abstract-algebra
  - ring-theory
---
## Definitions and kinds

>[!definition]+ Ring
> A *ring* $(R,+,*)$ is an [[Algebraic structures#Abelian group|Abelian group]] $(R,+)$ with a distributive multiplication $(*):R\times R\to R$, i.e. a set $R$ with binary operations $(+),(*):R\times R\to R$, called the *addition* and *multiplication* respectively, such that the following hold:
>1. For all $a,b\in R$, $a+b=b+a$.
>2. For all $a,b,c\in R$, $(a+b)+c=a+(b+c)$ and $a*(b*c)=(a*b)*c$.
>3. There is $0\in R$, called the *additive identity*, such that for all $a\in R$, $a+0=a$.
>4. For all $a\in R$ there is $(-a)\in R$ such that $a+(-a)=0$.
>5. For all $a,b,c\in R$, $a*(b+c)=(a*b)+(a*b)$ and $(a+b)*c=(a*c)+(b*c)$.

>[!remark]- Notation
> Additive inverses are denoted as negatives.
> We will always omit the multiplication symbol $(*)$ and go with the conventional concatenation notation (i.e. $ab$ instead of $a*b$) unless it is at the risk of ambiguity.
> When context is clear, we denote a ring just by the underlying set and omit the operations.
> Also, due to associativity, we will omit the use of parentheses in expressions whenever possible.

>[!remark]- Abelian addition
> The addition operation, if it forms a group $(R,+)$, has to be Abelian as well in general. Consider any $x,y,z\in R$. Then we see that $$  \begin{align}
(z+z)(x+y) & = (z+z)x+(z+z)y = zx+zx+zy+zy, \text{ and} \\
(z+z)(x+y) &  = z(x+y)+z(x+y) = zx+zy+zx+zy.
\end{align}  $$
> Therefore $zx+zy=zy+zx$, i.e. all elements with a common left factor commute in addition. If $R$ is [[#Unital rings|unital]] and $z=1$, then we see taht $x+y=y+x$ for all $x,y\in R$, i.e. $(R,+)$ is Abelian.
> All this directly derive from the both sided distributivity, therefore any compromise in commutativity of addition requires a compromise in distributivity.

>[!proposition]+ Basic properties
> Let $R$ be a ring.
>1. If $0\in R$ is the additive identity, then for all $r \in R$, $0r=r0=0$.
>2. For all $x,y\in R$, $(-x)y=x(-y)=-(xy)$.

>[!proof]-
>1. Since $0+0=0$, for $r\in R$, we see that $r 0+r 0= r0$ and $0r+0r=0r$. Therefore we have $r 0=0r=0$.
>2. Since $x+(-x)=0$, we see that $xy+(-x)y=0$, and since $y+(-y)=0$, we have $xy+x(-y)=0$, by the previous result. Therefore both are additive inverses of $xy$, i.e. $$  (-x)y = x(-y)=-(xy).  $$ <p align="Right">$\blacksquare$</p>

>[!corollary]+ Basic properties
>1. For all $x,y\in R$, $(-x)(-y)=xy$.
>2. If $R$ is [[#Unital rings|unital]] then for all $x\in R$, $(-x)=(-1)x$.

>[!definition]+ Trivial ring
> There is a unique singleton ring, i.e. that *trivial ring* $\left\{ * \right\}$ where $(*)+(*)=(*)$ and $(*)(*)=(*)$.

Note that this trivial ring is [[#Unital rings|unital]]. Also, every ring must be non-empty, being a group under addition.

### Unital rings

>[!definition]+ Unital ring
> A *unital ring* $(R,+,*)$ is an Abelian group $(R,+)$ with a [[Algebraic structures#Monoid|monoid]] $(R,*)$, i.e. a ring with a *mutliplicative identity* $1\in R$ such that $a*1=1*a=a$ for all $a\in R$.

Quite obviously, since $(R,*)$ is a monoid, the multiplicative identity of a unital ring is necessarily unique.

>[!proposition]+ Trivial ring
> For a unital ring $R$, if $1=0$ then necessarily $R=\left\{ 0 \right\}$ is trivial.

>[!proof]-
> Let $x\in R$. Then $x=1 x=0 x=0$. Therefore $R$ is trivial. <p align="Right">$\blacksquare$</p>

### Commutative rings

>[!definition]+ Commutative ring
> A *commutative ring* $(R,+,*)$ is a ring with a commutative multiplication, i.e. such that $r*s=s*r$ for all $r,s\in R$.

### Special elements in a ring

>[!definition]+ Idempotent
> An element $i\in R$ is an *idempotent* if $i=i^{2}\coloneqq ii$.

>[!definition]+ Zero divisors
> In a ring $R$, an element $a\in R\setminus \left\{ 0 \right\}$ is called a
>- *left zero divisor* if there is $b\in R\setminus \left\{ 0 \right\}$ such that $ab=0$,
>- *right zero divisor* if there is $b \in R\setminus \left\{ 0 \right\}$ such that $ba=0$.
> 
> For $a,b\in R\setminus \left\{ 0 \right\}$ if $ab=0$ then $(a,b)$ is a *zero divisor pair*
> An element is a *both sided zero divisor* if it is both a left zero divisor and a right zero divisor. An element is just called a *zero divisor* if it is a left zero divisor or a right zero divisor.

^4731f4

>[!proposition]+ Characterisation
> 1. A nonzero element $x\in R\setminus \left\{ 0 \right\}$ of a ring $R$ is **not** a left zero divisor if and only if $\rho_{x}:R\to R$ defined by $\rho_{x}(r)\coloneqq rx$ is a surjection.
> 2. A nonzero element $x\in R\setminus \left\{ 0 \right\}$ of a ring $R$ is **not** a right zero divisor if and only if $\lambda_{x}:R\to R$ defined by $\lambda_{x}(r)\coloneqq xr$ is a surjection.

^333f9c

>[!proof]+ 
> #d 

>[!definition]+ Nilpotent
> In a ring $R$ an element $n\in R$ is *nilpotent* if there is $k\in \mathbb{N}$ such that $n^{k}=0$.
> The least $k_{0}\in \mathbb{N}$ such that $n^{k_{0}}=0$ is called the *index of nilpotency* of the nilpotent $n$.

>[!definition]+ Units
> For a [[#Unital rings|unital]] ring $R$, an element $u$ is called a
>- *left unit* if there is $v\in R$ such that $uv=1$, i.e. if $u$ is **right**-invertible.
>- *right unit* if there is $v\in R$ such that $vu=1$, i.e. $u$ is **left**-invertible.
>- *unit* if there is $u ^{-1}\in R$ such that $uu^{-1}=u^{-1}u=1$.

>[!proposition]+ Group of units
> For a [[#Unital rings|unital]] ring $R$, the set of units $$  R^{\times }\coloneqq \left\{ u\in R \mid  \exists u ^{-1}\in R: uu^{-1}=u^{-1}u=1 \right\}  $$
> is a group under multiplication, with identity $1$.

>[!proof]-
> Let $u,v\in R^{\times}$. Then there is $v^{-1}u^{-1}\in R$ such that $(uv)(v^{-1}u^{-1})=(v^{-1}uv^{-1})(uv)=1$. Therefore $uv\in R^{\times}$. Multiplication is associative by definition of the ring. There is the identity unit $1\in R^{\times}$ since $1\cdot 1=1$. Moreover, if $u\in R^{\times}$, then $u^{-1}\in R^{\times}$ as well since there is $u\in R$ such that $u^{-1}u=uu^{-1}=1$. Therefore $R^{\times}$ is a group under multiplication. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Trivial results
>2. Every nilpotent element is a both sided zero divisor.
>3. The additive identity $0$ is the only possible nilpotent in any ring with potency $1$.
>4. The additive identity $0$ is a both-sided zero divisor.
>5. If an element is both left inveritble and right invertible then the inverse is unique.
>6. A unit is never a zero divisor.
>7. The only idempotent unit is the multiplicative identity.
>8. For a [[#Commutative rings|commutative]] [[#Unital rings|unital]] ring $R$, the group $R^{\times}$ is abelian.

### Integral domains

>[!definition]+ Integral domain
> A [[#Commutative rings|commutative]] [[#Unital rings|unital]] ring $R$ is an integral domain if it has no nonzero zero divisors, i.e. for all $a,b\in R$, $$  ab=0 \iff a=0\text{ or } b=0 . $$

>[!proposition]+ Basic properties
>1. **Cancellation.** For an integral domain $R$, and $a,b,c\in R$ with $a\ne 0$, $$  \begin{align} ab = ac \quad  & \Rightarrow \quad b=c, \text{ and}\\ ba= ca \quad  & \Rightarrow  \quad b=c. \end{align}  $$
>2. The only idempotents in an integral domain $R$ are the identities $0$ and $1$.

>[!proof]-
>1. Suppose $a\ne 0$ with $a,b,c\in R$, an integral domain. If $ab=ac$ then $a(b-c)=0$. So $b-c=0$, i.e. $b=c$. If $ba=ca$ then $(b-c)a=0$, so again $b=c$, since $R$ is an integral domain.
>2. In any ring $0$ is clearly an idempotent. If $r\in R$, an integrl domain, and $r\ne 0$, and if $r^{2}=r$, then by cancellation $r=1$ necessarily. <p align="Right">$\blacksquare$</p>

## Examples

The first and simplest example of a ring is the *zero ring* $\left\{ 0 \right\}$. It is initial in $\mathsf{Rng}$ and is final in both $\mathsf{Rng}$ and $\mathsf{Ring}$. 
The most obvious example of a ring is $\mathbb{Z}$ with the usual addition and multiplication on it. In fact, $\mathbb{Z}$ is initial in $\mathsf{Ring}$ (unital rings).

#### Function rings

Given a ring $R$ and a set $X$, the collection $R^{X}$ of functions $X\to R$ forms a ring with pointwise addition and multiplication. In fact if $R$ is commutative then it forms an [[Algebraic structures#Algebra|algebra]] over $R$ by the inclusion map $R\hookrightarrow R^{X}$ sending each element to the corresponding constant function.

1. If the base ring $R$ is unital then so is $R^{X}$, with the unit being the corresponding constant function to the unit.
2. The base ring $R$ is commutative if and only if $R^{X}$ is.

##### Monoid rings

When the set $X$ is a monoid $M$ instead, there are a few ways to go about it. Of course the function ring $R^{M}$ exists. This does not use the fact that $M$ is a monoid. To use that we define a different product on $R^{M}$:

Given functions $f,g\in R^{M}$, define the *convolution* $f*g\in R^{M}$ by $$  (f*g) (x) \coloneqq \sum_{yz=x} f(y) g(z) .  $$
The notation being used warrants explanation. Take the set $m^{-1}\left\{ x \right\}\coloneqq\left\{ (y,z)\in M\times M\mid yz=x \right\}$ (the preimage under the monoid operation $m: M\times M\to M$) and the function $(f\times g)_{x}: m^{-1}\left\{ x \right\}\to R$ given by $(y,z)\mapsto f(y)g(z)$. In order to [[Monoid#^d14aff|sum]] this function, we need that $(f\times g)_{x}$ has finite support. We investigate this situation further.

>[!proposition]- Finite support of product
> Let $M$ be a monoid and $R$ be a ring. Let $f,g: M\to R$ be functions. Consider the function $f\times g:M\times M\to R$ given by $(x,y)\mapsto f(x)g(y)$, and for all $x\in M$, denote the restriction of $(f\times g)$ to $m^{-1}\left\{ x \right\}$ by $(f\times g)_{x}$.
> 1. The [[Monoid#^91b849|support]] is given by $$  \mathrm{supp}(f\times g) \subseteq \mathrm{supp}(f)\times \mathrm{supp}(g),  $$
>    with equality if and only if $\mathrm{im}(f)\times\mathrm{im}(g)$ has no [[Ring#^4731f4|zerodivisor pair]].
> 2. We have the chain of implications ($1\Rightarrow 2\Rightarrow 3$) as follows.
> 	1. The ring $R$ has no zerodivisors.
> 	2. No image $\mathrm{im}(f)$ contains a zerodivisor for $f: M\to R$.
> 	3. There is no zerodivisor pair in $\mathrm{im}(f)\times \mathrm{im}(g)$.

^157421

>[!proof]-
> 1. Suppose $(y,z)\in \mathrm{supp}(f\times g)$. Then $f(y)g(z)\ne 0$, which implies that $f(y)\ne 0$ and $g(z)\ne 0$, so $(y,z)\in \mathrm{supp}(f)\times \mathrm{supp}(g)$.
>    If $(f(y),g(z))\in \mathrm{im}(f)\times \mathrm{im}(g)$ is a zerodivisor pair then we see that $(y,z)\in \mathrm{supp}(f)\times \mathrm{supp}(g)$ but $(y,z)\not\in \mathrm{supp}(f\times g)$ since $f(y)g(z)=0$, so equality cannot hold.
>    If $\mathrm{im}(f)\times \mathrm{im}(g)$ contains no zerodivisor pair, and $(y,z)\in \mathrm{supp}(f)\times \mathrm{supp}(g)$ then we have $f(y)g(z)\ne 0$ so $(y,z)\in \mathrm{supp}(f\times g)$, i.e. the equality holds.
> 2. If $R$ has no zerodivisors then no image $\mathrm{im}(f)\subseteq R$ contains a zerodivisor. If $\mathrm{im}(f)$ and $\mathrm{im}(g)$ have no zerodivisors then then $\mathrm{im}(f)\times \mathrm{im}(g)$ does not have a zerodivisor pair. <p align="Right">$\blacksquare$</p>

Since [[Monoid#^ce04fa|we know]] that $$  \mathrm{supp}(f\times g)_{x} = m^{-1}\left\{ x \right\}\cap \mathrm{supp}(f\times g) \subseteq m^{-1}\left\{ x \right\}\cap [\mathrm{supp}(f)\times \mathrm{supp}(g)] ,  $$
we can find **sufficient** conditions for $\mathrm{supp}(f\times g)_{x}$ to be finite, namely if both $f$ and $g$ have finite support, or $m^{-1}\left\{ x \right\}$ is finite. Anything stronger than that starts to lose generality.

If we only consider function $f: M\to R$ with finite support then we obtain the *monoid-ring* $R[M]$. Otherwise we obtain a condition on $M$, that for each $x\in M$ there be only finitely many pairs $y,z\in M$ such that $yz=x$, equivalently if every element has finitely many divisors. Such monoids are *[finite decomposition monoids](https://math.stackexchange.com/a/4715778/1607483)* If $M$ is a group then this condition is equivalent to it being finite. Therefore this analogous construction is not commonly used for groups, and only group-rings are used, since most groups over which these constructions are made are infinite.

>[!definition]+ Monoid-ring
> Given a ring $R$ and a [[Algebraic structures#Monoid|monoid]] $G$ with operation $m:M\times M\to M$, define the *monoid-ring* $R[G]$ of functions $G\to R$ of [[Monoid#^dc5f0a|finite support]]. Addition is defined pointwise, $$  \forall f,g\in R[G] ,x\in G,\quad (f+g) (x) \coloneqq f(x) +g(x) .  $$
> The multiplication on $R[G]$ is defined by *convolution*: $$  \forall f,g\in R[G] ,x\in G,\quad (f*g) (x) \coloneqq \sum_{yz=x} f(y) g(z) \coloneqq \sum_{m^{-1}\left\{ x \right\}} f\times g,  $$
> where we define $f\times g:G^{2}\to R$ by $(a,b)\mapsto f(a)g(b)$.

>[!proposition]+ Well-definedness and basic properties
> Consider a ring $R$ and monoid $G$ with operation $m: G\times G\to G$.
> 1. If $f,g: G\to R$ have finite support, then $f*g:G\to R$ is well-defined and also has finite support.
> 2. Under the addition and multiplication defined above, $R[G]$ is indeed a ring.
> 3. The monoid-ring $R[G]$ is unital if and only if $R$ is unital.
> 4. The monoid-ring $R[G]$ is commutative if and only if $R$ is commutative.
> 5. If $R$ is unital then there are canonical embeddings $R\hookrightarrow R[G]$ and $G\hookrightarrow R[G]$.
> 6. If $R$ is unital then any monoid homomorphism $f: G\to S$ to an $R$-algebra $S$ extends uniquely to an $R$-algebra homomorphism $\varphi: R[G]\to S$ such that $\varphi\vert_{G}=f$.

THE PROOF BELOW IS INCOMPLETE.

>[!proof]-
> We dissolve the enumeration for convenience.
> 
> >[!claim]+ 
> > If $f,g$ have finite support then the convolution $(f,g)\mapsto f*g$ is well-defined. In particular, the summation defining it is finite.
> 
> >[!proof]-
> > Note that $$  (f*g) (x) = \sum_{yz=x} f(y) g(z) = \sum_{m^{-1}\left\{ x \right\}} (f\times g) .  $$
> > [[#^157421|Since]] $\mathrm{supp}(f\times g)\subseteq \mathrm{supp}(f)\times \mathrm{supp}(g)$ is finite, we conclude that this sum over $\mathrm{supp}(f\times g)\cap m^{-1}\left\{ x \right\}$ is finite too, hence $f*g$ is well-defined. <p align="Right">$\blacksquare$</p>
> 
> >[!claim]+ 
> > If $f,g$ have finite support then so does $f*g$. In particular, $$  \mathrm{supp}(f*g)\subseteq m[ \mathrm{supp}(f\times g)] .  $$
> 
> >[!proof]-
> > If $x\not\in m[\mathrm{supp}(f\times g)]$ and $yz=x$ then $(y,z)\not\in \mathrm{supp}(f\times g)$, so $f(y)g(z)=0$. This means $m^{-1}\left\{ x \right\}\cap \mathrm{supp}(f\times g)=\emptyset$ and $(f*g)(x)=0$, so $x\not\in \mathrm{supp}(f*g)$. Therefore $$\mathrm{supp}(f*g)\subseteq m[\mathrm{supp}(f\times g)].$$
> > In particular, since $\mathrm{supp}(f\times g)\subseteq \mathrm{supp}(f)\times \mathrm{supp}(g)$ is finite, its image is also finite, hence $\mathrm{supp}(f*g)$ is finite. <p align="Right">$\blacksquare$</p>
> 
> Addition in $R[G]$ does form an Abelian group very obviously.
> 
> >[!claim]+ 
> > The convolution product defined on $R[G]$ is associative.
> 
> >[!proof]-
> > The primary heuristic is to do something like $$  \begin{align} ((f*g) *h) (x) & = \sum_{dc=x} \sum_{ab=d} f(a) g(b) h(c) \\ & = \sum_{abc=x} f(a) g(b) h(c)\\ &  = \sum_{ad=x} \sum_{bc=d} f(a) g(b) h(c)  = (f*(g*h) ) (x) . \end{align}    $$
> > We analogously define $m_{3}:G^{3}\to R$ to be the (associative) operation, and $f\times g\times h$ by $(a,b,c)\mapsto f(a)g(b)h(c)$. Notice that $(f\times g\times h)$ also has finite support, and [[#^157421|similarly]], $$\mathrm{supp}(f\times g\times h)\subseteq \mathrm{supp}(f)\times \mathrm{supp}(g)\times \mathrm{supp}(h).$$
> > Then we see that $$  \sum_{abc=x} f(a) g(b) h(c) = \sum_{m_{3}^{-1}\left\{ x \right\}} f\times g\times h.   $$
> > Now for all $x\in G$ we write $$  m_{3}^{-1}\left\{ x \right\} = \coprod_{(d,c) \in m^{-1}\left\{ x \right\}} [m^{-1}\left\{ d \right\}\times \left\{ c \right\}] = \coprod_{(a,d) \in m^{-1}\left\{ x \right\}} [\left\{ a \right\}\times m^{-1}\left\{ d \right\}] .  $$
> > Therefore we can [[Monoid#^ad2b20|split the sum]] as $$  \begin{align}  \sum_{abc=x} f(a) g(b) h(c)  & \coloneqq \sum_{m_{3}^{-1}\left\{ x \right\}} f\times g\times h   = \sum_{(d,c) \in m^{-1}\left\{ x \right\}}\left[ \sum_{m^{-1}\left\{ d \right\}\times \left\{ c \right\}} f\times g\times h \right] \\ & = \sum_{(d,c) \in m^{-1}\left\{ x \right\}} \left[ \sum_{(a,b) \in m^{-1}\left\{ d \right\} } \sum_{c\in \left\{ c \right\}} f(a) g(b) h(c)  \right]\\ & = \sum_{(d,c) \in m^{-1}\left\{ x \right\}} \left[ \sum_{ m^{-1}\left\{ d \right\}} f\times g \right]h(c) =  \sum_{m^{-1}\left\{ x \right\}} (f*g) \times h = ((f*g) *h) (x) .     \end{align}  $$
> > Similarly, $$  \begin{align}  \sum_{abc=x} f(a) g(b) h(c)  & \coloneqq \sum_{m_{3}^{-1}\left\{ x \right\}} f\times g\times h   = \sum_{(a,d) \in m^{-1}\left\{ x \right\}}\left[ \sum_{\left\{ a \right\}\times m^{-1}\left\{ d \right\}} f\times g\times h \right] \\ & = \sum_{(a,d) \in m^{-1}\left\{ x \right\}} \left[ \sum_{a\in \left\{ a \right\}}\sum_{(b,c) \in m^{-1}\left\{ d \right\} }  f(a) g(b) h(c)  \right]\\ & = \sum_{(a,d) \in m^{-1}\left\{ x \right\}} \left[f(a)  \sum_{ m^{-1}\left\{ d \right\}} g\times h \right] =  \sum_{m^{-1}\left\{ x \right\}} f\times (g*h)  = (f*(g *h)) (x) .     \end{align}  $$
> > Therefore $(f*g)*h=f*(g*h)$. <p align="Right">$\blacksquare$</p>
> 
> >[!claim]+ 
> > The convolution product distributes over pointwise addition in $R[G]$.
> 
> >[!proof]-
> > First we show that for $f,g,h\in R[G]$, we have $f\times(g+h)=(f\times g)+(f\times h)$.
> > For all $(a,b)\in G^{2}$, we see that $$  [f\times (g+h) ] (a,b) = f(a) [g+h] (b) = f(a) g(b) + f(a) h(b) = [(f\times g) +(f\times h) ] (a,b) .    $$
> > [[Monoid#^27581b|Therefore]], we have $$  \begin{align} [f*(g+h) ] (x)  &  = \sum_{m^{-1}\left\{ x \right\}} [f\times (g+h) ] = \sum_{m^{-1}\left\{ x \right\}} [(f\times g) +(f\times h) ] \\ & = \sum_{m^{-1}\left\{ x \right\}} f\times g+\sum_{m^{-1}\left\{ x \right\}} f\times h = [(f*g) +(f*h) ] (x) .  \end{align}  $$
> > This shows that $f*(g+h)=(f*g)+(f*h)$. The other part is exactly similar. <p align="Right">$\blacksquare$</p>
> 
> Therefore the monoid ring is indeed a ring.
> 
> >[!claim]+ 
> > The monoid-ring $R[G]$ is unital if and only if $R$ is unital.
> 
> >[!proof]-
> > ($\quad\Longleftarrow\quad$) Suppose $1\in R$ is the unit. Then the function $\hat{e}$ given by $e\mapsto 1$ and $e\ne r \mapsto0$ is the unit of $R[G]$. This is because for all $f\in R[G]$, we have $$  (f*\hat{e}) (x) = \sum_{yz=x} f(y) \hat{e}(z) = f(x)\hat{e}(e) = f(x) ,    $$
> > and similarly $\hat{e}*f=f$.
> > 
> > ($\quad\Longrightarrow\quad$) Either $R=\left\{ 0 \right\}$ is the zero ring (whence it is unital) or there is $r\in R\setminus \left\{ 0 \right\}$. Define $\hat{r}\in R[G]$ by $e\mapsto r$ and $e\ne g\mapsto 0$. If $u\in R[G]$ is the unit, then we see that $$  r = \hat{e}(e) = (\hat{e}*u) (e) = \sum_{xy=e} \hat{e}(x) u(y) = \hat{e}(e) u(e) = ru(e) ,    $$
> > and similarly, $r=u(e)r$. Therefore we see that for all $r\in R$, $u(e)r=ru(e)=r$, so indeed $1\coloneqq u(e)$ is the unit of $R$. <p align="Right">$\blacksquare$</p>
> 
> >[!claim]+
> > The monoid ring $R[G]$ is commutative if and only if both $R$ and $G$ are commutative.
> 
> >[!proof]+
> > ($\quad\Longleftarrow\quad$) If $R$ and $G$ are commutative, then notice that $$  (f*g) (x) = \sum_{yz=x} f(y) g(z) = \sum_{zy=x} g(z) f(y) = (g*f) (x) ,   $$
> > so $R[G]$ is commutative.
> > 
> > ($\quad\Longrightarrow\quad$) If $R[G]$ is commutative, then #d
> 
> For the last part, for all $r\in R$ consider $\hat{r}\in R[G]$ as defined above, by $e\mapsto r$ and $e\ne g\mapsto 0$. Then $\hat{r}+\hat{s}=\widehat{r+s}$, and $\hat{r}* \hat{s}=\widehat{rs}$, and moreover $\hat{1}$ is the identity in $R[G]$. Also, for $g\in G$ we have $\tilde{g}\coloneqq\chi_{\left\{ g \right\}}\in R[G]$. Notice that $\tilde{g}*\tilde{h}=\widetilde{gh}$, and $\tilde{e}=\hat{1}$ is the identity. #d

[[Polynomials]] over a unital ring are a special case of monoid rings, where the monoid is the additive monoid $\mathbb{N}$.

>[!definition]+ Total ring of monoid
> Given a ring $R$ and a [finite decomposition monoid](https://math.stackexchange.com/a/4715778/1607483) $G$ with operation $m:M\times M\to M$, the *total-ring* $R[[G]]$ of $G$ is $R^{G}$, the set of functions. Addition is defined pointwise, $$  \forall f,g\in R[G] ,x\in G,\quad (f+g) (x) \coloneqq f(x) +g(x) .  $$
> The multiplication on $R[[G]]$ is defined by *convolution*: $$  \forall f,g\in R[G] ,x\in G,\quad (f*g) (x) \coloneqq \sum_{yz=x} f(y) g(z) \coloneqq \sum_{m^{-1}\left\{ x \right\}} f\times g,  $$
> where we define $f\times g:G^{2}\to R$ by $(a,b)\mapsto f(a)g(b)$.

#### Endomorphism rings

>[!proposition]+ $\mathrm{End}_{\mathsf{Ab}}$ rings
> For an Abelian group $G$, the homomorphisms $G\to G$ form a unital ring $\mathrm{End}_{\mathsf{Ab}}(G)$.

>[!proof]-
> Firstly, $\mathrm{End}_{\mathsf{Ab}}(G)$ is an Abelian group since for any $f,g\in \mathrm{End}_{\mathsf{Ab}}(G)$, we can form $f+g$ given by $(f+g)(x)\coloneqq f(x)+g(x)\in G$ for all $x\in G$. Then for the zero map $0:x\mapsto 0$, we see that $f+0=0+f=f$ for all $f:G\to G$. Moreover, there is $-f: G\to G$ as well, given by $(-f)(x)\coloneqq-f(x)\in G$ for all $x\in G$, and $f+(-f)=0\in \mathrm{End}_{\mathsf{Ab}}(G)$.
> 
> Composition defines a bilinear multiplication on $\mathrm{End}_{\mathsf{Ab}}(G)$. For $f,g,h\in \mathrm{End}_{\mathsf{Ab}}(G)$, for $x\in G$, $$  \begin{align} f\circ (g+h)(x) & \coloneqq f((g+h)(x))  =f(g(x)+h(x))=(f\circ g)(x)+(f\circ h)(x),\text{ and}\\ (g+h)\circ f(x) & =(g+h)(f(x))=g(f(x))+h(f(x))=(g\circ f)(x)+(h\circ f)(x). \end{align}  $$
> Moreover the identity is the identity map $\mathrm{id}_{G}\in \mathrm{End}_{\mathsf{Ab}}(G)$. Therefore $\mathrm{End}_{\mathsf{Ab}}(G)\in \mathsf{Ring}$. <p align="Right">$\blacksquare$</p>

