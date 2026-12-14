---
tags:
  - topology
---

>[!definition]+ Cover and open cover
> A collection $\mathcal{C}\subseteq \mathcal{P}(X)$ of subsets of a space $X$ is called a *cover* of $X$ if $X=\bigcup \mathcal{C}$. A cover $\mathcal{C}$ of $X$ is called an *open cover* if $\mathcal{C}\subseteq \mathcal{T}$, i.e. it consists of open sets.

>[!definition]+ Compactness
> A topological space is *compact* if every open cover of it has a finite subcover, i.e. if $\mathcal{C}$ is an open cover of $X$ then there is a finite $\mathcal{G}\subseteq \mathcal{C}$ such that $\mathcal{G}$ is also an open cover of $X$.

### Construction of new compact spaces

We now prove a rather simple but useful result. This also naturally extends the concept of covers and subcovers from the entire space to any subspace.

>[!lemma]+ Compact subspace
> Given a space $X$, a subspace $Y$ of it is compact if and only if any open cover of $Y$ in $X$ has a finite subcover, i.e. for any $\mathcal{C}\subseteq \mathcal{T}_{X}$ such that $Y\subseteq \bigcup \mathcal{C}$, there is finite $\mathcal{G}\subseteq \mathcal{C}$ such that $Y\subseteq \bigcup \mathcal{G}$.

^1baf93

>[!proof]-
> ($\quad\Longrightarrow\quad$) Suppose $Y$ is compact. Then for any such collection $\mathcal{C}$, we have $$  \mathcal{C}':= \{ U\cap Y\mid U\in \mathcal{C} \}  $$
> as an open cover of $Y$, due to how [[Subspace topology|subspace topology]] is constructed. This means that there is a finite subcover $\mathcal{G}'\subseteq \mathcal{C}'$ of $Y$, say $$  \mathcal{G}' = \{ U_{i}\cap Y\mid 1\leq i\leq n \},\,\text{for some }n\in \mathbb{N}.  $$
> From this we see that $$  \mathcal{G}:= \{ U_{i}\mid 1\leq i\leq n \}\subseteq \mathcal{C}  $$
> is a finite subcover of $Y$, since $$  Y= \bigcup_{i=1}^{n}(U_{i}\cap Y)=Y\cap \bigcup_{i=1}^{n}U_{i} \Longrightarrow Y\subseteq \bigcup_{i=1}^{n}U_{i}.  $$
>
> ($\quad\Longleftarrow\quad$) If every open cover of $Y$ in $X$ has a finite subcover, then consider any open cover of $Y$ of the form $\{ U_{\lambda}\cap Y\mid \lambda \in\Lambda \}$ where for all $\lambda \in\Lambda$, $U_{\lambda}\in \mathcal{T}_{X}$ such that $Y=\bigcup_{\lambda}(U_{\lambda}\cap Y)$. Then clearly $Y\subseteq \bigcup_{\lambda}U_{\lambda}$ and $\{ U_{\lambda} \}$ is an open cover of $Y$ in $X$. Then there is finite $I\subseteq\Lambda$ such that $\{ U_{i}\mid i\in I \}$ is also an open cover of $Y$ in $X$, hence $\{ U_{i}\cap Y\mid i\in I \}$ is a corresponding finite subcover of $Y$. This shows that $Y$ is compact. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Closed subspace
> Let $(X,\mathcal{T})$ be a compact space, and let $F\subseteq X$ be closed. Then the subspace $(F,\mathcal{T}_{F})$ is compact as well.

