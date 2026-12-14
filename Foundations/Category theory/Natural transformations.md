### Functor category

>[!definition]+ Natural transformation
> Given two functors $F,G:\mathsf{C}\to \mathsf{D}$, a *natural transformation* $\alpha:F\Rightarrow G$ is a collection of morphisms $\{ \alpha_{X}\in \mathrm{Mor}_{\mathsf{D}} \mid X\in \mathsf{C} \}$ such that $\alpha_{X}:FX\to GX$, called a *component* of the natural transformation, and for a morphism $(f:A\to B)\in \mathrm{Mor}_{\mathsf{C}}$, $$  \alpha_{B}(Ff) = (Gf) \alpha_{A} , $$
> i.e. the following diagram commutes:

```tikz
\usepackage{tikz}
\usepackage{pgfplots}
\usepackage{amsmath}
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture} [scale=2.5, transform shape, every node/.style ={scale=0.5}, every label/.append style={font=small}, line width=0.7pt, commutative diagrams/.cd, every diagram/.style={row sep=4em, column sep=7em}]

    \draw[dashed] (-2.25,0.5) rectangle (-0.25,-0.5);
    \node (CC) at (-2.05,0.3) {$\mathsf{C}$};
    
    \node (A) at (-1.75,0) {$A$};
    \node (B) at (-0.75,0) {$B$};
    
    \draw[->] (A) -- node[below, pos=0.5] {$f$} (B);
    
    \draw[dashed] (0.25,1) rectangle (2.25,-1);
    \node (DD) at (0.45,0.8) {$\mathsf{D}$};
    
    \node (GA) at (0.75,-0.5) {$GA$};
    \node (FB) at (1.75,0.5) {$FB$};
    \node (FA) at (0.75,0.5) {$FA$};
    \node (GB) at (1.75,-0.5) {$GB$};
    
    \draw[->] (FA) -- node[above, pos=0.5] {$Ff$} (FB);
    \draw[->] (GA) -- node[below, pos=0.5] {$Gf$} (GB);
   \draw[->] (FA) -- node[left, pos=0.5] {$\alpha_A$} (GA);
   \draw[->] (FB) -- node[right, pos=0.5] {$\alpha_B$} (GB);
    
	\draw[dashed, ->, thick] (-0.4, 0.5) to[bend left=30] (0.4,0.5);
    \node (F) at (0,0.75) {$F$};
    \draw[dashed, ->, thick] (-0.4,-0.5) to[bend right=30] (0.4,-0.5);
    \node (G) at (0,-0.75) {$G$};
    \draw[->, thick, double] (0,0.5) -- (0,-0.5);
	\node (AAA) at (0.13,0) {$\alpha$};

\end{tikzpicture}
\end{document}
```

>[!definition]+ Vertical composition
> Given functors $F,G,H:\mathsf{C}\to \mathsf{D}$, and natural transformations $\alpha:F\Rightarrow G$ and $\beta:G\Rightarrow H$, we define the *vertically composed* natural transformation $\beta\alpha$ given by $\{ \beta_{X}\alpha_{X}\in \mathrm{\mathrm{Mor}}_{\mathsf{D}}\mid X\in \mathsf{C} \}$, where the morphisms are components of the respective natural transformations.

>[!definition]+ Functor category
> Given categories $\mathsf{C}$ and $\mathsf{D}$, the *functor category* $[\mathsf{C},\mathsf{D}]$ is defined as follows:
>- Objects of the category are functors from $\mathsf{C}$ to $\mathsf{D}$. $$  \mathrm{Obj}_{[\mathsf{C},\mathsf{D}]} := \mathrm{Hom}_{\mathsf{Cat}}(\mathsf{C},\mathsf{D}).  $$
>- Morphisms are natural transformations between the functors.

^f9db27

>[!proof]- Functor category is a category
> We show that the functor category is indeed a category.
>- Firstly notice that we do have a class of functors and one of natural transformation between possible pairs, and since each natural transformation is a family of morphisms, and all those morphisms have their domains and codomains being images of objects of $\mathsf{C}$ under the same functors $F$ and $G$, we have uniquely defined domain and codomain for the natural transformation.
>- For vertically composable natural transformations, vertical composition gives us composition, and since for any $X\in \mathsf{C}$, the morphisms are composable associatively, the vertical composition is also associative.
>- The identity natural transformation $\mathrm{id}$, given by the family $\{ \mathrm{id}_{X}\mid X\in \mathsf{C} \}$, is an identity. 
>
> Therefore the functor category $[\mathsf{C},\mathsf{D}]$ is indeed a category, with vertical composition. <p align="Right">$\blacksquare$</p>

>[!definition]+ Natural isomorphism
> A natural transformation $\alpha:F\Rightarrow G$ is called a *natural isomorphism* if it is an isomorphism in the functor category, and corresponding $F$ and $G$ are said to be *naturally isomorphic*, denoted $F\approx G$.

^707e34

