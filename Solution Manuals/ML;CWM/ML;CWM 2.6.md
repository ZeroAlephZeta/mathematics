---
aliases:
  - Comma Categories
---
### Problem 1

If $K$ is a commutative ring, show that the comma category $K\downarrow\mathbf{CRing}$ is the (usual) category of all small commutative $K$-algebras.

##### Solution

---

### Problem 2

If $t$ is a terminal object in $C$, prove that $(C\downarrow t)$ is isomorphic to $C$.

##### Solution

---

### Problem 3

Complete eqn. 6 by defining $P$, $Q$, and $R$ on the arrows.

##### Solution

---

### Problem 4

(S.A. Huq). Given functors $T,S:D\to C$, show that a natural transformation $\tau: T\Rightarrow S$ is the same thing as a functor $\tau: D\to(T\downarrow S)$ such that $P\tau=Q\tau=\mathrm{id}_{D}$, with $P$ and $Q$ being the projections of eqn. 5.

##### Solution

---

### Problem 5

Given any commutative diagram of categories and functors

```tikz
  \usepackage{tikz-cd} 
 \usepackage{amsmath}
\begin{document}
  
 \begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},arrows={line width=0.7pt}]

& &	X
	\arrow[dll,"{P'}"]
	\arrow[drr,"{Q'}"]
	\arrow[d,"{R'}"]
& & \\ 

E
	\arrow[r]
& C
& C^2
	\arrow[l]
	\arrow[r]
& C
& D
	\arrow[l]

\end{tikzcd} 

\end{document}
```

 (bottom row as in eqn. 5), prove that there is a unique functor $L: X\to(T\downarrow S)$ for which $P'=PL$, $Q'=QL$, and $R'=RL$. This describes $(T\downarrow S)$ as a "pull-back".

##### Solution

---

### Problem 6

1. For fixed small $C$, $D$, And $E$, show that $(T,S)\mapsto(T\downarrow S)$ is the object function of a functor $$  (C^{E})^{\mathrm{op}}\times (C^{D})\to \mathbf{Cat}.  $$
2. Describe a similar functor for variable $C$, $D$, and $E$.

##### Solution

---