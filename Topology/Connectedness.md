---
tags:
  - topology
---
##### Definitions

>[!definition]+ Separation and connectedness
> A *separation* of a topological space $(X,\mathcal{T})$ is a pair $(U,V)$ of non-empty open sets partitioning $X$, i.e. with 
>- $U,V\in \mathcal{T}$, 
>- $U\cap V=\emptyset$, 
>- $U,V\ne\emptyset$, and 
>- $U\cup V=X$. 
>
> If there is no separation of $(X,\mathcal{T})$, then the space is called *connected*.

>[!corollary]+ Clopen sets
> A space $(X,\mathcal{T})$ is connected if and only if the only clopen sets are $\emptyset$ and $X$.

>[!corollary]+ Connected subspace
> A connected subspace of a disconnected space is contained in only one of any two separating sets. That is, if $(A,B)$ separates $(X,\mathcal{T})$, and subspace $Y$ is connected, then $Y\subseteq A$ or $Y\subseteq B$.

>[!remark]- Negative definition
> The definition of connectedness is inherently negative, hence all the fundamental propositions and results will have natural contradiction or contrapositive proof only.

#### Results regarding connectedness

>[!lemma]+ Subspace connectedness
> Any separation of a subspace $(Y,\mathcal{T}_{Y})$ of $(X,\mathcal{T})$ is a pair of non-empty partitioning sets such that none contains a limit point of the other.
> Namely, $(A,B)$ separates $Y$, a subspace of $X$ if and only if
>- $A\cap B=\emptyset$, $A,B\ne\emptyset$, $A\cup B=Y$, and
>- $\overline{A}\cap B=A\cap \overline{B}=\emptyset$.

>[!proof]-
> ($\quad\Longrightarrow\quad$) In any such separating pair, $A,B$ are clopen, hence both closed, hence $\overline{A}=A$ and $\overline{B}=B$. Therefore $$  \overline{A}\cap B=A\cap \overline{B}=A\cap B=\emptyset ,  $$
> and all other conditions also hold since it is a separation.
> 
> ($\quad\Longleftarrow\quad$) The closures are in $Y$, so it must be that $\overline{A}, \overline{B}\subseteq Y$. Consider any $x\in \overline{A}$. Since $x\not\in B$, we have $x\in A$, hence $\overline{A}\subseteq A$, and $A$ is closed and $B$ is open. Similarly $B$ is also closed, and $A$ is open, hence with the other conditions, $(A,B)$ is indeed a separation of $Y$. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Connected union
> The union of any collection of connected subspaces with a common point is connected as well. That is, if all subspaces $\{ Y_{\alpha} \}$ are connected and $\bigcap_{\alpha}Y_{\alpha}\ne \emptyset$, the subspace $\bigcup_{\alpha}Y_{\alpha}$ is connected as well.

>[!proof]-
> For the sake of contradiction assume that $(A,B)$ is a separation of $\bigcup_{\alpha}Y_{\alpha}$. Then for any $\alpha\in\Lambda$, $Y_{\alpha}$ is in exactly one of $A$ and $B$. Also, since both $A$ and $B$ are non-empty, it must be that there are $\lambda,\mu\in\Lambda$ such that $Y_{\lambda}\subseteq A$ and $Y_{\mu}\subseteq B$. But $A\cap B=\emptyset$ whereas $Y_{\lambda}\cap Y_{\mu}\ne\emptyset$.($\rightarrow\leftarrow$) <p align="Right">$\blacksquare$</p>

>[!proposition]+ Connected image
> The image of a connected space under a continuous map is connected.

^858198

