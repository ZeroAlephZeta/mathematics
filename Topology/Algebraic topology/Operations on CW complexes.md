---
tags:
  - topology
  - homotopy-theory
---
### Basic operations
#### Product

>[!proposition]+ Product complex
> Given CW complexes $X$ and $Y$, $X\times Y$ is also a complex with $$\mathcal{E}:=\{ e_{1}\times e_{2} \mid e_{1}\in \mathcal{E}_{X} \text{ and }e_{2}\in \mathcal{E}_{Y} \}.$$

>[!proof]-
> We check each part of the [[Cell complex#^ed2f8c|long definition]] and confirm that indeed this cellular decomposition $\mathcal{E}$ turns $X\times Y$ into a CW complex, with all the required maps formed naturally.
 >Throughout the proof we repeatedly use the fact that $\mathbb{D}^{m}\times \mathbb{D}^{n}\cong\mathbb{D}^{m+n}$ and similarly $e^{(m)}\times e^{(n)}\cong e^{(m+n)}$. From this we see that the cellular decomposition $\mathcal{E}$ indeed consists of open balls, i.e. if $e\in \mathcal{E}$ then there is $n\in \mathbb{N}_{0}$ such that $e\cong\mathrm{int}(\mathbb{D}^{n})$.
 >Then we see that characteristic maps also behave well with this structure, as for any $\Phi_{\alpha}$ and $\Phi_{\beta}$ with $\alpha\in\Lambda_{m}$ and $\beta \in \Lambda_{n}$, there is $\Phi: \mathbb{D}^{m+n}_{\lambda}\to X\times Y$ such that $$  \mathrm{int}(\mathbb{D}^{m+n}_{\lambda})\overset{ \Phi_{\lambda} }{ \cong  } e^{(m+n)}_{\lambda} \cong e^{(m)}_{\alpha}\times e^{(n)}_{\beta},  \quad \text{where } \lambda \in \Lambda \cong \Lambda_{m}\times \Lambda_{n}. $$
 >We can form the corresponding sequence of skeletons, and also the gluing maps from the characteristic map restricted to the boundary of the disks.
 >For closure finiteness, [[Product topology#^35b772|since]] $\overline{e_{\alpha}}\times  \overline{e_{\beta}}=\overline{e_{\alpha}\times e_{\beta}}$, and a product of two finite disjoint unions is a finite union of corresponding products, we see that the closure of any cell $e_{\alpha}\times e_{\beta}$ is also covered in a finite union of cells.
 >We also see that the weak topology on $X\times Y$ makes it a Hausdorff space the same way it does for $X$ and $Y$. <p align="Right">$\blacksquare$</p>

>[!remark]- Finer than product topology
> The weak topology on $X\times Y$ due to the cellular decomposition ends up being *finer* than the product topology, sometimes. This is avoidable if either $\mathcal{E}_{X}$ or $\mathcal{E}_{Y}$ are finite, or both are countable. *Proof of claim missing.*
> Also, this rarely comes up as an issue anyway.

#### Quotient

>[!definition]+ Quotient complex
> Given CW complex $X$ and subcomplex $A$, the *quotient complex* $X/A$ is (homeomorphic to) a complex with cellular decomposition $\{ e_{A} \}\cup \mathcal{E}_{X}\setminus \mathcal{E}_{A}$, where $e_{A}\cong \mathbb{D}^{0}$ is a point "corresponding to the subcomplex $A$".

There are some adjustments required for the characteristic maps to fit in properly, that now we reduce all characteristic maps for cells of $A$ to one singleton map.

#### Cone and suspension

>[!definition]+ Cone and suspension
> Given a topological space $X$,
>- the *cone on $X$* is the space $CX:=(X\times I)/(X\times \{ 0 \})$, and
>- the *suspension on $X$* is the space $SX:=(X\times I)/(X\times \{ 0,1 \})$.

>[!proposition]+ Cone and suspension of CW complex
> The cone and suspension of a CW complex are CW complexes with the standard $\{ e^{0}_{1},e^{0}_{2},e^{1} \}$ cellular decomposition of $I$.

>[!proof]-
> The cellular decomposition $\{ e^{0}_{1},e_{2}^{0},e^{1} \}$ of $I$ make it rather simple as now $X\times I$ is a cell complex, and both $X\times \{ 0 \}$ and $X\times \{ 0,1 \}$ are subcomplexes with decompositions from $\{ e^{0} \}$ and $\{ e_{1}^{0},e_{2}^{0} \}$, which means their quotients, $CX$ and $SX$ are CW complexes as well. <p align="Right">$\blacksquare$</p>

One can even suspend maps. Given a map $f:X\to Y$, there is a unique map $Sf:SX\to SY$ that makes the following diagram commute, where $q_{X}:X\times I\to SX$ and $q_{Y}:Y\times I\to SY$ are the canonical quotient maps.

```tikz
 \usepackage{tikz-cd}
 \usepackage{amsmath}
 \begin{document}
 \begin{tikzcd}[scale=1.5,transform shape,column sep=7em, row sep=4em,cells={nodes={scale=1.5}},every label/.append style={font=\small},
 arrows={line width=0.7pt}]
 X\times I \arrow[r,"f\times \mathrm{id}"]\arrow[d,two heads,"q_X"] & Y\times I \arrow[d,two heads,"q_Y"] \\
 SX \arrow[r,"Sf"] & SX 
 \end{tikzcd} 
 \end{document} 
```

>[!proposition]+ Contractibility
> The cone of a space is contractible. 

In general, the suspension is not contractible. For example, the suspension of $\mathbb{S}^{1}$ is $\mathbb{S}^{2}$.

>[!proof]-
> For any space $X$, the cone $CX$ is the mapping cylinder for a constant map. $CX\cong M_{(p)}$. Since a mapping cylinder deformation retracts onto the codomain, we see that $CX$ deformation retracts to $\{ p \}$ and is therefore homotopic to it, $CX\simeq \{ p \}$ and is contractible. <p align="Right">$\blacksquare$</p>


#### Reduced suspension

^7554b8

>[!definition]+ Reduced suspension
> Given a pointed complex $(X,x_{0})$, the *reduced suspension on* $X$ is $$  \Sigma X:= SX/(\{ x_{0} \}\times I) = (X\times I)/(X\times \{ 0,1 \}\cup \{ x_{0} \}\times I).  $$

The subspace $\{ x_{0} \}\times I$ is contractible. [[Operations on CW complexes#^fc95fc|Therefore]] $\Sigma X\simeq SX$. But the reduced suspension is much well behaved. Firstly, the cellular decomposition of the reduced suspension is much simpler than that of the suspension, and more over, it distributes over wedging:

>[!proposition]+ Distribution
> For pointed complexes $(X,x_{0})$ and $(Y,y_{0})$, $\Sigma(X\vee Y)=(\Sigma X)\vee(\Sigma Y)$.

>[!proof]-



#### Join

A join is a generalisation of cones and suspensions to two spaces. A cone joins every point of a space to a single point by "line segments", and a suspension joins every point of the space to two points. A *join* connects every point of a space to every point of another in a similar fashion.

>[!definition]+ Join 
> Given two spaces $X$ and $Y$, their join is defined by $X*Y:= (X\times Y\times I)/\sim$ where $$\forall x,x_{1},x_{2}\in X, y,y_{1},y_{2}\in Y,\, (x,y_{1},0)\sim (x,y_{2},0) \text{ and }(x_{1},y,1)\sim (x_{2},y,1).  $$
> We collapse $X\times Y\times \{ 0 \}$ to a copy of $X$ and $X\times Y\times \{ 1 \}$ to a copy of $Y$. Note that $X*Y\cong Y*X$.

There is a natural cellular decomposition of $X*Y$, that given by $\mathcal{E}_{X}\cup \mathcal{E}_{Y}\cup \mathcal{E}_{J}$ where $\mathcal{E}_{J}$ is the cellular decomposition of the product complex $X\times Y\times(0,1)$.

###### Formal linear combinations

We can see the join $X*Y$ of two spaces as the set of formal linear combinations $$  \{ tx+(1-t)y \mid t\in I,x\in X,y\in Y \}  $$
where we identify $0x+1y\sim y$ and $1x+0y\sim x$.
In a similar fashion, we can express the join $(X_{1}*\cdots*X_{n})$ of $n$ spaces as the set of formal linear combinations $$  \left\{  \sum_{i=1}^{n} t_{i}x_{i} : x_{i}\in X_{i},t_{i}\in[0,1],\Sigma_{i} t_{i}=1  \right\}  $$
where we identity any $0x_{i}$ term as the additive identity.

This naturally motivates us to look at the simplest $n$-joins: those with point spaces.

###### Simplices

>[!definition]+ Simplex
> A *simplex* $\sigma$ (or $\Delta^{n}$) of dimension $n$ is a join of $(n+1)$ point-spaces.

A simplex is just the polyhedron with the highest dimension for a given number of vertices. So $\Delta^{0}$ is a point, $\Delta^{1}$, $\Delta^{2}$, $\Delta^{3}$ being line segment, triangle, and tetrahedron respectively.

>[!proposition]+ Spheres are simplices
> $$  \Delta^{n}\cong \mathbb{S}^{n}.  $$

>[!proof]-

#### Wedge sum

>[!definition]+ Wedge sum
> Given family of pointed spaces $\mathcal{F}:=\{ (X_{\alpha},x_{\alpha})\mid \alpha\in\Lambda \}$, the *wedge sum* of $\mathcal{F}$ is the glued space $$ \bigvee_{\alpha}X_{\alpha}:= \coprod_{\alpha} X_{\alpha} \Big /\!\! \sim \quad\text{where}\quad x_{\alpha}\sim x_{\beta},\,\forall \alpha,\beta\in\Lambda.  $$
> where all of the points $x_{\alpha}$ are identified.

>[!proposition]+ Skeletal quotient
> For a CW complex $X$ and any two consecutive skeletons $X^{n},X^{n-1}$, we have $$  X^{n}/X^{n-1} \cong \bigvee_{\alpha} \mathbb{S}^{n}_{\alpha}  $$
> where the each index $\alpha$ corresponds to each $n$-cell $e^{n}_{\alpha}$ of $X$.

>[!proof]-


#### Smash product

>[!definition]+ Smash product
> For pointed spaces $\mathcal{F}:=\{ (X_{\alpha},x_{\alpha}):\alpha\in\Lambda \}$, the *smash product* of the spaces in $\mathcal{F}$ is defined to be $$  \bigwedge_{\alpha}X_{\alpha}:= \prod_{\alpha}X_{\alpha} \Big/ \bigvee_{\alpha}X_{\alpha}.   $$

>[!proposition]+ Smash of spheres
> $$  \mathbb{S}^{m}\wedge \mathbb{S}^{n}\cong \mathbb{S}^{m+n}.  $$

>[!proof]-

### Homotopy criteria

#### Subspace collapse

^fc95fc

>[!proposition]+ Contractible subspace collapse
> Let $X$ be a CW complex with subcomplex $A$. If $A$ is contractible then $X/A\simeq X$.

>[!proof]-

##### Examples

###### Graphs

Since any discrete collection of points is contractible, every graph is homotopic to a disjoint union of wedges of circles.

```tikz
\usepackage{tikz-cd}
\usepackage{amsmath}
\begin{document}
\usetikzlibrary{calc}

\begin{tikzpicture}[scale=1.3, every node/.style={circle, fill, inner sep=1.5pt}, baseline={(current bounding box.center)}
]

%%%% LEFT: Graph with 5-edge and 3-edge components %%%%

% Component with 5 edges
\node (A1) at (-6,1) {};
\node (A2) at (-4.8,1) {};
\node (A4) at (-4.8,-0.2) {};
\node (A5) at (-5.8,-0.1) {};

\draw (A1)--(A2)--(A4)--(A5);
\draw (A2)--(A4);
\draw (A5)--(A2);
\draw (A4)--(A1);

% Component with 3 edges
\node (B1) at (-5.5,-1.3) {};
\node (B2) at (-4.6,-1.4) {};
\node (B3) at (-5,-2) {};

\draw (B1)--(B2)--(B3)--(B1);

\end{tikzpicture}

\quad\quad $\simeq$  \quad\quad

\begin{tikzpicture}[scale=1.3, every node/.style={circle, fill, inner sep=1.5pt}, baseline={(current bounding box.center)}
]

% Basepoints
\node (W5) at (2,0.8) {};
\node (W3) at (2,-1.2) {};

\begin{scope}[xscale=2.2, yscale=2.2]

% Five loops evenly spaced
\foreach \angle in {90,162,234,306,18}{
    \draw[thick] (W5) to[out=\angle+30, in=\angle-30, loop] ();
}

% Three loops evenly spaced
\foreach \angle in {90,210,330}{
    \draw[thick] (W3) to[out=\angle+40, in=\angle-40, loop] ();
}

\end{scope}

\end{tikzpicture}

\end{document}
```

This gives us a nice but no so useful way to classify graphs, since $\bigvee_{m}\mathbb{S}^{1}\simeq \bigvee_{n}\mathbb{S}^{1}$ only if $m=n$. This can be proven by the [[Euler characteristic]] and also by the Fundamental group.

###### Sphere and circle

^3a6e87

One remarkable thing is that $\mathbb{S}^{2}\wedge \mathbb{S}^{1}\simeq \mathbb{S}^{2}/\mathbb{S}^{0}$. This is because both are formed by appropriate collapses of the space formed by $\mathbb{S}^{2}$ with $\mathbb{D}^{1}$ attached at two distinct points (north and south poles, let's say). The cellular decomposition has two $\mathbb{D}^{0}$ points, two $\mathbb{D}^{1}$ lines and a $\mathbb{D}^{2}$, with both $\mathbb{D}^{1}$ attached to the two points, and the $\mathbb{D}^{2}$ attached to one of the lines. Since each cell is contractible, we see that collapsing the $\overline{e}^{1}$ on the $\overline{e}^{2}$ gives $\mathbb{S}^{2}\wedge \mathbb{S}^{1}$, and collapsing the other $\overline{e}^{1}$ gives $\mathbb{S}^{2}/\mathbb{S}^{0}$.

INSERT TIKZ

###### Bead chain

###### [[Operations on CW complexes#^7554b8|Reduced suspension]]

#### Homotopic gluing

When we glue spaces, we expect that if two gluing maps are homotopic then the resulting glued spaces would be homotopic as well.

>[!proposition]+ Homotopic gluing
> Homotopic maps give homotopic attachments. For topological spaces $X_{0},X_{1}$, subspace $A\subseteq X_{0}$, and gluing maps $f,g:A\to X_{1}$, we have $$  f\simeq g \Longrightarrow X_{0}\sqcup _{f}X_{1}\simeq X_{0}\sqcup _{g}X_{1}.  $$

>[!proof]-

##### Examples

###### Sphere with circle

As in [[Operations on CW complexes#^3a6e87|this]] example, $\mathbb{S}^{2}/\mathbb{S}^{0}$ is obtained from $\mathbb{S}^{2}\sqcup_{f}\mathbb{S}^{1}$ where $\mathbb{S}^{2}\supseteq A\cong\mathbb{D}^{1}$ and $f:A\to \mathbb{S}^{1}$ is the canonical quotient map. Since $A$ is contractible, $f\cong(x_{0})$, with $(x_{0})$ being the constant map to $x_{0}\in \mathbb{S}^{1}$. Therefore $$  \mathbb{S}^{2}/\mathbb{S}^{0} \simeq \mathbb{S}^{2}\sqcup _{f}\mathbb{S}^{1} \simeq \mathbb{S}^{2}\sqcup _{(x_{0})}\mathbb{S}^{1}\simeq \mathbb{S}^{2}\wedge \mathbb{S}^{1}.  $$

###### Subcomplexes

>[!proposition]+ Mapping cone
> Given complex $X$ and subcomplex $A$, with the canonical inclusion $j:A\hookrightarrow X$, and the mapping cone $C_{j}$ of the inclusion, 
> $$  X/A \simeq C_{j}.  $$

>[!proof]-

>[!proposition]+ Suspension
> Given complex $X$ and contractible subcomplex $A$ with suspension $SA$, $$  X/A\simeq X\vee SA.  $$

>[!proof]-

