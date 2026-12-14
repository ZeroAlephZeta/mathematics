---
tags:
  - foundations
  - category-theory
---

>[!definition]+ Functor
> A *functor* $F:\mathsf{C}\to \mathsf{D}$ between categories $\mathsf{C}$ and $\mathsf{D}$ consists of functions $F:\mathrm{Obj}_{\mathsf{C}}\to \mathrm{Obj}_{\mathsf{D}}$, and $F:\mathrm{Mor}_{\mathsf{C}}\to \mathrm{Mor}_{\mathsf{D}}$, such that the following hold:
>1. *Compositions are preserved,* i.e. for composable $f,g\in \mathrm{Mor}_{\mathsf{C}}$ (with $\mathrm{dom}_{\mathsf{C}}(g)=\mathrm{cod}_{\mathsf{C}}(f)$), we have $F(gf)=F(g)F(f)$.
>2. *Identities are preserved,* i.e. for every object $A\in \mathrm{Obj}_{\mathsf{C}}$, $F(\mathrm{id}_{A})=\mathrm{id}_{F(A)}$.
>
> A *contravariant functor* from $\mathsf{C}$ to $\mathsf{D}$ is a functor from $\mathsf{C}^{\mathrm{op}}$ to $\mathsf{D}$. That is, if $F:\mathsf{C}\to \mathsf{D}$ is contravariant then $F(gf)=F(f)F(g)$ for any two composable morphisms $f$ and $g$.

^4284b6

>[!remark]- Covariant and contravariant
>Due to the presence and prevalence of contravariant functors, usual functors are most often and commonly called *covariant functors*.

***Functoriality*** essentially consists of preserving the following commutative triangles:

```tikz
\usepackage{tikz}
\usepackage{pgfplots}
\usepackage{amsmath}
\usetikzlibrary{arrows.meta}
\begin{document}

\begin{tikzpicture}[scale=2.5, transform shape, every node/.style={scale=0.5}, every label/.append style={font=\small}, line width=0.7pt, commutative diagrams/.cd, every diagram/.style={row sep=4em, column sep=7em}]
    % Left dashed box with triangle
    \draw[dashed] (-2.5,1) rectangle (-0.25,-1);
    \node (X) at (-2.3,0.8) {$\mathsf{C}$};
    
    % Left triangle vertices
    \node (A) at (-1,0.5) {$A$};
    \node (B) at (-2,-0.5) {$B$};
    \node (C) at (-1,-0.5) {$C$};
    
    % Left triangle edges with labels
    \draw[->] (A) -- node[left, pos=0.5] {$f$} (B);
    \draw[->] (B) -- node[below, pos=0.5] {$g$} (C);
    \draw[->] (A) -- node[right, pos=0.5] {$gf$} (C);
    
    % Right dashed box with triangle
    \draw[dashed] (0.25,1) rectangle (2.5,-1);
    \node (Y) at (0.45,0.8) {$\mathsf{D}$};
    
    % Right triangle vertices
    \node (FA) at (1.75,0.5) {$FA$};
    \node (FB) at (0.75,-0.5) {$FB$};
    \node (FC) at (1.75,-0.5) {$FC$};
    
    % Right triangle edges with labels
    \draw[->] (FA) -- node[left, pos=0.5] {$Ff$} (FB);
    \draw[->] (FB) -- node[below, pos=0.5] {$Fg$} (FC);
    \draw[->] (FA) -- node[right, pos=0.5] {$F(gf)$} (FC);
    
    % Dashed arrow between boxes
    \draw[dashed, ->, thick] (-0.4,0.5) to[bend left=30] (0.4,0.5);
    \node (F) at (0,0.75) {$F$};
\end{tikzpicture}

\end{document}
```

<center><i><br>preserving composition<br><br></i></center>

```tikz
\usepackage{tikz}
\usepackage{pgfplots}
\usepackage{amsmath}
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}[scale=2.5, transform shape, every node/.style={scale=0.5}, every label/.append style={font=small}, line width=0.7pt, commutative diagrams/.cd, every diagram/.style={row sep=4em, column sep=7em}]

     % Left dashed box with triangle
    \draw[dashed] (-2.25,1.5) rectangle (-0.25,-1.5);
    \node (CC) at (-2.05,1.3) {$\mathsf{C}$};
    
    % Left triangle vertices
    \node (B) at (-1.25,1) {$B$};
    \node (A) at (-1.75,0) {$A$};
    \node (AA) at (-0.75,0) {$A$};
    \node (C) at (-1.25,-1) {$C$};
    
    % Left triangle edges with labels
    \draw[->] (B) -- node[left, pos=0.5] {$\forall f$} (A);
    \draw[->] (B) -- node[right, pos=0.5] {$f$} (AA);
    \draw[->] (A) -- node[below, pos=0.5] {$\mathrm{id}_A$} (AA);
    \draw[->] (C) -- node[left, pos=0.5] {$\forall g$} (A);
    \draw[->] (C) -- node[right, pos=0.5] {$g$} (AA);
    
    % Right dashed box with triangle
    \draw[dashed] (0.25,1.5) rectangle (2.25,-1.5);
    \node (CC) at (0.45,1.3) {$\mathsf{D}$};
    
    % Left triangle vertices
    \node (X) at (1.25,1) {$X$};
    \node (FAA) at (1.75,0) {$FA$};
    \node (FA) at (0.75,0) {$FA$};
    \node (Y) at (1.25,-1) {$Y$};
    
    % Left triangle edges with labels
    \draw[->] (X) -- node[left, pos=0.5] {$\forall f'$} (FA);
    \draw[->] (X) -- node[right, pos=0.5] {$f'$} (FAA);
    \draw[->] (FA) -- node[below, pos=0.5] {$F\mathrm{id}_A$} (FAA);
    \draw[->] (Y) -- node[left, pos=0.5] {$\forall g'$} (FA);
    \draw[->] (Y) -- node[right, pos=0.5] {$g'$} (FAA);
    
    % Dashed arrow between boxes
    \draw[dashed, ->, thick] (-0.4,0.5) to[bend left=30] (0.4,0.5);
    \node (F) at (0,0.75) {$F$};

\end{tikzpicture}
\end{document}
```
 

<center><i><br>preserving indentity<br><br></i></center>