>[!proof]-
> Consider an open cover $\{ U_{\alpha}\mid \alpha\in\Lambda \}$ of $F$ in $X$. Notice that since $F$ is closed, $\{ F^\mathrm{c} \}\cup \{ U_{\alpha} \}$ is an open cover of $X$, and contains a finite subcover $\{ U_{i}\mid i\in I\subseteq\Lambda \}\cup \{ F^\mathrm{c} \}$ of $X$. This is because since $F\subseteq \bigcup_{\alpha}U_{\alpha}$, we have $X=F\cup F^\mathrm{c}\subseteq F^\mathrm{c}\cup \bigcup_{\alpha}U_{\alpha}$. We choose to keep $F^\mathrm{c}$ in the finite subcover because it doesn't hurt to keep it.
> Since $X=F^\mathrm{c}\cup \bigcup_{i}U_{i}$, we see that $$  F=X\setminus F^\mathrm{c}=\left( F^\mathrm{c}\cup \bigcup_{i\in I}U_{i} \right)\setminus F^\mathrm{c}\subseteq \bigcup_{i\in I}U_{i}.  $$
> Therefore there is a finite subcover $\{ U_{i}\mid i\in I\subseteq\Lambda \}$ of $F$, so by the [[Compactness#^1baf93|previous lemma]], $F$ is compact. <p align="Right">$\blacksquare$</p>

It is quite surprising that the converse does not hold, i.e. if a subspace of a compact space is compact, then in general it does not have to be closed. However it is guaranteed if the ambient space is [[Seperation axioms#^4bf230|Hausdorff]].

>[!proposition]+ Compact subspace
> Given Hausdorff space $(X,\mathcal{T})$, if a subspace $(F,\mathcal{T}_{F})$ is compact, then $F$ is closed in $X$, i.e. $F^\mathrm{c}\in \mathcal{T}$.

>[!proof]-
>Given Hausdorff space $X$ and compact subspace $F$, to show that $F$ is closed, it [[Closure and interior#^40146e|suffices]] to show that any point $p\in F^\mathrm{c}$ has a neighbourhood disjoint from $F$.
>Since $X$ is Hausdorff, for all $x\in X$ there are $U_{x},V_{x}\in \mathcal{T}$ such that $x\in U_{x}$, $p\in V_{x}$ and $U_{x}\cap V_{x}=\emptyset$. Clearly, $\{ U_{x}\mid x\in X \}$ is an open cover of $F$ in $X$, and since $F$ is compact, it has a finite subcover $\{ U_{x_{i}}\mid i\in \mathbb{N}_{n} \}$. Clearly, since all $U_{x_{i}}$ and $V_{x_{i}}$ are disjoint, $\bigcup_{i}U_{x_{i}}$ is disjoint from $\bigcap V_{x_{i}}\in \mathcal{T}$, hence so is $F$, and $p\in \bigcap_{i}V_{x_{i}}$. Therefore we have found a neighbourhood $\bigcap_{i}V_{x_{i}}$ of $p$ disjoint from $F$, so $F$ is closed. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Disjoint neighbourhood of compact subspace
> A by-product of the former proof is that we see that for any compact subspace $F$ of a Hausdorff space $X$, and any point $x\in F^\mathrm{c}$, there are disjoint open sets $U$ and $V$ containing $x$ and $F$ respectively.

We still are not sure if $X$ being Hausdorff is *necessary*, on top of being sufficient for any compact subspace to be closed.

>[!proposition]+ Compact image of compact space
> Given compact space $(X,\mathcal{T})$, and continuous map $f:X\to Y$, $f[X]$ is a compact subspace of $Y$.

^211ee9

This is the compactness parallel of [[Connectedness#^858198|this result]].

>[!proof]-
> Let $\{ U_{\alpha}\mid \alpha \in\Lambda \}$ be an open cover of $f[X]$ in $Y$. We see that $\{ f^{-1}[U_{\alpha}]\mid \alpha \in\Lambda \}$ is an open cover of $X$. Since $X$ is compact, there is a finite subcover $\{ f^{-1}[U_{i}]\mid i\in I\subseteq\Lambda \}$ of $X$.
> We claim that $\{ U_{i}\mid i\in I \}$ covers $f[X]$, for if there was some $y\in Y$ such that $y\not\in \bigcup_{i}U_{i}$, then $$  f^{-1}\{ y \} \cap \bigcup_{i}f^{-1}[U_{i}]=f^{-1}\{ y \}\cap X=f^{-1}\{ y \}=\emptyset,   $$
> so $y\not\in f[X]$. Therefore $$  \left( \bigcup_{i\in I}U_{i} \right)^\mathrm{c}\subseteq f[X]^\mathrm{c} \Longrightarrow f[X]\subseteq \bigcup_{i\in I}U_{i}.  $$
> So any open cover of $f[X]$ in $Y$ has a finite subcover, and the subspace $f[X]$ is compact. <p align="Right">$\blacksquare$</p>

This gives us a way to easily get homeomorphisms between spaces:

>[!proposition]+ Compact-Hausdorff bijection
> Let $f:X\to Y$ be a continuous bijection with $(X,\mathcal{T}_{X})$ compact and $(Y,\mathcal{T}_{Y})$ Hausdorff. Then $f$ is a homeomorphism.
> 

>[!proof]-
> The following is a rough scheme of the proof:
> ```tikz
>  \usepackage{tikz-cd}
>	\usepackage{amsmath}
>	\begin{document}
>	\begin{tikzcd}[scale=1,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1}},every label/.append style={font=\small},arrows={line width=0.7pt}]
>	{F \text{ closed in }X} 
>	\arrow[d,"X"{left},"\text{compact}"{right}]
>	\arrow[r,"f^{-1}"{above},"\text{continuous}"{below}] 
>		& 
>		f[F]\text{ closed in }Y  \\
>	{F \text{ compact}}
>	\arrow[r,"f"{above},"\text{continuous}"{below}] 
>		&
>		f[F]\text{ compact}
>			\arrow[u,"Y"{left},"\text{Hausdorff}"{right}]
>	\end{tikzcd}
>	\end{document}
> ```
> We only need to show that $f^{-1}$ is continuous as well. Firstly notice that preimage of any set under $f^{-1}$ is its image under $f$, as $f$ is a bijection.
> Let $F\subseteq X$ be closed, hence compact. [[Compactness#^211ee9|Then]] $f[F]\subseteq Y$ is compact as well, as $f$ is continuous. Since $Y$ is Hausdorff, $f[F]$ being compact makes it closed. Therefore, for any closed $F\subseteq X$, its preimage under $f^{-1}$, $f[F]$ is closed in $Y$. [[Continuous maps#^ec3664|Therefore]] $f^{-1}$ is continuous. <p align="Right">$\blacksquare$</p>