>[!proof]-
> (Partial contrapositive) Suppose $f:X\to Y$ is continuous and $(f[X],\mathcal{T'})$, image of $(X,\mathcal{T})$ has a separation $(U,V)$. Then we notice the following:
>- $f^{-1}[U],f^{-1}[V]\in \mathcal{T}$ since $U,V\in \mathcal{T'}$ and $f$ is continuous.
>- $f^{-1}[U]\cap f^{-1}[V]=f^{-1}[U\cap V]=f^{-1}[\emptyset]=\emptyset$.
>- $f^{-1}[U]\ne\emptyset\ne f^{-1}[V]$, since $U\ne\emptyset\ne V$.
>- $f^{-1}[U]\cup f^{-1}[V]=f^{-1}[U\cup V]=f^{-1}[f[X]]=X$.
>Therefore $(f^{-1}[U],f^{-1}[V])$ is a separation of $(X,\mathcal{T})$. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Connected product
> If in a finite collection $\{ X_{i} \}_{i=1}^{n}$, all spaces are connected, then the product space $\prod_{i=1}^{n}X_{i}$ is also connected.

>[!proof]-
> We prove for products of two spaces and induct.
> Suppose $X,Y$ are connected but $X\times Y$ is not, and has a separation $(\mathbf{U},\mathbf{V})$. Then since $\pi_{1}$ and $\pi_{2}$ [[Continuous maps#^35e3e5|are open maps]], we see that 
>- $\pi_{1}[\mathbf{U}],\pi_{1}[\mathbf{V}]\in \mathcal{T}_{X}$ and $\pi_{2}[\mathbf{U}],\pi_{2}[\mathbf{V}]\in \mathcal{T}_{Y}$.
>- $\pi_{1}[\mathbf{U}]\cup \pi_{1}[\mathbf{V}]=\pi_{1}[\mathbf{U}\cup \mathbf{V}]=X$, and $\pi_{2}[\mathbf{U}]\cup \pi_{2}[\mathbf{V}]=Y$.
>- $\pi_{1}[\mathbf{U}],\pi_{2}[\mathbf{U}],\pi_{1}[\mathbf{V}],\pi_{2}[\mathbf{V}]$ are all non-empty.
>
> Now since $X$ and $Y$ are assumed to be connected, there has to be $x\in \pi_{1}[\mathbf{U}]\cap \pi_{1}[\mathbf{V}]$ and $y\in \pi_{2}[\mathbf{U}]\cap \pi_{2}[\mathbf{V}]$, and hence $$  (x,y)\in \Big(\pi_{1}[\mathbf{U}]\cap \pi_{1}[\mathbf{V}]\Big)\times \Big(\pi_{2}[\mathbf{U}]\cap \pi_{2}[\mathbf{V}]\Big) = \Big(\pi_{1}[\mathbf{U}]\times  \pi_{2}[\mathbf{U}]\Big)\cap  \Big(\pi_{1}[\mathbf{V}]\times  \pi_{2}[\mathbf{V}]\Big) ,  $$
> so $(x,y)\in \mathbf{U}\cap \mathbf{V}$. ($\rightarrow\leftarrow$)
> Therefore $X\times Y$ must be connected as well.
> 
> Now suppose that similarly any $n$-product $X_{1}\times\dots \times X_{n}$ of connected sets is connected. Then it must also be that the binary product $(X_{1}\times\dots \times X_{n})\times X_{n+1}$ is connected as well, for $X_{n+1}$ connected. But we know the homeomorphism exists: 
> $$  (X_{1}\times \dots \times X_{n})\times X_{n+1} \cong X_{1}\times \dots \times X_{n+1}.  $$
> Therefore any $(n+1)$-product of connected spaces is connected as well. Therefore any finite product of connected spaces is connected. <p align="Right">$\blacksquare$</p>

#### Connected subspaces of real line

>[!definition]+ Linear continuum
> A totally ordered set $L$ with $<$ is said to be a *linear continuum* if
>- for all $x<y\in L$, there is $z\in L$ such that $x<z<y$.
>- any non-empty subset $A\subseteq L$ bounded above has supremum in $L$.

>[!proposition]+ Connected continuum
> Any linear continuum in order topology $(L,\mathcal{T}_{<})$ is connected, and so are all intervals and rays in $L$.

>[!proof]-
> We show that any [[Subspace topology#^8362cf|convex set]] $Y\subseteq L$ is connected. The rest immediately follow since the whole space and any of its intervals and rays are connected.
> Suppose for the sake of contradiction that $Y$ is not connected and $(A,B)$ separates $Y$. Then consider any $a\in A$ and $b\in B$, and take the two open sets $A_{0}:=A\cap[a,b]$ and $B_{0}=B\cap[a,b]$ in the subspace $[a,b]$. Clearly, $(A_{0},B_{0})$ is a separation of $[a,b]$. (*Since they are open, non-empty, and partition $[a,b]$*.) Now consider $s:=\sup(A_{0})$, and where it belongs. If $s\in A_{0}$, then any neighbourhood $(x,y)$ of $s$ contains points $b'\in(s,y)$, by the first condition of linear continuum, which are not in $A_{0}$, so $A_{0}$ is not open. Similarly, if $s\in B_{0}$, then also any neighbourhood $(x,y)$ of $s$ contains $a'\in(x,s)$, by the second condition of linear continuum, which are not in $B_{0}$, so $B_{0}$ is not open as well. ($\rightarrow\leftarrow$) <p align="Right">$\blacksquare$</p>

>[!theorem]+ Intermediate value theorem
> If $(X,\mathcal{T})$ is connected and $Y$ is a totally ordered set in order topology, then if $a,b\in X$ with $f(a)<r<f(b)\in Y$, then there is $c\in X$ such that $r=f(c)$.

>[!proof]-
> For if not, the image of $f$ will have a separation $(f[X]\cap(-\infty,r),f[X]\cap(r,\infty))$, and hence be disconnected, whereas the domain $X$ is connected, which is [[Connectedness#^858198|not possible]]. <div style="text-align: right;"> Q.E.D.  </div>

#### Path-connectedness

>[!definition]+ Path connectedness
> A *path* between $x,y\in X$ in a topological space $(X,\mathcal{T})$ is a continuous map $f:[0,1]\to X$ such that $f(0)=x$ and $f(1)=y$. The space is said to be *path connected* if there is a path between any two points in that space.

>[!proposition]+ Stronger condition
> If $(X,\mathcal{T})$ is path connected, then it is connected.

>[!proof]-
> We know that the real interval $[0,1]$ is connected. So it must be that any subspace $f[0,1]$ in $X$ is connected as well. But if there is a separation $(U,V)$ of $X$, we can choose $u,v\in X$ such that $u\in U$ and $v\in V$, and for a path $f$ from $u$ to $v$, the image $f[0,1]$ is separated by $f[0,1]\cap U$ and $f[0,1]\cap V$, which are non-empty, open in $f[0,1]$ and partition the image. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Image of path-connected space
> If $(X,\mathcal{T})$ is path connected, and $f:X\to Y$ is continuous, then $(f[X],\mathcal{T'})$ (in the subspace topology) is path connected.

>[!proof]-
> Given any $y_{1},y_{2}\in f[X]$, let $x_{1},x_{2}\in X$ such that $f(x_{1})=y_{1}$ and $f(x_{2})=y_{2}$. Then if $p:[0,1]\to X$ is a path from $x_{1}$ to $x_{2}$, then $f\circ p$ is a path from $y_{1}$ to $y_{2}$. <p align="Right">$\blacksquare$</p>

#### Components

>[!definition]+ Components
> Given a topological space $(X,\mathcal{T})$, we define an equivalence $(\sim)\subseteq X\times X$ given by $x\sim y$ if and only if there is some connected subspace $Y\subseteq X$ such that $x,y\in Y$. The elements of $X/{\sim}$ are called *components* of $X$.

>[!proof]-
> The only non-triviality is that $(\sim)$ is transitive. Suppose $x\sim y$ and $y\sim z$, so that $x,y\in U$ and $y,z\in V$, both connected, since $y\in U\cap V\ne\emptyset$, we have $U\cup V$ connected and $x,z\in U\cup V$. Hence $x\sim z$. <p align="Right">$\blacksquare$</p>

>[!proposition]+ Connected components
> Each component in $X/{\sim}$ is a connected subspace of $X$.

>[!proof]-
> **Proof 1.** (Contradiction) Suppose a component $K$ is not connected, and has a separation $(U,V)$. Now choose $x\in U$ and $y\in V$ and let $Y$ be the connected subspace of $X$ with $x,y\in Y$. Now it must be that $Y\subseteq K$, for otherwise if there is $z\in Y\setminus K$, then $Y$ is connected and $x,z\in Y$, so $x\sim z$ and $z\in K$. ($\rightarrow\leftarrow$)
> Since $Y$ is a connected subspace of $K$, it must be that $Y\subseteq U$ or $Y\subseteq V$, but $x\in Y\cap U$ and $y\in Y\cap V$. ($\rightarrow\leftarrow$) <p align="Right">$\blacksquare$</p>
> 
> **Proof 2.** (Direct) Since no partition set, hence a component, can be empty, choose $x_{0}\in K$, and let $Y_{x}$ be a connected set such that $x,x_{0}\in Y_{x}$. As argued before, it must be that $Y_{x}\subseteq K$ for all $x\in K$. Now we claim that $$  K= \bigcup_{x\in K}Y_{x}.  $$
> If $x\in K$, then clearly $x\in Y_{x}$, and therefore $x\in \bigcup_{x}Y_{x}$, therefore $K\subseteq \bigcup_{x}Y_{x}$, proving the claim. But clearly $x_{0}\in \bigcup_{x}Y_{x}$, and each $Y_{x}$ is connected, so the union $K$ is also connected. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Maximal connected subspaces
> Any connected subspace of a space is contained in exactly one of the components of the space.

>[!definition]+ Path-components
> We similarly define another equivalence $(\dot{\sim})\subseteq X\times X$ such that $x\,\dot{\sim}\,y$ if and only if there is a path from $x$ to $y$. Each element of $X/{\dot{\sim}}$ is called a *path-component* of $X$.

>[!proof]-
> We again prove transitivity only. If there is a path $f:[0,1]\to X$ from $x$ to $y$, and another path $g:[0,1]\to X$ from $y$ to $z$, define the new path $h:[0,1]\to X$ from $x$ to $z$ given by
> $$  h(t)=\begin{cases}
f(2t) & \text{if }t\in\left[ 0,\frac{1}{2} \right] \\
g(2t-1) & \text{if }t\in\left[ \frac{1}{2},1 \right]
\end{cases}  $$
> in particular, $h(0)=x$, $h\left( \frac{1}{2} \right)=y$, $h(1)=z$, and by [[Continuous maps#^c52a1c|pasting lemma]], $h$ is continuous, hence a path from $x$ to $z$. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Path connected path-components
> Each path-component of a space is path connected, and each path connected subspace is contained in exactly one path-component.

#### Local connectedness

>[!definition]+ Local (path) connectedness
> A space $(X,\mathcal{T})$ is said to be *locally (path) connected at $x$* if every neighbourhood $U$ of $x$ contains a (path) connected open subset $V$ containing $x$.
> If the space is locally (path) connected at all of its points then it is just called *locally (path) connected*.

>[!proposition]+ Criterion for local connectedness
> A space $(X,\mathcal{T})$ is locally (path) connected if and only if and only if every (path) component of any open set $U$ (as a subspace) is open in $X$.

>[!proof]-
> ($\quad\Longrightarrow\quad$) Consider any open $U$ in $X$ and any of its components $K$. Since $K$ is non-empty, choose $x\in K$. Since $X$ is (path) connected, there is some (path) connected open $V_{x}\subseteq U$ such that $x\in V_{x}$. Clearly, $V_{x}\subseteq K$, and therefore $$  K= \bigcup_{x\in K}V_{x}.  $$
> Since each $V_{x}$ is open, the arbitrary union $K$, which is any arbitrary (path) component of any open set $U$ in $X$, is also open in $X$.
> 
> ($\quad\Longleftarrow\quad$) If every (path) component of any open set $U$ is open, then for any point $x\in X$ and any neighbourhood $U$ of it, there is some (path) component $V$ of $U$ such that $x\in V$, since (path) components partition the set. Since $V$ is open in $X$, we have found a (path) connected open subset of $U$ containing $x$, making the space locally (path) connected. <p align="Right">$\blacksquare$</p>
 
>[!proposition]+ Relation between components and path components
> In a space $(X,\mathcal{T})$, each path-component of $X$ is contained in exactly one component.
> If the space is locally path connected then the path-components and the components are the same.

>[!proof]-
> First part is trivial since each path component is path connected, hence also connected.
> 
> If the space is path connected then each of the path-components are open in the space. Since we know that every path-component is contained in whatever component it intersects, we only need to show that any component intersects exactly one path-component, and hence is contained in it.
> For if not, say a component $K$ intersected each distinct path-components from a family $\{ U_{\alpha} \}$, and intersects only these path-components. Then in the subspace $K$, (choosing any arbitrary $\lambda\in\Lambda$,) consider the following pair $$\left( K\cap U_{\lambda},K\cap\left( \bigcup_{\alpha\ne\lambda}U_{\alpha} \right) \right).$$
>- since each $U_{\alpha}$ is open in $X$, both sets in the pair are open in $K$.
>- being distinct path-components, the sets in the pair are disjoint, and their union is exactly $K$ since $K\subseteq \bigcup_{\alpha}U_{\alpha}$. Therefore the pair forms a partition of $K$.
>- Since these intersections of $K$ with these components is non-empty, both sets in the pair are non-empty.
>
>Therefore this pair is a separation of $K$, which is connected, being a component. ($\rightarrow\leftarrow$) <p align="Right">$\blacksquare$</p>

