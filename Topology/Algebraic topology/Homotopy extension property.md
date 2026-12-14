---
tags:
  - topology
  - homotopy-theory
---
>[!definition]+ Homotopy extension property
> Given a space $X$ and a subspace $A$, for any two maps $f:X\to Y$ and $F:A\times I\to Y$ such that $F(x,0)=f(x)$ for all $x\in A$, i.e. $F_{0}=f|_{A}$, if there is an "extension homotopy" $\tilde{F}:X\times I\to Y$ such that $\tilde{F}|_{A\times I}=F$ and $\tilde{F}_{0}=f$, then the pair $(X,A)$ are said to have the *homotopy extension property*.
> 
> In other words, a pair $(X,A)$ is said to have the *homotopy extension property* if any two maps $X\times \{ 0 \}\to Y$ and $A\times I\to Y$ agreeing on $A\times \{ 0 \}$ (the intersection of the domains) can be extended to a map $X\times I\to Y$.

>[!theorem]+ HEP criterion
> A pair $(X,A)$ has the homotopy extension property if and only if $X\times \{ 0 \}\cup A\times I$ is a retract of $X\times I$.

>[!proof]-

>[!proposition]+ CW complexes have HEP
> For a CW complex $X$ and subcomplex $A$, $X\times \{ 0 \}\cup A\times I$ is always a deformation retract of $X\times I$, hence $(X,A)$ has the homotopy extension property.

>[!proof]-


>[!definition]+ Mapping cylinder neighbourhood
> Given a subspace $A$ of $(X,\mathcal{T})$, a *mapping cylinder neighbourhood* of $A$ is a closed set $N$ such that $A\subseteq N$ and there is $B\subseteq N$ such that $A\subseteq N\setminus B\in \mathcal{T}_{X}$, and such that there is a map $f:B\to A$ and a homeomorphism $h:M_{f}\to N$ fixing $A\sqcup B$.

???

>[!proposition]+ HEP criterion
> A pair $(X,A)$ has homotopy extension property if $A$ has a mapping cylinder neighbourhood in $X$.

>[!proof]-

>[!proposition]+ HEP with contractible subspace
> If $(X,A)$ has the homotopy extension property and the subspace $A$ is contractible, then $X\simeq X/A$ and the canonical quotient map $q:X\twoheadrightarrow X/A$ is a homotopy equivalence.

>[!proof]-

>[!proposition]+ Homotopic gluing of complexes
> Given complexes $X_{0}$ and $X_{1}$ with subcomplex $A\subseteq X_{0}$, and gluing maps $f,g:A\to X_{1}$, if $f\simeq g$ then $$  X_{0}\sqcup _{f}X_{1}\simeq X_{0}\sqcup _{g}X_{1} \text{ rel }X_{0}.  $$

>[!proof]-

>[!proposition]+ Relative homotopy with HEP
> If $(X,A)$ and $(Y,A)$ have the homotopy extension property and $f:X\to Y$ is a homotopy equivalence with $f|_{A}=\mathrm{id}_{A}$, then $X\simeq Y$ rel $A$, with $f$ being a [[Homotopy#^1cfeb7|homotopy equivalence rel]] $A$. 

>[!proof]-

After all this we can prove that [[Homotopy#^39ae06|homotopic spaces are deformation retracts]].
