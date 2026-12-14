---
tags:
  - topology
---
>[!definition]+ Closure
> In $(X,\mathcal{T})$, the *closure* of $A\subseteq X$ is defined as the minimum closed set containing $A$, namely, the intersection of all closed sets containing $A$. 
> Define the collection $\mathcal{F}_{A}:=\{ F\supseteq A\ |\ F\text{ closed in }X \}$. Then $\overline{A}:=\bigcap \mathcal{F}_{A}$.

>[!definition]+ Interior
>In $(X,\mathcal{T})$, the *interior* of $A\subseteq X$ is defined as the maximum open set contained in $A$, namely the union of all open sets contained in $A$.
>Define the collection $\mathcal{G}_{A}:=\{ G\supseteq A\ |\ G\in \mathcal{T} \}$. Then $A^{\circ}:=\bigcup \mathcal{G}_{A}$.
>

>[!proposition]+ Closed closure and open interior
>- $A\subseteq X$ is closed in $(X,\mathcal{T})$ if and only if $A=\overline{A}$.
>- $A\subseteq X$ is open in $(X,\mathcal{T})$ if and only if $A=A^{\circ}$.

>[!proof]-
>- By definition we know $A\subseteq  \overline{A}$, and since $A$ is closed and contains $A$, we have $\overline{A}\subseteq A$ and therefore $A=\overline{A}$.
>- By definition we have $A^{\circ}\subseteq A$. Now since $A$ is open and is contained in $A$, we have $A\subseteq A^{\circ}$ and therefore $A=A^{\circ}$. <p align="Right">$\blacksquare$</p>

>[!definition]+ Neighbourhood
> In $(X,\mathcal{T})$, a *neighbourhood* of $x\in X$ is an open set $U\in \mathcal{T}$ such that $x\in U$. 

>[!proposition]+ Reformulation using neighbourhoods
>Let $A\subseteq X$ be a subspace of $(X,\mathcal{T})$. Then,
>- $x\in \overline{A}$ if and only if every neighbourhood of $x$ *intersects* $A$, i.e. has non-empty intersection with $A$.
> $$  x\in \overline{A}\iff\big(x\in U\in \mathcal{T}\Longrightarrow U\cap A\ne \emptyset \big).  $$
>- $x\in A^{\circ}$ if and only if some neighbourhood of $x$ is contained in $A$.
> $$  x\in A^{\circ}\iff \big(\exists U\in \mathcal{T}:x\in U\subseteq A\big). $$

^4ca0d7

>[!proof]-
>Given $A\subseteq X$ subspace of $(X,\mathcal{T})$,
>- We use a double contrapositive. Since $\overline{A}$ is the intersection of all closed sets containing $A$, $x\not\in \overline{A}$ if and only if there is some closed set $F\supseteq A$ such that $x\not\in F$, and therefore $x\in U:=F^\mathrm{c}$ open and $U\cap A=\emptyset$. Changing back to usual terms, $x\in \overline{A}$ if and only if any open set containing $x$ intersects $A$.
>- Again using a double contrapositive, since $A^{\circ}$ is the union of all open sets contained in $A$, $x\not\in A^{\circ}$ if and only if no open set $U$ containing $x$ is contained in $A$. Again, changing back to usual terms, $x\in A^{\circ}$ if and only if some neighbourhood of $x$ is contained in $A$. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Characterisation of open sets
> A subspace $G$ is open in a space $X$ if and only if for any $x\in G$ there is $U_{x}\in \mathcal{T}_{X}$ such that $x\in U_{x}\subseteq G$.
> Similarly a subspace $F$ is closed in $X$ if and only if for any "external point" $x\in F^\mathrm{c}$ there is $U_{x}\in \mathcal{T}_{X}$ such that $x\in U_{x}$ and $U_{x}\cap F=\emptyset$.

^40146e

>[!corollary]+ Basis elements as neighbourhood
> Let $A\subseteq X$ be a subspace of $(X,\mathcal{T})$. Then,
>- $x\in \overline{A}$ if and only if every basis element containing $x$ *intersects* $A$, i.e. has non-empty intersection with $A$.
> $$  x\in \overline{A}\iff\big(x\in B\in \mathcal{B}\Longrightarrow B\cap A\ne \emptyset \big).  $$
>- $x\in A^{\circ}$ if and only if some basis element containing $x$ is contained in $A$.
> $$  x\in A^{\circ}\iff \big(\exists B\in \mathcal{B}:x\in B\subseteq A\big). $$

