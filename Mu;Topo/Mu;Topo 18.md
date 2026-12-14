---
aliases:
  - Section 18
  - Continuous Functions
---

### Problem 1

Prove that for functions $f:\mathbb{R}\to \mathbb{R}$, the $\varepsilon$-$\delta$ definition of continuity  implies the open set definition.

##### Solution

Given that $f$ is continuous at every $a\in \mathbb{R}$, for all $\varepsilon>0$ there is $\delta>0$ such that $\lvert x-a \rvert<\delta$ implies $\lvert f(x)-f(c) \rvert<\varepsilon$. Now consider any open $V\subseteq \mathbb{R}$, and any point $c\in f^{-1}(V)$ (assuming it is non-empty). Then since $V$ is open, there is some neighbourhood $f(c)$ contained in $V$, and therefore there is some $\varepsilon$-neighbourhood of $f(c)$, as $(f(c)-\varepsilon,f(c)+\varepsilon)$, is contained in $V$, and corresponding to it there is some $\delta>0$ such that $f(N_{\delta}(c))\subseteq N_{\varepsilon}(f(c))$, so that $N_{\delta}(c)\subseteq f^{-1}(V)$. Therefore for any point $c\in f^{-1}(V)$, we have found a neighbourhood of $c$ contained in $f^{-1}(V)$, which shows that $f^{-1}(V)$ is open and $f$ is also continuous by the open set definition.

---

### Problem 2

Suppose $f:X\to Y$ is continuous. If $x$ is a limit point of $A\subseteq X$, is it necessarily true that $f(x)$ is a limit point of $f(A)$. 

##### Solution

Consider any neighbourhood $V$ of $f(x)$. Since $f$ is continuous, $f^{-1}(V)$ is open and is a neighbourhood of $x$. Therefore since $x$ is a limit point of $A$, $f^{-1}(V)\cap A\ne \emptyset$. Therefore there is some $a\in A$ such that $f(a)\in V$, so that $f(a)\in f(A)$ as well, and therefore $V\cap f(A)$ is non-empty. This shows that every neighbourhood of $f(x)$ intersects $f(A)$ and $f(x)$ is a neighbourhood of $f(A)$.

---

### Problem 3

