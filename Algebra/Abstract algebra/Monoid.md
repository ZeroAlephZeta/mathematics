---
context:
  - "[[Abstract algebra]]"
tags:
  - algebra
  - abstract-algebra
---
## Definitions

>[!definition]+ Monoid
> A *monoid* $(G,*)$ is a set $G$ with an associative binary operation $(*):G\times G\to G$ and a both-sided identity $e\in G$ for $(*)$, i.e.
> 1. $\forall a,b,c\in G, \; a*(b*c)=(a*b)*c$, and
> 2. $\exists e\in G:\forall a\in G,\;a*e=e*a=a$.

>[!remark]- Notation
> The identity (which we shall presently show unique) of a monoid $G$ is often denoted $e_{G}$.
> We will always omit the symbol for the monoid operation $(*)$ and go with the conventional concatenation notation (i.e. $ab$ instead of $a*b$) unless it is at the risk of ambiguity. As a result we usually refer to a monoid just by the underlying set when the operation is clear from context.
> Also, due to associativity, we will omit the use of parentheses in expressions whenever possible.

>[!proposition]- Uniqueness
> The identity of a monoid is unique.

^b5cb6f

>[!proof]-
> Suppose $e,e'\in G$ are identities of a monoid $(G,*)$. Then $$  e = ee' = e'.  $$ <p align="Right">$\blacksquare$</p>

#### Product notation

>[!definition]+ Finite product
> For $n\in \mathbb{N}$ and function $f:\mathbb{N}_{n}\to M$ to a monoid $(M,*)$, we define the *finite product* $\displaystyle{  \prod_{i=1}^{n} f(i)  }\in M$ [[Principle of mathematical induction|inductively]]:
>1. If $n=1$, then $\prod_{i=1}^{1} f(i)\coloneqq f(1)$.
>2. For $n\in \mathbb{N}$, we define $$  \prod_{i=1}^{n+1} f(i) = \left( \prod_{i=1}^{n} f(i) \right)*f(n+1).  $$

>[!corollary]+ Finite indexed set
> For a finite indexed set $T=\left\{ t_{1},\dots,t_{n} \right\}$ and a function $f:T\to G$ to a monoid $(G,*)$, we can also define $\prod_{i=1}^{n}f(t_{n})$ inductively as follows:
>3. $\prod_{i=1}^{1}f(t_{i})\coloneqq f(t_{1})$, and
>4. for $k\in \mathbb{N}$, $\prod_{i=1}^{k+1}f(i)=\left( \prod_{i=1}^{k} f(t_{i}) \right)*f(t_{k+1})$.

>[!remark]+ Sum notation
> When the monoid in question is commutative, instead of $\prod$ we use the $\sum$ notation, writing the monoid additively.

##### Support

>[!definition]+ Support
> Given a monoid $(G,*)$ with identity $e\in M$, the *support* of a function $f:S\to M$ (for a set $S$) is defined as $$\mathrm{su p p}(f)\coloneqq \left\{ s\in S\mid f(s)\ne e \right\}.$$
> Similarly, for an [[indexed set]] $\left\{ x_{\lambda} \mid\lambda\in\Lambda \right\}$, the support is defined as $\left\{ \lambda\in\Lambda \mid x_{\lambda}\ne 0 \right\}$.

^91b849

>[!proposition]+ Support of restriction
> For sets $T\subseteq S$ and monoid $G$, and function $f: S\to G$, we have $$  \mathrm{supp}(f|_{T})=\mathrm{supp}(f)\cap T.  $$

^ce04fa

>[!proof]-
> $$  \mathrm{supp}(f|_{T})\coloneqq \left\{ t\in T \mid f(t) \ne e \right\} = \left\{ t\in S \mid t\in T \land (f(t) \ne e)   \right\} = T\cap \mathrm{supp}(f).  $$ <p align="Right">$\blacksquare$</p>

