---
context:
  - "[[Linear algebra]]"
  - "[[Vector space]]"
tags:
  - algebra
  - linear-algebra
---
Vector spaces are abelian groups, hence are monoids. Therefore we can define the [[Monoid#^91b849|support]] of an indexed collection of vectors and of a function from a set to a vector space.

## Span

>[!definition]+ Linear combination
> Given a subset $C\subseteq V$ of a [[vector space]] $V$ over $\mathbb{F}$, a *linear combination* of $C$ is a vector $$  \sum_{v\in C} \alpha_{v}v \quad \text{where } \left\{ \alpha_{v}\in \mathbb{F}\mid v\in C \right\}\text{ has finite support.}  $$

^c47ae1

>[!definition]+ Span
>The set of all linear combinations of a subset $C\subseteq V$ of $V$ over $\mathbb{F}$ is called the *span* of $C$.
>$$\mathrm{span}(C)\coloneqq  \left\{ \ \sum_{v\in C} a_{v}v  \mid \left\{ a_{v} \right\}_{v\in C}\text{ has finite support } \right\}. $$
> It is defined that $\mathrm{span}(\emptyset):=\{ 0 \}$.

^ba3093

>[!proposition]+ Span is the smalest containing subspace
> For any subset $C\subseteq V$, $\mathrm{span}(C)$ is a [[Subspaces#^c6b9ec|subspace]] of $V$ and for a subspace $U\subseteq V$ if $C\subseteq U$ then $\mathrm{span}(C)\subseteq U$.

>[!proof]-
> First we show that $\mathrm{span}(C)$ is a subspace of $V$.
> >[!proof]- 
> > Consider $\lambda\in \mathbb{F}$ and $\sum\alpha_{v}v,\sum\beta_{v}v\in \mathrm{span}(C)$, and let $C_{1},C_{2}\subseteq C$ be the two finite sets such that $$  \alpha_{u}=0\text{ and } \beta_{v}=0\quad \forall u\in C\setminus C_{1},v\in C\setminus C_{2}.  $$
> > Then we see that $\alpha_{v}+\lambda\beta_{v}=0$ for all $C\setminus(C_{1}\cup C_{2})$ with $C_{1}\cup C_{2}$ being finite, i.e. $\left\{ \alpha_{v}+\lambda\beta_{v}\mid v\in C \right\}$ has finite support. Therefore $$\sum_{v\in C}\alpha_{v}v +\lambda \sum_{v\in C}\beta_{v}v =   \sum_{v\in C}(\alpha_{v}+\lambda\beta_{v})v\in \mathrm{span}(C),$$
> > so by the [[Subspaces#^4ff93e|subspace criterion]], we see that $\mathrm{span}(C)$ is a subspace. <p align="Right">$\blacksquare$</p>
> 
> Now we show that it is the minimal subspace containing $C$, i.e. if $C\subseteq U\subseteq V$ with subspace $U$ then $\mathrm{span}(C)\subseteq U$.
> >[!proof]- 
> > Suppose a subspace $U$ of $V$ contains $C$. Let $\sum \alpha_{v}v\in \mathrm{span}(C)$ with $\left\{ \alpha_{v}:v\in C \right\}$ of finite support. Let the corresponding finite set be indexed by $\left\{ 1,\dots,n \right\}$ with $n\in \mathbb{N}$. Since $v_{i}\in C\subseteq U$, [[Subspaces#^31337e|we know]] that $\sum \alpha_{v}v=\sum_{i=1}^{n}\alpha_{i}v_{i}\in U$. Therefore $\mathrm{span}(C)\subseteq U$. <p align="Right">$\blacksquare$</p>
> 
> That completes the proof. <p align="Right">$\blacksquare$</p>

If $\mathrm{span}(L)=V$, then we say that $L$ *spans* $V$.


>[!definition]+ Spanning set
> Given a vector space $V$, a subset $B\subseteq V$ is called a *spanning (sub)set* of $V$ if $\mathrm{span}(B)=V$.

## Linear independence

>[!definition]+ Linear independence
> Given a vector space $V$, a subset $L\subseteq V$ of non-zero vectors, i.e. such that $0\not\in L$, is *linearly independent* if the collection $\left\{ \mathrm{span}\left\{ v \right\} \mid v\in L \right\}$ of subspaces of $V$ is [[Subspaces#^2223fb|independent]].

^f72b0c

Similarly linear dependence is defined by the negation of the definition above.

>[!proposition]+ Characterisation of independence
> 

>[!lemma]+ Linear dependence
> In a vector space $V$, if $\left\{ v_{1},\dots,v_{n} \right\}\subseteq V$ is linearly dependent then there is $k\leq n$ such that $v_{k}\in \mathrm{span}\left\{ v_{1},\dots,v_{k-1} \right\}$.

^18f969

>[!proof]+
> 

## Finitely spanned spaces

>[!definition]+ Finitely spanned vector space
> A vector space is said to be *finitely spanned* if there is a finite subset $S\subseteq V$ such that $V=\mathrm{span}(S)$.

>[!proposition]+ Independent sets are smaller than spanning sets
> If $L\subseteq V$ is linearly independent and $B\subseteq V$ spans $V$, then $|L|\le|B|$. We assume that $B$ is finite.

^446750

>[!proof]- 
> Let the sets be enumerated, as $B=\{ u_{1},\dots,u_{m} \}$ and $L=\{ v_{1},\dots,v_{n} \}$ and we wish to show that $n\le m$. We do so by perpetually replacing vectors in $B$ by vectors in $L$ until it is exhausted. Firstly, we notice that $0\ne v_{1}\in \mathrm{span}(B)$, so $B':=\{ v_{1},u_{1},\dots,u_{m} \}$ is linearly dependent, and there is some $u_{k}\in \mathrm{span}\{ v_{1},u_{1},\dots,u_{k-1} \}$ (by the [[Span and independence#^18f969|linear dependence lemma]]), so we define $B_{1}:=B'\setminus \{ u_{k} \}$ and observe that $B_{1}$ is still a spanning set and that $|B|=|B'|$
> Similarly, having defined $B_{i}$ with $1\le i< n$, we consider $B_{i}':=\{v_{1},\dots,v_{i+1},\dots, u_{l}  \}$ which is again linearly dependent and there is some $u_{k}\in \mathrm{span}\{ v_{1},\dots,v_{i+1},\dots,u_{k-1} \}$, so we similarly define $B_{i+1}:=B_{i}'\setminus \{ u_{k} \}$, and continue like this until $v_{n}$ has been added. This is possible and will not terminate before, since $L$ is linearly independent, so it will not be a case that $B_{i}$ (with $i<n$) would be a spanning set but $B_{i}\cap B=\emptyset$, because, again, no subset of $L$ spans the rest of $L$. Therefore, it is possible to have $L\subseteq B_{n}$ with $|B_{n}|=|B|$, so therefore $|L|\le|B|$. <p align="Right">$\blacksquare$</p>
 
> [!proposition]+ Finite dimensional subspaces
> If a vector space $V$ has a finite spanning subset then every subspace of it also has a finite spanning subset.

^fe9526

>[!proof]-
> Suppose $B$ is an independent subset of the subspace $U\subseteq V$. We subsequently construct a sequence of sets, each a subset of the next, and each of them linearly independent. Choose $u_{1}\in U\setminus \mathrm{span}(B)$, and define $B_{1}:=B\cup \{ u_{1} \}$. Similarly, having defined $B_{k}$, define $B_{k+1}:=B_{k}\cup \{ u_{k+1} \}$, where $u_{k+1}\in U\setminus \mathrm{span}(B_{k})$, unless $\mathrm{span}(B_{k})=U$, in which case we terminate. Notice that all the sets constructed thus far are linearly independent (in $V$) and therefore finite, and the process necessarily terminates after finitely many steps, so that we do not need to use [[Zorn's lemma]]. So when the process terminates, we have found a finite spanning set of the subspace $U$ as well. <p align="Right">$\blacksquare$</p>

