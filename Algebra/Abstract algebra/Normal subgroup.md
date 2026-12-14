---
context:
  - "[[Abstract algebra]]"
  - "[[Algebra/Abstract algebra/Group theory]]"
tags:
  - algebra
  - abstract-algebra
  - group-theory
---

>[!definition]+ Normal subgroup
> Let $G$ be a group with subgroup $N\leq G$. Then $N$ is *normal in $G$*, or a *normal subgroup of $G$*, denoted $N\trianglelefteq G$, if corresponding left-cosets and right-cosets of $N$ are equal, i.e. for all $g\in G$, $$gN=Ng.$$

>[!proposition]+ Characterisation
> Let $G$ be a group with subgroup $N\leq G$. Then the following are equivalent:
>1. $N$ is normal in $G$.
>2. There is homomorphism $\varphi: G\to K$ for some group $K$ such that $N=\mathrm{ker}(\varphi)$.
>3. For all $g\in G$, $gN\subseteq Ng$.
>4. For all $g\in G$ and $n\in N$ there is $n'\in N$ such that $gn=n'g$.
>5. For all $g\in G$, $$  gNg^{-1} = \left\{ gng^{-1}:n\in N \right\} \subseteq N.  $$
>6. For all $g\in G$, $gNg^{-1}= N$.

