---
tags:
  - topology
---
Cell complexes are a wide variety of constructions useful for topological considerations.

#### Construction of cell complexes

Let $\mathbb{S}^{n}$ be the $n$-dimensional hollow sphere, $\mathbb{D}^{n}$ be the $n$-dimensional closed ball (filled sphere), and $e^{n}$ be the $n$-dimensional open ball.

A cell complex is constructed through a transfinite process as follows:
1. Start with a discrete set (collection of points) $X^{0}$, and points in this set are called *$0$-cells*.
2. Inductively having formed $X^{n-1}$, form an indexed family of maps $\{ \varphi_{\alpha}:\mathbb{S}^{n-1}\to X^{n-1} \}$ and an indexed family of "new cells" $\{ \mathbb{D}^{n}_{\alpha} \}$. Then the *$n$-skeleton* is defined by $$  X^{n}:= (X^{n-1}\sqcup \coprod_{\alpha} \mathbb{D}^{n}_{\alpha})\Big/ \sim \quad\text{where } x\sim \varphi_{\alpha}(x),\,\forall x\in \partial \mathbb{D}^{n}_{\alpha}.  $$
   In set theoretic terms, we can also say that $X^{n}=X^{n-1}\sqcup \coprod_{\alpha}e^{n}_{\alpha}$ where $e^{n}_{\alpha} \cong \mathrm{int}(\mathbb{D}^{n}_{\alpha})$.
3. The process can stop finitely with the complex $X=X^{n}$ for some $n\in \mathbb{N}$, or just...go on with $X:=\bigcup_{n}X^{n}$. If the process stops at $n$ with $X=X^{n}$ then $n$ is called the dimension of the cell complex $X$.

Each of the cells of $X$ also has a **characteristic map** $\Phi_{n,\alpha}: \mathbb{D}^{n}_{\alpha}\to X$ such that its restriction to $\mathrm{int}(\mathbb{D}^{n}_{\alpha})$ is a homeomorphism with the open cell $e^{n}_{\alpha}$.

### CW complex

>[!definition]+ CW complex
> A *CW complex* $X$ is a [[Seperation axioms#^6c72a5|Hausdorff space]] with a *cellular decomposition* $\mathcal{E}$ such that every cell is homeomorphic to some open ball, $$  \forall e\in \mathcal{E},\,\exists n\in \mathbb{N}_{0}: e\cong \mathrm{int}(\mathbb{D}^{n}),   $$ $X$ is a cell complex with cells from the partition $\mathcal{E}$, and $X=\bigcup \mathcal{E}$, i.e. there is an ordinal set $\Omega$ such that there are *skeleta* $X^{n}$ and index set $\Lambda_{n}$ for all $n\in \Omega$. For each $n\in \Omega$ and $\alpha \in\Lambda_{n}$, there is $\varphi_{\alpha}:\mathbb{S}^{n}\to X^{n}$, and $$X^{n+1}=X^{n}\coprod_{\varphi_{\alpha}}\mathbb{D}^{n+1}_{\alpha}=(X^{n}\coprod_{\alpha}\mathbb{D}^{n+1}_{\alpha})/\sim_{n} \quad\text{where }x\sim _{n}\varphi_{\alpha}(x),\,\forall x\in \partial \mathbb{D}^{n+1}_{\alpha}.  $$
Also, for all $n\in \Omega$ and $\alpha \in\Lambda_{n}$, there is the *characteristic map* $\Phi_{\alpha}:\mathbb{D}^{n}\to X$ such that $\Phi_{\alpha}:\mathrm{int}(\mathbb{D}^{n})\to e_{\alpha}$ is an homeomorphism.
Moreover, a CW complex has the following conditions:
>1. *Closure finiteness.* The closure of any cell is contained by finitely many cells. $$  \forall e\in \mathcal{E},\,\exists\, \mathcal{C}\subseteq \mathcal{E}: \overline{e}\subseteq \bigcup \mathcal{C} \text{ and }\mathcal{C} \text{ is finite}.  $$
>2. *Weak topology.* $A\subseteq X$ is closed (or open) if and only if $A\cap e$ is closed (or open) in $e$ for all $e\in \mathcal{E}$.

^ed2f8c

A *subcomplex* of a CW complex $X$ is a closed subset of $X$ formed by a union of some cells of $X$.

>[!proposition]+ Weak topology of CW complex
> A subset $A\subseteq X$ of a CW complex $X$ is closed (or open) if and only if $\Phi_{\alpha}^{-1}[A]$ is closed (or open) in $\mathbb{D}^{n}_{\alpha}$ for all characteristic maps $\Phi_{\alpha}$.

>[!proof]-
> ($\quad\Longrightarrow\quad$) If $A\subseteq X$ is closed, then for all $n\in \Omega$ and $\alpha\in\Lambda_{n}$, we see that $A\cap e_{\alpha}$ is closed in $e_{\alpha}$. Since by closure-finiteness $\overline{e_{\alpha}}\subseteq \bigcup \mathcal{C}$ for a finite collection $\mathcal{C}\subseteq \mathcal{E}$, we see that $A\cap \overline{e_{\alpha}}$ is closed in $X$. Therefore $\Phi_{\alpha}^{-1}[A]$ is closed in $\mathbb{D}^{n}_{\alpha}$ as well.
> ($\quad\Longleftarrow\quad$) If $\Phi_{\alpha}^{-1}[A]$ is closed in $\mathbb{D}^{n}_{\alpha}$ for all $n$ and $\alpha$, then we see that the inverse under the restriction, $\Phi_{\alpha}^{-1}[A]\cap \mathrm{int}(\mathbb{D}^{n}_{\alpha})=\Phi_{\alpha}^{-1}[A\cap e_{\alpha}]$ is closed in $\mathrm{int}(\mathbb{D}^{n}_{\alpha})$. Since this restriction of $\Phi_{\alpha}$ is a homeomorphism, we see that necessarily $A\cap e_{\alpha}$ is closed in $e_{\alpha}$. <p align="Right">$\blacksquare$</p>
> 
