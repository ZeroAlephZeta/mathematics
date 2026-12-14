---
tags:
  - foundations
  - category-theory
---

>[!definition]+ Category
> A *category* $\mathsf{C}$ is a class $\mathrm{Obj}_{\mathsf{C}}$ of *objects* with a class $\mathrm{Mor}_{\mathsf{C}}$ of *morphisms* with two (functional) maps $\mathrm{dom}_{\mathsf{C}},\mathrm{cod}_{\mathsf{C}}:\mathrm{Mor}_{\mathsf{C}}\to \mathrm{Obj}_{\mathsf{C}}$ (assigning *domain* and *codomain* to each morphism) such that the following hold:
>1. *Composition.* For $f,g\in \mathrm{Mor}_{\mathsf{C}}$, if $\mathrm{dom}_{\mathsf{C}}(g)=\mathrm{cod}_{\mathsf{C}}(f)$ then there is $gf\in \mathrm{Mor}_{\mathsf{C}}$ such that $$\mathrm{dom}_{\mathsf{C}}(gf)=\mathrm{dom}_{\mathsf{C}}(f)\quad \text{and}\quad \mathrm{cod}_{\mathsf{C}}(gf)=\mathrm{cod}_{\mathsf{C}}(g).$$
>2. *Identity.* For all $A\in \mathrm{Obj}_{\mathsf{C}}$ there is $\mathrm{id}_{A}\in \mathrm{Mor}_{\mathsf{C}}$ such that $\mathrm{dom}_{\mathsf{C}}(\mathrm{id}_{A})=\mathrm{cod}_{\mathsf{C}}(\mathrm{id}_{A})=A$ and for any $f,g\in \mathrm{Mor}_{\mathsf{C}}$ such that $\mathrm{dom}_{\mathsf{C}}(f)=A=\mathrm{cod}_{\mathsf{C}}(g)$, we have $f\mathrm{id}_{A}=f$ and $\mathrm{id}_{A}g=g$.
>3. *Associativity.* For $f,g,h\in \mathrm{Mor}_{\mathsf{C}}$, if $$  \mathrm{dom}_{\mathsf{C}}(g)=\mathrm{cod}_{\mathsf{C}}(f)\quad \text{and}\quad \mathrm{dom}_{\mathsf{C}}(h)=\mathrm{cod}_{\mathsf{C}}(g),  $$
>   then $h(gf)=(hg)f$.

>[!remark]- Notation
> To simplify all this clutter of notation, if the category $\mathsf{C}$ is clear from context, we write just $\mathrm{Obj}$ instead of $\mathrm{Obj}_{\mathsf{C}}$, and most of the time do not say $A\in \mathrm{Obj}$ but instead just use $A$ as object in appropriate context, or even $A\in \mathsf{C}$.
> For morphisms, we write $f:A\to B$ instead of $\mathrm{dom}_{\mathsf{C}}(f)=A$ and $\mathrm{cod}_{\mathsf{C}}(f)=B$.

To further make lives easier, we introduce *commutative diagrams* as pictorial equations. The diagrams for composition and associativity are as follows:

```tikz
  \usepackage{tikz-cd}
\usepackage{amsmath}
\begin{document}

\begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]
A \arrow[r,"f"]\arrow[dr,"gf"'] & B \arrow[d,"g"] \\
 & C 
\end{tikzcd}

\quad \quad

\begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

B 
	\arrow[r,"g"]
	\arrow[dr,dotted,"\tiny{hg}", pos = 0.58] 
		& C 
			\arrow[d,"h"] 
		\\
		
A 
	\arrow[u,"f"]
	\arrow[ur,dotted,"\tiny{gf}",pos = 0.42]
	\arrow[r,"hgf"'] 
		& D 
		
\end{tikzcd}

\end{document}
```


We introduce an important and fundamental [[Constructions on categories|construction on categories]].
###### Opposite category

For any category $\mathsf{C}$, the opposite category is formed by "reversing all arrows", i.e. $\mathrm{Obj}_{\mathsf{C}}=\mathrm{Obj}_{\mathsf{C}^{\mathrm{op}}}$ and $\mathrm{Mor}_{\mathsf{C}}=\mathrm{Mor}_{\mathsf{C}^{\mathrm{op}}}$ but $\mathrm{dom}_{\mathsf{C}}=\mathrm{cod}_{\mathsf{C}^{\mathrm{op}}}$ and $\mathrm{cod}_{\mathsf{C}}=\mathrm{dom}_{\mathsf{C}^{\mathrm{op}}}$.