>[!proof]-
> ($1\Rightarrow 2$)
> >[!proof]-
> > Consider the canonical projection $\pi: G\twoheadrightarrow G /N$ onto the [[Quotient group#^e566d8|quotient]]. We [[Quotient group#^664b2e|know]] that $N=\mathrm{ker}(\pi)$, so every normal subgroup is a kernel. <p align="Right">$\blacksquare$</p>
> 
> ($2\Rightarrow5$)
> >[!proof]- 
> > Suppose $N=\mathrm{ker}(\varphi)$ for some homomorphism $\varphi: G\to K$. Then for any $g\in G$ and $n\in N$, notice that $$  \varphi(gng^{-1}) = \varphi(g)\varphi(n)\varphi(g)^{-1} = e_{K}.  $$
> > Hence $gng^{-1}\in \mathrm{ker}(\varphi)=N$. Therefore for all $g\in G$, $gNg^{-1}\subseteq N$. <p align="Right">$\blacksquare$</p>
> 
> ($5\iff 6$)
> >[!proof]-
> > ($\quad\Longrightarrow\quad$) Suppose for all $g^{-1}\in G$, $g^{-1}Ng\subseteq N$. Then for all $g^{-1}ng\in N$ there is $n'\in N$ such that $g^{-1}ng=n'$, i.e. $n=gn'g^{-1}$. So for all $n\in N$, there is $gn'g^{-1}\in gNg^{-1}$ such that $n=gn'g^{-1}\in gNg^{-1}$.
> > ($\quad\Longleftarrow\quad$) If for all $g\in G$, $gNg^{-1}=N$, then for all $g\in G$, $gNg^{-1}\subseteq N$ as well. <p align="Right">$\blacksquare$</p>
> 
> ($5 \iff 4$)
> >[!proof]-
> > ($\quad\Longrightarrow\quad$) Suppose for all $g\in G$, $gNg^{-1}\subseteq N$, i.e. for all $gng^{-1}\in gNg^{-1}$, there is $n'\in N$ such that $gng^{-1}=n'$, i.e. $gn=n'g$. Therefore for all $g\in G$ and $n\in N$, there is $n'\in N$ such that $$  gn=n'g.  $$
> > ($\quad\Longleftarrow\quad$) Suppose for all $g\in G$ and $n\in N$ there is $n'\in N$ such that $gn=n'g$. Then $gng^{-1}=n'\in N$, i.e. for all $g\in G$ and $n\in N$, $gng^{-1}\in N$. Therefore we see that for all $g\in G$, $gNg^{-1}\subseteq N$. <p align="Right">$\blacksquare$</p>
> 
> ($4 \iff 1$)
> >[!proof]-
> > ($\quad\Longrightarrow\quad$) Suppose for all $g\in G$ and $n\in N$, there is $n'\in N$ such that $gn=n'g$, i.e. for all $gn\in gN$ there is $n'g\in Ng$ such that $gn=n'g$. Therefore $gN\subseteq Ng$. Also, for $g^{-1}\in G$ and any $n\in N$, there is $n'\in N$ such that $g^{-1}n=n'g^{-1}$, i.e. for all $ng\in Ng$ there is $gn'\in gN$ such that $ng=gn'$. Therefore $Ng\subseteq gN$. So for all $g\in G$, $gN=Ng$, i.e. $N$ is normal in $G$.
> > 
> > ($\quad\Longleftarrow\quad$) If for all $g\in G$, $gN=Ng$, then for all $g\in G$, $gN\subseteq Ng$ and hence for all $n\in N$ there is $n'\in N$ such that $gn=n'g$. <p align="Right">$\blacksquare$</p>
> 
> ($4\iff 3$)
> >[!proof]-
> > ($\quad\Longrightarrow\quad$) Suppose for all $g\in G$ and $n\in N$, there is $n'\in N$ such that $gn=n'g$, i.e. for all $gn\in gN$ there is $n'g\in Ng$ such that $gn=n'g$. Therefore $gN\subseteq Ng$.
> > 
> > ($\quad\Longleftarrow\quad$) If for all $g\in G$, $gN\subseteq Ng$  then for all $n\in N$ there is $n'\in N$ such that $gn=n'g$. <p align="Right">$\blacksquare$</p>
> 
> Therefore all six statements are equivalent. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Abelian subgroups are normal
> If $G$ is [[Abelian group|Abelian]] and $H\leq G$ is a subgroup, then $H$ is normal ($4\Rightarrow 1$) because for all $g\in G$ and $h\in H$, we have $gh=hg$.

### Occurrences

>[!proposition]+ Normal intersection
> Given a group $G$ and a family $\left\{ N_{i}\trianglelefteq G : i\in I \right\}$ of normal subgroups of $G$, their intersection is also normal in $G$: $$  \bigcap_{i\in I} N_{i} \trianglelefteq G,  $$
> and is the smallest normal subgroup contained in each of $N_{i}$.

>[!proof]-
> Firstly note that $\bigcap N_{i}$ is a [[Subgroup#^20ed64|subgroup]] of $G$. Let $g\in G$ and $n\in \bigcap N_{i}$. Then for all $i\in I$, $n\in N_{i}$, so $gng^{-1}\in N_{i}$ for all $i\in I$, i.e. $gng^{-1}\in \bigcap N_{i}$. So for all $g\in G$ and $n\in \bigcap N_{i}$, we see that $gng^{-1}\in \bigcap N_{i}$. Therefore $\bigcap N_{i}$ is normal in $G$.
> 
> Since $\bigcap N_{i}$ is the smallest set and subgroup contained in each $N_{i}$, it is certainly the smallest normal subgroup of $G$ contained in each $N_{i}$. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Normal preimage
> Given a homomorphism $\varphi:G\to H$ and $K\trianglelefteq H$ normal in $H$, the preimage $\varphi ^{-1}[K]$ is normal in $G$.

>[!proof]-
> Let $n\in\varphi ^{-1}[K]$. Then $\varphi(n)\in K$, so for all $h\in H$, $h\varphi(n)h^{-1}\in K$. In particular, for all $g\in G$, we see that $\varphi(gng^{-1})=\varphi(g)\varphi(n)\varphi(g)^{-1}\in K$, i.e. $gng^{-1}\in\varphi ^{-1}[K]$. So for all $g\in G$, $$g\varphi ^{-1}[K]g^{-1}\subseteq\varphi ^{-1}[K],$$
> hence $\varphi ^{-1}[K]\trianglelefteq G$ is normal in $G$. <p align="Right">$\blacksquare$</p>

