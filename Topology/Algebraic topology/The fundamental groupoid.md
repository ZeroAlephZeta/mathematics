---
aliases:
  - fundamental group
  - the fundamental group
  - fundamental groupoid
tags:
  - topology
  - homotopy-theory
---

### Homotopy of paths

>[!definition]+ Path
> A *path* in a topological space $X$ from $x_{0}\in X$ to $x_{1}\in X$ is a continuous map $p:I\to X$ such that $p(0)=x_{0}$ and $p(1)=x_{1}$.

As usual we always take $I:=[0,1]$.

>[!definition]+ Path homotopy
> A *path-homotopy* from $x_{0}\in X$ to $x_{1}\in X$ is a continuous map $P:I\times I\to X$ such that $P(0,t)=x_{0}$ and $P(1,t)=x_{1}$ for all $t\in I$.
> In other words, a *path-homotopy* between paths $p_{0}$ and $p_{1}$ from $x_{0}$ to $x_{1}$ is a [[Homotopy#^3df448|homotopy rel]] $\{ 0,1 \}$.
> 
> Consequently, two paths $p,q:I\to X$ between the same points $x_{0},x_{1}$ are said to be *path-homotopic*, $p\simeq_{p}q$, if there is a path-homotopy $P:I\times I\to X$ such that $P(t,0)=p(t)$, $P(t,1)=q(1)$, $P(0,t)=x_{0}$, and $P(1,t)=x_{1}$ for all $t\in I$.

Considering the following set: $$  P(x_{0},x_{1}):= \{ f:I\to X\mid f(0)=x_{0}\text{ and }f(1)=x_{1} \},  $$
we see that path homotopy $(\simeq_{p})$ is an equivalence on $P(x_{0},x_{1})$ for all $x_{0},x_{1}\in X$. In fact, the quotient $P(x_{0},x_{1})/\simeq_{p}$ is exactly the hom-set in the fundamental groupoid.

>[!definition]+ Path concatenation
> Given $f,g:I\to X$ with $f(0)=x_{0}$, $g(1)=x_{2}$, and $f(1)=g(0)=x_{1}$, we define the *concatenation* of $f$ and $g$ as a path from $x_{0}$ to $x_{2}$ as follows:
> $$  (f*g):I\to X \text{ by } (f*g)(t)=\begin{cases}
f(2t) & \text{if }t\leq \frac{1}{2} \\
g(2t-1) & \text{if }t\geq \frac{1}{2}
\end{cases}  $$

### Functors towards groups

The main goal is to construct the following:

```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\begin{document}
\begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

			& \mathsf{Gpd} 
				\arrow[dr,"\mathrm{Aut}"]
						&
									&
									                  
						\\
\mathsf{Top} 
	\arrow[ur,"\Pi_1"]
	\arrow[dr,"\mathrm{Sec}"']
	\arrow[rr,"X\mapsto\{ \pi_{1}(X{,}x) \mid x\in X \}"] 
			&              & \mathrm{Fam}(\mathsf{Grp})
							\arrow [r, "choice", "\mathrm{eval}_x"']                          & \mathsf{Grp}
						     
						\\
			
			& \mathrm{Fam}(\mathsf{Top_*})
				\arrow[ur,"\mathrm{Fam}(\pi_1)"']
						&              &
						
						\\
						
			&			& \mathsf{Grp}
							\arrow[uu, dotted, "\tiny (\mathrm {Fam})"']                                      &                        
						
						\\
						
              & \mathsf{Top_{*}}
				\arrow[uu, dotted, "\tiny (\mathrm {Fam})"]
				\arrow[ur, "\pi_1"']
						&               &

\end{tikzcd}
\end{document}
```
 

>[!definition]+ Fundamental groupoid
> The *fundamental groupoid* $\Pi_{1}:\mathsf{Top}\to \mathsf{Gpd}$ is a [[Category#^4284b6|functor]], such that for a topological space $\mathcal{X}=(X,\mathcal{T})$, $\Pi_{1}(\mathcal{X})$ is a [[groupoid]] whose objects are the points in the space, and morphisms are path-homotopy classes of paths between objects.
> More precisely, $\mathrm{Obj}_{\Pi_{1}(\mathcal{X})}=X$, and $$  \mathrm{Hom}_{\Pi_{1}(\mathcal{X})}(x_{0},x_{1}) := P(x_{0},x_{1})/\simeq_{p}.   $$
> For $[f]:x_{0}\to x_{1}$ and $[g]:x_{1}\to x_{2}$, we define composition as  $[g][f]:=[f*g]$.
> The identity $\mathrm{id}_{x}$ is the constant path $(x):t\mapsto x$.
> 
> For any continuous map $f:\mathcal{X}\to \mathcal{Y}$, $\Pi_{1}(f)$ is a functor from $\Pi_{1}(\mathcal{X})$ to $\Pi_{1}(\mathcal{Y})$ such that the following hold:
> - $(\Pi_{1}f)(x)=f(x)$, for all objects $x\in \Pi_{1}(\mathcal{X})$.
> - $(\Pi_{1}f)[p]=[f\circ p]$ for all $[p]:x_{0}\to x_{1}$ in $\Pi_{1}(\mathcal{X})$.

>[!proposition]+ Fundamental groupoid
> The fundamental groupoid $\Pi_{1}$ is a functor.

>[!proof]-
> To show that $\Pi_{1}$ is a functor, we show the following:
>- for any topological space $X$, $\Pi_{1}(X)$ is a groupoid,
>- any continuous map $f:X\to Y$ gives a groupoid functor $\Pi_{1}f$,
>- the identity map gives the identity functor on groupoid, and
>- composition of maps gives composition of groupoid functors.
>
>Firstly, $\Pi_{1}(X)$ is a groupoid because for any path $f$ from $x_{0}$ to $x_{1}$, there is the reverse path $\overline{f}$ from $x_{1}$ to $x_{0}$ given by $\overline{f}(t):=f(1-t)$, and $[\overline{f}][f]=\mathrm{id}_{x_{0}}$, by the following path-homotopy:
> $$  F(t,s):= \begin{cases}
f(2t) & \text{if }t\leq \frac{1-s}{2} \\
\overline{f}(2t-1) & \text{if }t\geq \frac{1+s}{2} \\
f(1-s)=\overline{f}(s) & \text{otherwise}
\end{cases}  $$
> Notice that $F(t,1)=x_{0}$ for all $t\in I$. Therefore $f* \overline{f}\simeq(x_{0})$, so $[\overline{f}][f]=[f* \overline{f}]=\mathrm{id}_{x_{0}}$. Similarly $[f][\overline{f}]=[\overline{f}*f]=\mathrm{id}_{x_{1}}$. Therefore every morphism $p\in \mathrm{Hom}_{\Pi_{1}(X)}(x_{0},x_{1})$ is isomorphism, so $\Pi_{1}(X)$ is a groupoid.
> 
> For any path $p:I\to X$ from $x_{0}$ to $x_{1}$, and continuous map $f:X\to Y$, $f\circ p$ is a path from $f(x_{0})$ to $f(x_{1})$. Continuous images of homotopic paths are homotopic as well, so the function $\Pi_{1}f[p]:=[f\circ p]$ is well defined, since if $p \simeq_{p}q$ then $f\circ p \simeq_{p} f\circ q$. This is a groupoid functor, since $$\begin{align}
\Pi_{1}f(\mathrm{id}_{x})=\Pi_{1}f[(x)] & =[(f(x))]=\mathrm{id}_{f(x)}, \text{ and}\\
(\Pi_{1}f)[p][q]=\Pi_{1}f[q*p] =[f\circ( & q*p)] =[f\circ q][f\circ p]=(\Pi_{1}f[p])(\Pi_{1}f[q]).
\end{align}$$
> 
> Consider the map $\mathrm{id}_{X}:X\to X$. We see that $(\Pi_{1}\mathrm{id}_{X})(x)=\mathrm{id}_{X}(x)=x$, and $\Pi_{1}\mathrm{id}_{X}[f]=[\mathrm{id}_{X}\circ f]=[f]$, so $\Pi_{1}$ preserves identities.
> 
> Finally, for $f:X\to Y$ and $g:Y\to Z$ and path $p$ in $X$, we see the following: $$  \begin{align}
\Pi_{1}(g\circ f)(x) = (g\circ f)(x) & = g(f(x)) = (\Pi_{1}g)f(x) = (\Pi_{1}g)(\Pi_{1}f)(x), \\
\Pi_{1}(g\circ f)[p] =[(g\circ f)\circ p] & = [g\circ (f\circ p)]= (\Pi_{1}g)[f\circ p] = (\Pi_{1}g)(\Pi_{1}f)[p].
\end{align}  $$
> 
> Therefore we see that indeed $\Pi_{1}$ is a functor. <p align="Right">$\blacksquare$</p>

(*The following definitions and concepts are purely for the sake of generating enough machinery to be able to understand that diagram, and has not much to do with the acutal conceptual content.*)
This $\Pi_{1}$ functor gives us enough machinery to contain all the information of the fundamental groups of the space in one algebraic object, the fundamental groupoid. In order to obtain the explicit family of fundamental groups from the groupoid, one uses the $\mathrm{Aut}$ functor.

*The $\mathrm{Aut}$ functor.* This functor is defined as follows: for any $G\in \mathsf{Gpd}$, we define $$  \mathrm{Aut}(G):= \{ \mathrm{Aut}_{G}(x)\mid x\in G \}\in \mathrm{Fam}(\mathsf{Grp}).  $$
Here of course $\mathrm{Aut}_{G}(x)$ is the automorphism group of the object $x$ in the groupoid $G$. For a groupoid functor $F:G\to H$ (morphism in $\mathsf{Gpd}$), define $\mathrm{Aut}F$ to be the morphism $(F,\{ \varphi_{x}:x\in G \})$ where for each $x\in G$, $\varphi_{x}:\mathrm{Aut}_{G}(x)\to \mathrm{Aut}_{H}F(x)$ is a homomorphism of the automorphism groups, defined by $\varphi_{x}:f\to F(f)$. The functoriality of $\mathrm{Aut}$ follows directly from the functoriality of the morphisms in $\mathsf{Gpd}$. 

---