Given $i:X\to X$ is the identity function from spaces $(X,\mathcal{T'})$ to $(X,\mathcal{T})$.
1. Show that $i$ is continuous if and only if $\mathcal{T}'$ is finer than $\mathcal{T}$.
2. Show that $i$ is a homeomorphism if and only if $\mathcal{T}=\mathcal{T'}$.

##### Solution

Notice that since $i$ is the identity function, for any $A\subseteq X$, $i^{-1}(A)=A$. 
1. If $i$ is continuous, then for any open set $U\in \mathcal{T}$ we have $i^{-1}(U)=U\in \mathcal{T}'$, therefore $\mathcal{T}\subseteq \mathcal{T}'$ and the fineness follows. Conversely, if $\mathcal{T}\subseteq \mathcal{T}'$, then we necessarily see that $U\in \mathcal{T}$, we see $U=i^{-1}(U)\in \mathcal{T'}$, hence $i$ is continuous.
2. If $i$ is an homeomorphism, since it is its own inverse, we see that $i$ from $(X,\mathcal{T})$ to $(X,\mathcal{T'})$ is also continuous, so now $\mathcal{T}'\subseteq \mathcal{T}$ as well as $\mathcal{T}\subseteq \mathcal{T'}$. Hence we see that $\mathcal{T}=\mathcal{T'}$. The converse it trivial after these.

---

### Problem 4

Given $x_{0}\in X$ and $y_{0}\in Y$, show that the maps $f:X\to X\times Y$ and $g:Y\to X\times Y$ given by $$  f(x)=(x,y_{0}) \quad\text{and}\quad f(y)=(x_{0},y)  $$
are [[Continuous maps#^624294|embeddings]].

##### Solution

Given the maps we have images $$  f(X)=X\times \{ y_{0} \} \quad\text{and}\quad g(Y)=\{ x_{0} \}\times Y. $$
Without loss of generality we only show that $f$ is an embedding since the other way is done with complete similarity. The only non-empty open set of $\{ y_{0} \}$ being itself, we see that all the open sets of $f(X)$ are of the form $U\times \{ y_{0} \}$, where $U\in \mathcal{T}$. And clearly $f$ is bijective, say with inverse $\tilde{f}$.
Then for any $U\times \{ y_{0} \}$ open in $f(X)$, we have $f^{-1}(U\times \{ y_{0} \})=U$ open in $X$, and for any $U$ open in $X$, we have $\tilde{f}^{-1}(U)=U\times \{ y_{0} \}$ open in $f(X)$. Therefore $f:X\to Y$ is an embedding. 
Similarly one can show that $g$ is also an embedding.

---

### Problem 5

Show that the subspaces $(a,b)$ and $[a,b]$ are homeomorphic with $(0,1)$ and $[0,1]$ respectively.

##### Solution

Too easy but too much work. meh

---

### Problem 6

Find a function $f:\mathbb{R}\to \mathbb{R}$ continuous at precisely one point.

##### Solution

Consider the function $f:\mathbb{R}\to \mathbb{R}$ given by 
$$  f(x)=\begin{cases}
x & \text{if }x\in \mathbb{Q}\\ 0 & \text{if }x\not\in \mathbb{Q}
\end{cases}  $$
Suppose $x\ne 0$. Depending on if $x$ is rational or not, we consider two cases.
**Case 1.** If $x\in \mathbb{Q}$, then $f(x)=x\ne 0$, and we choose a neighbourhood $V$ of $f(x)$ such that $0\not\in V$. This is possible since the reals with the standard topology on it satisfies the [[Seperation axioms#^df0a1b|T1 axiom]]. Now since any neighbourhood $U$ of $x$ contains irrational points as well, we can say that $0\in f(U)$ but $0\not\in V$, and therefore $f(U)\not\subseteq V$. Therefore we see that there are neighbourhoods of $f(x)$ such that no neighbourhood of $x$ has its image contained in $V$. So $f$ is not continuous at $x$.
**Case 2.** If $x\not\in \mathbb{Q}$, then $f(x)=0$, and we choose a neighbourhood $(-\varepsilon,\varepsilon)$ of $f(x)$ such that $\varepsilon<\lvert x \rvert$. Then since in any neighbourhood $U$ of $x$ there is some rational $y\not\in(-\varepsilon,\varepsilon)$, we conclude that $y=f(y)\in f(U)$ but $y=f(y)\not\in(-\varepsilon,\varepsilon)$, and therefore $f(U)\not\subseteq(-\varepsilon,\varepsilon)$ and $f$ is not continuous at $x$. Therefore for any $x\ne 0$, $f$ is not continuous at $x$.

Now consider any neighbourhood $V$ of $0$, and $\varepsilon>0$ such that $(-\varepsilon,\varepsilon)\subseteq V$. Then since we have $f(-\varepsilon,\varepsilon)\subseteq(-\varepsilon,\varepsilon)$, we see that for any neighbourhood of $f(0)$ there is a neighbourhood of $0$ whose image is contained in the neighbourhood of $f(0)$.

---

### Problem 7

1. Suppose that $f:\mathbb{R}\to \mathbb{R}$ is continuous from the right, i.e. $$  \lim_{ x \to a^+ } f(x)=f(a)  $$ for all $a\in \mathbb{R}$. Show that $f:\mathbb{R}_{l}\to \mathbb{R}$ is continuous.
2. Can you conjecture what functions $f:\mathbb{R}\to \mathbb{R}$ are continuous when considered as $f:\mathbb{R}\to \mathbb{R}_{l}$? As $f:\mathbb{R}_{l}\to \mathbb{R}_{l}$?

##### Solution

1. Given that for all $a\in \mathbb{R}$ and $\varepsilon>0$, there is $\delta>0$ such that $f(x)\in (f(a)-\varepsilon,f(a)+\varepsilon)$ for all $x\in[a,a+\delta)$, we conclude that for any neighbourhood $V$ of $f(a)$, the neighbourhood $[a,a+\delta)$ of $a$ in $\mathbb{R}_{l}$ such that $f[a,a+\delta)\subseteq V$, and therefore $f:\mathbb{R}_{l}\to \mathbb{R}$ is continuous.
2. #d 

---

### Problem 8

Given topological spaces $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$, where $Y$ is an ordered set and $\mathcal{T}_{Y}$ is the order topology on $Y$, let $f,g:X\to Y$ be continuous. 
1. Show that the set $\{ x\in X: f(x)\ge g(x) \}$ is closed in $X$.
2. Show that $h:X\to Y$ given by $h(x)=\min\{ f(x),g(x) \}$ is continuous.

##### Solution

1. We consider these functions as projections of a function $\varphi:X\to Y^{2}$, where $\pi_{1}\circ \varphi=f$ and $\pi_{2}\circ\varphi=g$. Then notice that the set $$  L:=\{ \mathbf{y}\in Y^{2}\,|\, \pi_{1}(\mathbf{y})\le\pi_{2}(\mathbf{y}) \}  $$
is a closed set. And finally, $$  \{ x\in X:f(x)\le g(x) \} = \varphi ^{-1}(L),  $$
and [[Continuous maps#^ec3664|therefore]] is closed.
2. We form two separate sets as $$  \begin{align}
A & :=\{ x\in X: f(x)\le g(x) \} \\ B & := \{ x\in X:g(x)\le f(x) \} 
\end{align}  $$
and by the previous part both are closed. And notice that for all $x\in A\cap B$, $f(x)=g(x)$, and that $$  h(x)=\begin{cases}
f(x) & \text{if }x\in A \\ g(x) & \text{if }x\in B
\end{cases}  $$
Therefore by [[Continuous maps#^c52a1c|pasting lemma]] $h$ is continuous.

---

### Problem 9

Let $\{ A_{\alpha} \}$ be a collection of subsets of $X$ such that $\bigcup_{\alpha}A_{\alpha}=X$, and let $f:X\to Y$ such that for each $\alpha\in\Lambda$, $f|_{A_{\alpha}}$ is continuous.
1. If the collection $\{ A_{\alpha} \}$ is finite and each $A_{\alpha}$ is closed then show that $f$ is continuous.
2. Find an example where the collection is countable and each $A_{\alpha}$ is closed but $f$ is not continuous.
3. A collection $\{ A_{\alpha} \}$ of subsets of $X$ in a topological space is said to be *locally finite* if for every $x\in X$ there is a neighbourhood $U$ intersecting only finitely many subsets $A_{\alpha}$. Show that if this collection is locally finite and each set $A_{\alpha}$ is closed then $f$ is continuous.

##### Solution

One result would be commonly used; that for any function $g:M\to N$ with $P\subseteq M$, $Q\subseteq N$, $$  f^{-1}[Q]\cap P = f|_{P}^{-1}[Q].  $$
1. For $F$ open in $Y$, and finite $\Lambda$, we see that $$  f^{-1}[F] = \bigcup_{\alpha\in\Lambda} A_{\alpha}\cap f^{-1}[F] = \bigcup_{\alpha\in\Lambda}(f|_{A_{\alpha}})^{-1}[F].  $$
	Each $f|_{A_{\alpha}}$ being continuous, all $(f|_{A_{\alpha}})^{-1}[F]$ are closed in $X$ and therefore so is the finite union union and $f^{-1}[F]$. Therefore $f$ is continuous.
2. An example with a countable collection of closed sets and a discontinuous function would be $$  f:[0,1]\to \{ 0,1 \}\quad\text{with}\quad f(x)=\begin{cases}
0 & \text{if }x=0 \\ 1 & \text{otherwise}
\end{cases}  $$
And let the collection be $\{ A_{n}:n\in \mathbb{W} \}$, where $A_{0}=\{ 0 \}$ and $A_{n}=[2^{-n},2^{-n+1}]$. Then clearly $\bigcup_{n}A_{n}=[0,1]$ and each $f|_{A_{n}}$ is continuous, since for $n=0$ it is on a singleton, and otherwise it is constant. But very clearly $f$ is not continuous, namely at $0$.
3. Given locally finite $\{ A_{\alpha} \}$, and $F$ closed in $Y$, we again see the expression $$  f^{-1}[F]=\bigcup_{\alpha\in\Lambda}(f|_{A_{\alpha}})^{-1}[F]  $$
where each preimage is closed in $X$, but the arbitrary union of these closed sets might not be closed. To show that this is indeed closed first notice that for all $\alpha\in\Lambda$, $(f|_{A_{\alpha}})^{-1}[F]\subseteq A_{\alpha}$. Therefore the collection $\{ (f|_{A_{\alpha}})^{-1}[F]:\alpha\in\Lambda \}$ is locally finite as well. To show that the union is closed, we need to show that the corresponding complement intersection is open and that each point in it has a neighbourhood contained in the intersection. 
Now, assuming that the union is not $X$, hence closed, consider any point $x\in \bigcap_{\alpha}(X\setminus f|_{A_{\alpha}}^{-1}[F])\subseteq X$. There is a neighbourhood $U$ open in $X$ that intersects only finitely many $A_{\alpha}$ hence only finitely many $f|_{A_{\alpha}}^{-1}[F]$, and hence is contained in all but finitely many $X\setminus f|_{A_{\alpha}}^{-1}[F]$. Let the indices be of these finitely many preimages be $\kappa \subseteq\Lambda$ and consider the neighbourhood 
$$  U\cap \bigcap_{\alpha\in\Lambda}(X\setminus f|_{A_{\alpha}}^{-1}[F]) = \left[ \bigcap_{\alpha\in\Lambda \setminus \kappa}(U\setminus  f|_{A_{\alpha}}^{-1}[F]) \right] \cap  \left[ \bigcap_{\alpha\in\kappa} (U\setminus f|_{A_{\alpha}}^{-1}[F])  \right] = U\cap  \bigcap_{\alpha\in \kappa}(U\setminus f|_{A_{\alpha}}^{-1}[F]) \subseteq U. $$
Since this last intersection of the open sets is finite is finite, it is also open and therefore this neighbourhood contains $x$ and is contained in the complement of $\bigcup_{\alpha}f|_{A_{\alpha}}^{-1}[F]$, which is therefore closed.

---

### Problem 10

Given $f:A\to B$ and $g:C\to D$ continuous. Then $f\times g:A\times C\to B\times D$ given by $(f\times g)(a,c)=(f(a),g(c))$ is continuous.

##### Solution

Given the product topology on both spaces, for any basis element $U\times V$ of $B\times D$ where $U,V$ are open in $B,D$ respectively, we show that $(f\times g)^{-1}[U\times V]$ is open in $A\times C$. Now notice that $$\begin{align}
(f\times g)^{-1}[U\times V] & =\{ (a,c)\in A\times C\quad|\quad (f\times g)(a,c)\in U\times V \} \\ &  = \{ (a,c)\in A\times C\quad|\quad f(a)\in U\text{ and }g(c)\in V\} = f^{-1}[U]\times g^{-1}[V].
\end{align} $$
And both $f^{-1}[U], g^{-1}[V]$ are open in $A$ and $C$ respectively, and so is the product. Therefore $f\times g$ is continuous.

---

### Problem 11

A function $F:X\times Y\to Z$ is said to be *continuous in each variable* if for all $x\in X$ and $y\in Y$ the respective maps $g_{y}:X\to Z$ and $h_{x}:Y\to Z$ given by $$  g_{y}:x\mapsto F(x,y) \quad\text{and}\quad h_{x}:y\mapsto F(x,y)  $$
are continuous. Show that if $F$ is continuous then it is continuous in each variable.

##### Solution

[[Continuous maps#^ec3664|We know]] that for any neighbourhood $W$ of $z=F(x,y)\in Z$, since there is some basis element $U\times V$ in $X\times Y$ containing $(x,y)$ whose image is contained in $W$, i.e. $F[U\times V]\subseteq W$. Now for any $y\in Y$, and $g_{y}:X\to Z$, and any neighbourhood $W$ of $F(x_{0},y)$, the $F[U\times V]\subseteq W$ with $x_{0}\in U$ and $y\in V$. Then $g_{y}[U]\subseteq W$, with $U$ open in $X$. Therefore $g_{y}$ is continuous. And similarly we can show that $h_{x}$ is continuous as well.

---

### Problem 12

Let $F:\mathbb{R}\times \mathbb{R}\to \mathbb{R}$ be defined by the equation $$  F(x,y)= \begin{cases}
\quad\,\,\,0 & \text{if }(x,y)=(0,0) \\
\dfrac{xy}{x^{2}+y^{2}} & \text{otherwise}
\end{cases}  $$
1. Show that $F$ is continuous in each variable.
2. Compute the function $g:\mathbb{R}\to \mathbb{R}$ given by $g(x)=F(x,x)$.
3. Show that $F$ is not continuous.

##### Solution

1. Notice that if $x=0$ then $h_{x}:y\mapsto 0$ is continuous, and similarly is $g_{y}$ if $y=0$. Otherwise, $h_{x}:y\mapsto \frac{xy}{x^{2}+y^{2}}$ is continuous and so is $g_{y}$. So the function $F$ is continuous in each variable.
2. Putting $x=y$ in $F$ we see that $$  g(x)=\begin{cases}
0 & \text{if }x=0 \\ \frac{1}{2} & \text{otherwise}
\end{cases}  $$

---

### Problem 11

Given $A\subseteq X$ subspace of $(X,\mathcal{T}_{X})$, and Hausdorff $(Y,\mathcal{T}_{Y})$, and $f:A\to Y$ continuous. Show that if $f$ can be extended to continuous $g:\overline{A}\to Y$, then $g$ is unique for $f$.

##### Solution

Suppose there are two distinct continuous extensions of $f$, namely $g$ and $h$ such that $g,h:\overline{A}\to Y$ are continuous and $g|_{A}=h|_{A}=f$ and $g\ne h$, which means that there is some $x\in \overline{A}\setminus A$ such that $g(x)\ne h(x)$. Therefore since $Y$ is Hausdorff, there are disjoint neighbourhoods of $g(x)$ and $h(x)$ in $Y$, say $V_{1}\ni g(x)$ and $V_{2}\ni h(x)$. And $g^{-1}[V_{1}],h^{-1}[V_{2}]$ are open in $\overline{A}$, and they are not disjoint since both contain $x$. Therefore there is a non-empty $U$ in the intersection of both preimages open in $\overline{A}$, and let $\emptyset\ne U':=A^{\circ}\cap U$ be open, since any neighbourhood of $x\in \overline{A}$ intersects the interior $A^{\circ}$. But clearly then $f[U]\subseteq V_{1}$  and $f[U]\subseteq V_{2}$, which is impossible. ($\rightarrow\leftarrow$)

