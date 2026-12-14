---
tags:
  - algebra
  - matrices
  - linear-algebra
---
>[!definition]+ Matrix of a map
>Given a [[Linear maps|linear map]] $T\in \mathcal{L}(V,W)$ and ordered bases $\mathcal{B}_{V}=\{ v_{1},\dots,v_{n} \}$ and $\mathcal{B}_{W}=\{ w_{1},\dots,w_{m} \}$ of $V$ and $W$ respectively, with $\mathrm{dim}(V)=\lvert \mathcal{B}_{V} \rvert=n$ and $\mathrm{dim}(W)=\lvert \mathcal{B}_{W} \rvert=m$ the *matrix of the map* $T$ is defined as $\mathcal{M}(T,\mathcal{B}_{V},\mathcal{B}_{W})_{m\times n}=(M_{i,j})$ where $$  T(v_{j})=M_{1,j}w_{1}+\dots M_{m,j}w_{m}=\sum_{i=1}^{m} M_{i,j}w_{i}  $$ The various notations $\mathcal{M}(T)_{m\times n},\mathcal{M}(T),T_{m\times n}$ all mean the same and are used in different contexts.

#### Equivalence of the matrix space and map space

>[!proposition]+ Sum of matrices of maps
> For $S,T\in \mathcal{L}(V,W)$, and with the same pair of bases, $\mathcal{M}(S)+\mathcal{M}(T)=\mathcal{M}(S+T)$.

>[!proof]-
> Suppose the matrices are given by $\mathcal{M}(S)= (A_{i,j})_{m\times n}$ and $\mathcal{M}(T)=(B_{i,j})_{m\times n}$. Then for any bases $\mathcal{B}_{V}=\{ v_{1},\dots,v_{n} \}$ and $\mathcal{B}_{W}=\{ w_{1},\dots,w_{m} \}$, we know that 
> $$  S(v_{j})=\sum_{i=1}^{m} A_{i,j}w_{i}\quad\text{and}\quad T(v_{j})=\sum_{i=1}^{m} B_{i,j}w_{i}  $$ 
> so we can say that $$  (S+T)(v_{j}) = S(v_{j})+T(v_{j})=\sum_{i=1}^{m} (A_{i,j}+B_{i,j})w_{i}  $$ 
> from which we conclude that $\mathcal{M}(S+T)=\mathcal{M}(S)+\mathcal{M}(T)$. <p align="Right">$\blacksquare$</p>


>[!proposition]+ Scaling of matrices of maps
> $$  \mathcal{M}(\lambda T)=\lambda\mathcal{M}(T).  $$

>[!proof]-
> Trivial since scalar multiplication distributes into sum, i.e. $$  \lambda\left( \sum_{i=1}^{m} A_{i,j}w_{i} \right)=\sum_{i=1}^{m} (\lambda A_{i,j})w_{i}.  $$ <p align="Right">$\blacksquare$</p>

>[!proposition]+ Product of matrices of maps
> Given $S\in \mathcal{L}(U,V)$ and $T\in \mathcal{L}(V,W)$, hence $(TS)\in \mathcal{L}(U,W)$, $$  \mathcal{M}(TS)=\mathcal{M}(T)\mathcal{M}(S).  $$
> Here we assume that each vector space carries the same ordered basis in all matrices it is involved with.

>[!proof]-
> Suppose the matrix is taken over the bases $$  \begin{align}
\mathcal{B}_{1} & := \{ u_{1},\dots ,u_{m} \}, \\
\mathcal{B}_{2} & := \{ v_{1},\dots ,v_{n} \}, \\
\mathcal{B}_{3} & := \{ w_{1},\dots ,w_{p} \}.
\end{align}  $$
> And that $$ Su_{k} = \sum_{j=1}^{n} A_{j,k}v_{j} \quad\text{and}\quad Tv_{j} = \sum_{i=1}^{m} B_{i,j}w_{i}. $$
> Therefore we see that $$  TSu_{k} = \sum_{j=1}^{n} A_{j,k}Tv_{j} = \sum_{j=1}^{n}\sum_{i=1}^{m} B_{i,j} A_{j,k}w_{i} = \sum_{i=1}^{m} \left( \sum_{j=1}^{n} B_{i,j}A_{j,k} \right) w_{i} = \sum_{i=1}^{m} (BA)_{i,k}w_{i}.   $$
> Therefore we see that $\mathcal{M}(TS)=\mathcal{M}(T)\mathcal{M}(S)$. <p align="Right">$\blacksquare$</p>

