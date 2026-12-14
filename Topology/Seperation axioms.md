---
tags:
  - topology
---
##### Context
In a general topological space we cannot ensure that singletons are closed, or that any convergent sequence has a unique limit, and several other important results. To overcome these issues, we impose certain restrictions on the spaces that guarantees certain properties of the space without limiting the scope of the results too much, i.e. enough variety of spaces satisfy those results. This gives a list of four axioms, together called **Seperation axioms** that allow the conclusion of strong enough results while allowing them to hold for general enough topological spaces.

#### The $\mathbf{T_{1}}$ axiom
>[!axiom]+ $\mathbf{T_{1}}$ axiom
> For any $x\in X$, $\{ x \}$ is closed in $(X,\mathcal{T})$.

^df0a1b

>[!proposition]+ Equivalent form
> A space follows the $\mathbf{T_{1}}$ axiom if and only if in any two distinct points, each has a neighbourhood not containing the other. 

>[!proof]-
> [[Mu;Topo 17#^b066a4|Done in exercise.]] <p align="Right">$\blacksquare$</p>

#### The $\mathbf{T_{2}}$ axiom

^4bf230

>[!axiom]+ $\mathbf{T_{2}}$ axiom
> For any $x\ne y\in X$, there are $U_{x},U_{y}\in \mathcal{T}$ such that $x\in U_{x}$, $y\in U_{y}$ and $U_{x}\cap U_{y}=\emptyset$.

^6c72a5

>[!proposition]+ $\mathbf{T_{2}}$ stronger
> If $(X,\mathcal{T})$ satisfies the $\mathbf{T_{2}}$ axiom then it satisfies the $\mathbf{T_{1}}$ axiom.

>[!proof]- 
>If a space follows $\mathbf{T_{2}}$ axiom, then distinct points there are disjoint neighbourhoods, and therefore each point has a neighbourhood not containing the other, which is equivalent to $\mathbf{T_{1}}$. <p align="Right">$\blacksquare$</p>