^190a2b

>[!proposition]+ Complementation
> In $(X,\mathcal{T})$ with subspace $A\subseteq X$, $$(A^\mathrm{c})^{\circ}=\overline{A}^\mathrm{c}\quad\text{and} \quad \overline{A^\mathrm{c}}=(A^{\circ})^\mathrm{c}.$$
> That is, $$  (X\setminus A)^{\circ}=X\setminus  \overline{A}\quad \text{and}\quad \overline{X\setminus A}=X\setminus A^{\circ}. $$

^5cfc2e

>[!proof]- 
> Given topology $(X,\mathcal{T})$ and subspace $A\subseteq X$, 
>- By definition we see that $x\not\in  \overline{A}$ if and only if there is some $U$ open in $X$, i.e. $U\in \mathcal{T}$ containing $x$ which does not intersect $A$, which is equivalent to being contained in $A^\mathrm{c}$, and therefore $x\in(A^\mathrm{c})^{\circ}$. $$  x\in (\overline{A})^\mathrm{c}\iff \exists U\in \mathcal{T}:x\in U\text{ and }\big(U\cap A=\emptyset \iff U\subseteq A^\mathrm{c}\big)\iff x\in(A^\mathrm{c})^{\circ} . $$ 
>- Again by definition $x\not\in A^{\circ}$ if and only if no neighbourhood of $x$ is contained in $A$, which is equivalent to every neighbourhood of $x$ intersecting $A^\mathrm{c}$, which means $x\in \overline{A^\mathrm{c}}$. $$  x\in(A^{\circ})^\mathrm{c}\iff \left( x\in U\in \mathcal{T}\Rightarrow (U\not\subseteq A\iff U\cap A^\mathrm{c}\ne \emptyset) \right)\iff x\in \overline{A^\mathrm{c}}.    $$ <p align="Right">$\blacksquare$</p>

#### Limit points
>[!definition]+ Limit point
> Given $(X,\mathcal{T})$ and $A\subseteq X$, $x\in A$ is a *limit point* or *accumulation point* of $A$ if and only if every neighbourhood of $x$ intersects $A$ at some point other than $x$. $$  x\in U\in \mathcal{T}\Longrightarrow (A\cap U)\setminus \{ x \} \ne \emptyset,  $$ or equivalently, $x\in \overline{A\setminus \{ x \}}$.

>[!definition]+ Derived set
> The set of all limits points of $A\subseteq X$ in $(X,\mathcal{T})$ is called the *derived set* of $A$, denoted $A'$.

>[!proposition]+ Closure and limits
> In $(X,\mathcal{T})$ with $A\subseteq X$, $$\overline{A}=A\cup A'.$$

>[!proof]-
> If $x\in A$ then clearly $x\in \overline{A}$ since $A$ must be contained in any intersection of (closed) sets containing $A$. Otherwise, if $x\in A'$ then any neighbourhood of $x$ intersects $A$ (somewhere else), so then also $x\in \overline{A}$. Another way to see this is to notice that the above is equivalent to $x\in \overline{A\setminus \{ x \}}$, and since $A\setminus \{ x \}=A$ in this case, we conclude that $x\in \overline{A}$. This shows that $A\cup A'\subseteq  \overline{A}$.
> Conversely, if $x\in \overline{A}$, then every neighbourhood of $x$ intersects $A$, which is either at $x$ itself (leading to $x\in A$) or somewhere else (leading to $x\in A'$), and therefore $\overline{A}\subseteq A\cup A'$. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Closed set
> $A\subseteq X$ is closed in $(X,\mathcal{T})$ if and only if $A'\subseteq A$.

^aa3d68

#### Boundary

>[!definition]+ Boundary
> In the boundary of $A\subseteq X$ is defined as the intersections of the closures of $A$ and its complement. $$  \partial A:=\overline{A}\cap \overline{X\setminus A}.  $$

>[!corollary]+ Boundary condition
> For any $\alpha\in \partial A$, every neighbourhood of $\alpha$ intersects both $A$ and $X\setminus A$.