With all this algebra defined for maps and matrices alike, we are ready to state an isomorphism between two spaces.

>[!theorem]+ Matrix-map equivalence
> The spaces of linear maps and the spaces of matrices are isomorphic, i.e. $\mathcal{L}(V,W)\cong\mathbb{F}^{m,n}$ where $\mathrm{dim}(V)=n$ and $\mathrm{dim}(W)=m$.

^6e370c

>[!proof]-
> 

#### Linear transformation through matrix product

>[!definition]+ Matrix of vector
> Given the vector $v\in V$ with dimension $n$, the [[Matrix]] of $v$ with respect to the ordered basis $\mathcal{B}:=\{ v_{1},v_{2},\dots,v_{n} \}$ is defined as $$ \mathcal{M}(v)_{n\times 1} = \begin{pmatrix} a_{1}\\ a_{2}\\ \vdots \\ a_{n} \end{pmatrix}, $$
> where $v=a_{1}v_{1}+\dots+a_{n}v_{n}$.

In this definition we make the crucial choice of considering the vectors as columns specifically and not rows, and from here on there is always an asymmetry and difference between the "row-vectors" and "column-vectors".

>[!proposition]+ Columns carry basis vectors
> Given $T\in \mathcal{L}(V,W)$ and ordered bases $\mathcal{B}=\{ v_{1},\dots,v_{n} \}$ and $\mathcal{B'}=\{ w_{1},\dots,w_{n} \}$, for any $k\in \{ 1,\dots,n \}$, $$  \mathcal{M}(T)_{*,k} = \mathcal{M}(Tv_{k}).  $$

>[!proof]-

>[!proposition]+ Linear transformation
> Given $v\in V$ and $T\in \mathcal{L}(V,W)$, with all spaces finite dimensional, 
> $$  \mathcal{M}(Tv)=\mathcal{M}(T)\mathcal{M}(v).  $$

>[!proof]-

>[!proposition]+ Rank
> For $V,W$ finite dimensional and $T\in \mathcal{L}(V,W)$, the column space of $\mathcal{M}(T)$ and $T(V)$ (also denoted $\mathrm{range}\,T$) are isomorphic, i.e. $\mathrm{col}\big(\mathcal{M}(T)\big) \cong T(V)$. Therefore $$  \mathrm{colrank}\big(\mathcal{M}(T)\big) = \mathrm{dim}\,T(V).  $$

>[!proof]-

#### 

>[!proposition]+ Matrix of inverse map
> For invertible $T\in \mathcal{L}(V)$, with respect to the same ordered basis of $V$, the matrices $\mathcal{M}(T^{-1})$ and $\mathcal{M}(T)$ are inverses of each other. 

>[!proof]-


>[!proposition]+ Change of basis matrix
> For identity map $I_{V}\in \mathcal{L}(V)$ and two ordered bases $\mathcal{B},\mathcal{B'}$ of $V$, the matrix $\mathcal{M}(I_{V},\mathcal{B},\mathcal{B'})$ is invertible and $\mathcal{M}(I_{V},\mathcal{B'},\mathcal{B})$ is its inverse.

>[!proof]-

>[!theorem]+ Change of basis
> Given $T\in \mathcal{L}(V)$, and two ordered bases $\mathcal{B}$ and $\mathcal{B'}$, if $$A:=\mathcal{M}(T,\mathcal{B}),\quad B:=\mathcal{M}(T,\mathcal{B'}),\quad\text{and}\quad C:=\mathcal{M}(T,\mathcal{B},\mathcal{B'}),$$ then $A=C^{-1}BC$.

>[!proof]-