>[!definition]+ Finite support
> A function to or indexed subset of a monoid is said to have *finite* support if its support is [[Cardinality#^8cbb88|finite]].

^dc5f0a

>[!lemma]+ Characterisation of finite support
> For a monoid $(G,*)$ with identity $e$ and a set $S$, a function $f:S\to G$ has finite support if and only if there is a finite $T\subseteq S$ such that $f(s)=e$ for all $s\in S\setminus T$.

>[!proof]-
> ($\quad\Longrightarrow\quad$) Suppose $f:S\to G$ has finite support. Then $T\coloneqq \mathrm{su p p}(f)$ is such a subset, since $$  (\forall s\in S, \; f(s)\ne e \Rightarrow s\in T) \iff (\forall s\in S\setminus T,\; f(s)\ne e).  $$
> ($\quad\Longleftarrow\quad$) Suppose there is finite $T\subseteq S$ such that $f(s)=e$ for all $s\in S\setminus T$. Then $\mathrm{su p p}(f)\subseteq T$ because $$  \forall s\in S,\; s\not\in T \Rightarrow f(s) = 0 \Rightarrow  s\not\in \mathrm{sup  p}(f), \quad \text{so } S\setminus T\subseteq S\setminus \mathrm{su p p}(f).  $$ <p align="Right">$\blacksquare$</p>

>[!corollary]+ Finite set
> If the set $S$ or the indexing set $\Lambda$ is finite then trivially, any function $f: S\to X$ or indexed set $\left\{ x_{\lambda}\in X \mid\lambda\in\Lambda \right\}$ will have finite support.

##### Arbitrary sum/product

A monoid $(G,*)$ is said to be *commutative* if $ab=ba$ for all $a,b\in G$. In that case we sometimes write the operation additively as $a+b$ instead of $ab$.

>[!definition]+ Arbitrary sum
> Given a *commutative* monoid $(M,*)$ with identity $0$ and a function $f:S\to M$ of finite support, we define the *arbitrary sum* as $$  \sum _{s\in S}f(s) \coloneqq \sum _{i=1}^{n} f(t_{n}) \quad \text{where}\quad T=\left\{ t_{1},\dots ,t_{n} \right\}\text{ is the finite support of }f.   $$
> 
> The *empty sum* is defined to be the identity. $$  \sum_{s\in \emptyset }f(s) \coloneqq 0. $$

^d14aff

>[!definition]+ In a non-commutative monoid
> Given a monoid (non-commutative) $(M,*)$, a [[Order#^7d6dea|totally ordered]] indexing set $(S,\leq)$, and a function $f:S\to M$ of finite support, the operation on the function is defined as $$  \prod_{s\in S} f(s) \coloneqq \prod_{i=1}^{n}f(t_{n}) \quad \text{where}\quad T=\left\{ t_{1}<\dots <t_{n} \right\} \text{ is the finite support of }f.   $$

>[!proposition]+ Sum of disjoint union
> Given a commutative monoid $M$, set $S$ and function $f: S\to M$ of finite support, if there is a family $\left\{ T_{\alpha} \right\}_{\alpha\in\Lambda}\subseteq \mathcal{P}(S)$ such that $T_{\alpha}\cap T_{\beta}=\emptyset$ for $\alpha\ne \beta$, and $S=\coprod_{\alpha\in\Lambda}T_{\alpha}$, then the function $\Lambda\to M$ given by $$  \alpha \mapsto \sum_{t\in T_{\alpha}} f(t)   $$
> has finite support and $$  \sum_{s\in S} f(s) = \sum_{\alpha\in\Lambda} \sum_{t\in T_{\alpha}} f(t) .   $$

^ad2b20

>[!proposition]+ Sum of binary product
> Let $M$ be a commutative monoid, $A,B$ be sets, and $F:A\times B\to M$ be of finite support.
> 1. For all $a\in A$, the function $F(a,-):B\to M$ also has finite support.
> 2. The function $f:A\to M$ given by $f(a)\coloneqq \sum_{b\in B}F(a,b)$ has finite support.
> 3. We have $$  \sum _{(a,b) \in A\times B} F(a,b) = \sum _{a\in A}\sum_{b\in B}F(a,b) ,  $$
>    where the *double sum* is defined as $\sum_{A}\sum_{B}F(a,b)\coloneqq \sum_{a\in A}f(a)$.
> 4. Similarly, $$  \sum_{(a,b) \in A\times B} F(a,b)  = \sum_{b\in B}\sum_{a\in A} F(a,b) .  $$

>[!corollary]+ Sum of sums
> As a simpler special case we can say that $\sum[f+g]=\left[ \sum f \right]+\left[ \sum g \right]$.

^27581b

#### Monoid and categories

Define a [[Category|category]] $\mathcal{M}$ with a single object. Then $\mathrm{Mor}_{\mathcal{M}}$ is a monoid under the composition of morphisms. Composition is associative, and there is an identity morphism $\mathrm{id}$ such that for all $m\in \mathrm{Mor}_{\mathcal{M}}$, $m \mathrm{id}=\mathrm{id}m=m$. Such a category is also called a monoid.
In fact for any category $\mathsf{C}$ and any object $A\in \mathsf{C}$, we have a monoid $\mathrm{End}_{\mathsf{C}}(A)\coloneqq \mathrm{Hom}_{\mathsf{C}}(A,A)$, under composition of morphisms.

A [[#Monoid homomorphism|homomorphism]] can be seen as a functor from a monoid $\mathcal{M}$ to another monoid $\mathcal{N}$, since any such functor $F:\mathcal{M}\to \mathcal{N}$ defines a map $F:\mathrm{Mor}_{\mathcal{M}}\to \mathrm{Mor}_{\mathcal{N}}$ such that for all $m_{1},m_{2}\in \mathrm{Mor}_{\mathcal{M}}$, $F(m_{1}m_{2})=F(m_{1})F(m_{2})$, i.e. a homomorphism.

##### Monoid action

Given a monoid category $\mathcal{M}$, the left-action of the monoid $M\coloneqq \mathrm{Mor}_{\mathcal{M}}$ on any object of a category $\mathsf{C}$ can be seen as a functor from $\mathcal{M}$ to $\mathsf{C}$. Since $\mathcal{M}$ has a single object, such a functor has only a single object $X$ of $\mathsf{C}$ as its image, and by the definition of a functor, we have a homomorphism $\varphi:M\to \mathrm{End}_{\mathsf{C}}(X)$.

Similarly, the right-action of a monoid can be seen as a contravariant functor from the monoid $\mathcal{M}$, i.e. a functor $F:\mathcal{M}^{\mathrm{op}}\to \mathsf{C}$. This comes from the contravariance of the functor, as we have $F(m_{1}m_{2})=F(m_{2})F(m_{1})$ in this case.

## Monoid homomorphism

>[!definition]+ Homomorphism
> A *homomorphism* between monoids $(G,*)$ and $(H,\circ)$ is a function $\varphi:G\to H$ such that $\varphi(e_{G})=e_{H}$ and for all $a,b\in G$, $\varphi(ab) = \varphi(a) \varphi(b)$.

^454fd0

>[!proposition]- Identity
> For a monoid $(G,*)$, the identity function $\mathrm{id}_{G}:G\to G$ is a homomorphism.

>[!proof]-
> We see that $\mathrm{id}_{G}(e_{G})=e_{G}$ and for $a,b\in G$, $$  \mathrm{id}_{G}(ab) = ab = \mathrm{id}_{G}(a)\mathrm{id}_{G}(b).  $$
> Therefore $\mathrm{id}_{G}:G\to G$ is a homomorphism. <p align="Right">$\blacksquare$</p>

>[!proposition]- Composition
> For homomorphisms $\varphi: G\to H$ and $\psi:H\to K$, the compositon $\psi \circ\varphi:G\to K$ is a homomorphism as well.

>[!proof]-
> If $\varphi: G\to H$ and $\psi:H\to K$ are homomorphisms then we see that $$(\psi \circ\varphi)(e_{G}) =\psi (\varphi (e_{G}))=\psi(e_{H})= e_{K} ,$$
> and for all $a,b\in G$, $$  (\psi \circ \varphi)(ab) = \psi(\varphi(ab)) = \psi(\varphi(a)\varphi(b)) = \psi(\varphi(a))\psi(\varphi(b)) = (\psi \circ \varphi)(a)(\psi \circ \varphi)(b).  $$
> Therefore the composition $\psi \circ\varphi: G\to K$ is a homomorphism as well. <p align="Right">$\blacksquare$</p>

