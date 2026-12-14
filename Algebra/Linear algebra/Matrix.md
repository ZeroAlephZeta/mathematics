---
aliases:
  - Matrices
  - matrix
  - matrices
tags:
  - algebra
  - matrices
  - linear-algebra
---
>[!definition]+ Matrix
> Given $m,n\in \mathbb{N}$, an $m\times n$ *matrix* over a field $\mathbb{F}$ is defined as a "rectangular array of numbers", or a function $M:\mathbb{N}_{m}\times \mathbb{N}_{n}\to \mathbb{F}$, denoted $$ M_{m\times n}=  \begin{pmatrix}
M_{1,1} & M_{1,2} & \cdots  & M_{1,n} \\
M_{2,1} & M_{2,2} & \cdots  & M_{2,n} \\
\vdots  & \vdots  & \ddots & \vdots  \\
M_{m,1} & M_{m,2} & \cdots  & M_{m,n}
\end{pmatrix}.  $$ And here the *entries* are just $M_{i,j}=M(i,j)$. The matrix is also denoted as $(M_{i,j})$ in short when $m\times n$ is known.


#### Matrix algebra
>[!definition]+ Addition of matrices
> For matrices $A,B$ of the same size $m\times n$, $$ \underbrace{ \begin{pmatrix} a_{1,1} & \cdots  & a_{1,n}\\ \vdots  & \ddots  & \vdots \\ a_{m,1} & \cdots  & a_{m,n} \end{pmatrix} }_{ A } + \underbrace{ \begin{pmatrix} b_{1,1} & \cdots  & b_{1,n}\\ \vdots  & \ddots  & \vdots \\ b_{m,1} & \cdots  & b_{m,n} \end{pmatrix} }_{ B }=\underbrace{ \begin{pmatrix} a_{1,1}+b_{1,1} & \cdots  & a_{1,n}+b_{1,n}\\ \vdots  & \ddots  & \vdots \\ a_{m,1}+b_{m,1} & \cdots  & a_{m,n}+b_{m,n} \end{pmatrix} }_{ A+B }. $$ Or in short, $$  (a_{i,j})_{m\times n}+(b_{i,j})_{m\times n}= (a_{i,j}+b_{i,j})_{m\times n}. $$

>[!definition]+ Scalar multiplication 
> $$  \lambda(a_{i,j})_{m\times n}=(\lambda a_{i,j})_{m\times n}.  $$

All this buildup was for the space of matrices of the same size to be defined. In fact this space is just $\mathbb{F}^{\mathbb{N}_{m}\times \mathbb{N}_{n}}$ so we do not bother to show that it is indeed a vector space. This space is analogous, in fact [[Matrices of linear maps#^6e370c|isomorphic]], to the space of [[Linear maps#^d74cfe|linear maps]].

>[!definition]+ Space of matrices
> The set of all $m\times n$ matrices over $\mathbb{F}$ forms a vector space under matrix addition and scalar multiplication, and is denoted $\mathbb{F}^{m,n}$.

>[!proposition]+ Dimension of matrix space
> $$  \mathrm{dim}(\mathbb{F}^{m,n})=mn.  $$

>[!proof]-
> We define the basis matrices as $(E^{p,q})_{i,j}:=\delta_{i,p}\delta_{j,q}$ for all $(p,q)\in \mathbb{N}_{m}\times \mathbb{N}_{n}$ i.e. the matrix whose $(p,q)$-th entry is $1$ and all the other entries are $0$. It is easy to see that for any matrix $A_{m\times n}=(a_{i,j})_{m\times n}$, we can write 
> $$  A = \sum_{(i,j)\in \mathbb{N}_{m}\times \mathbb{N}_{n}}a_{i,j} E^{i,j}.   $$
> So $\{ E^{p,q} \}_{(p,q)}$ is a spanning set. To show that it is linearly independent is trivial, since any linear combination of these matrices gives a matrix whose entries are exactly those coefficients, which is the zero matrix if and only if all the coefficients are zero.
> Therefore we have found a linearly independent set of 


>[!definition]+ Multiplication of matrices
> Given $A_{m\times n}\in \mathbb{F}^{m,n}$ and $B_{n\times p}\in \mathbb{F}^{n,p}$, we define $(AB)_{m\times p}\in \mathbb{F}^{m,p}$ as $$  (AB)_{i,j}=\sum_{k=1}^{n} A_{i,k}B_{k,j}.  $$

>[!remark]- $AB\ne BA$
>Matrix multiplication, the famously non-commutative thing.

This is again analogous to the product of [[Linear maps#^a5a3e8|linear maps]].

#### Row and column view of matrices

>[!definition]+ Rows and columns
> Given $A_{m\times n}\in \mathbb{F}^{m,n}$ row and column vectors are defined as follows: $$  \begin{array}
\forall 1\le i\le m, & A_{i,*} & :=(A_{i,j})_{1\times n}\in & \mathbb{F}^{1,n} & \text{the row vector} \\
\forall 1\le j\le n, & A_{*,j} & :=(A_{i,j})_{m\times 1}\in & \mathbb{F}^{m,1} & \text{the column vector}
\end{array}  $$

>[!proposition]+ Matrix entry is row times column
> The $k,l$ entry of the product $AB$ is the product of the $k$-th row of $A$ and the $l$-th column of $B$.
> $$  (AB)_{k,l} = (A_{k,*})(B_{*,l}).  $$

>[!proof]-


>[!proposition]+ Matrix and row
> Given compatible matrices $A$ and $B$, $$  (AB)_{*,k}=AB_{*,k}.  $$

>[!proof]-


>[!proposition]+ Matrix and column
> Given compatible matrices $A$ and $B$, $$  (AB)_{k,*}=A_{k,*}B.  $$

>[!proof]-


>[!proposition]+ Linear combinations of column vectors
> Given $A_{m\times n}$ and  $\mathbf{b}_{n,1}=\begin{pmatrix}b_{1}\\b_{2}\\\vdots\\b_{n}\end{pmatrix}$,   $A\mathbf{b}=\sum_{i=1}^{n} b_{i}A_{*,i}$. 

>[!proof]-


>[!remark]- Multiplication and linear combination
>- A column of the product matrix is the linear combination of the columns of the **left** column with coefficients coming from the corresponding column of the *right* matrix.
>- A row of the product matrix is the linear combination of the rows of the **right** matrix with coefficients coming from the corresponding row of the *left* matrix.

>[!definition]+ Row and column spaces
> Given matrix $A_{m\times n}$ over $\mathbb{F}$, the *column-space* and *row-space* of $A$ are defined as $$  \mathrm{col}(A):=\mathrm{span}\{ A_{1,*},\dots ,A_{n,*} \},  $$
> and $$  \mathrm{row}(A):= \mathrm{span}\{ A_{*,1},\dots ,A_{*,m} \}.  $$

>[!definition]+ Row and column ranks
> Given $A_{m\times n}$ over $\mathbb{F}$, 
>- The *column rank* is $$  \mathrm{colrank}(A):=\mathrm{dim}\,\mathrm{span}\{ A_{1,*},A_{2,*},\dots ,A_{n,*} \} = \mathrm{dim}\,\mathrm{col}(A).  $$
>- The *row rank* is $$  \mathrm{rowrank}(A):=\mathrm{dim}\,\mathrm{span}\{ A_{*,1},A_{*,2},\dots ,A_{*,m} \} = \mathrm{dim}\,\mathrm{row}(A).  $$

>[!remark]- Upper bounds of the ranks
> Both row rank, and column rank of an $m\times n$ matrix are bounded above by $\min\{ m,n \}$.

>[!definition]+ Transpose
> The *transpose* of a matrix $A_{m\times n}$ "exchanges rows and columns", i.e. $$  (A^{\mathrm{T}})_{i,j}=A_{j,i}.  $$ And this defines $A_{n\times m}^{\mathrm{T}}$.

>[!theorem]+ Column-row factorisation
> Given $A_{m\times n}$ over $\mathbb{F}$ with $\mathrm{colrank}(A)=c>0$, there are $C_{m\times c}$ and $R_{c\times n}$ such that $A=CR$.

>[!proposition]+ Rank is unique
> For any matrix $A$, $$  \mathrm{colrank}(A)=\mathrm{rowrank}(A).  $$
> And we call this number the *rank* of $A$, or $\mathrm{rank}(A)$.

#### 

>[!definition]+ Identity matrix
> Given $n\in \mathbb{N}$, the *identity matrix of order* $n$ is defined as $$  I_{n}:= (\delta_{i,j})_{n\times n} = \begin{pmatrix}
1 & 0 & \cdots  & 0 \\ 0 & 1 & \cdots & 0  \\ \vdots & \vdots & \ddots  & \vdots \\ 0 & 0 & \cdots  & 1
\end{pmatrix}.  $$ 
> Here $\delta_{i,j}$ is just the Krönecker delta function. 
> The diagonal of this matrix is made of $1$'s and all other entries are $0$.

>[!definition]+ Invertible matrices
> A square matrix $A\in \mathbb{F}^{n,n}$ is said to be *invertible* if there is $B\in \mathbb{F}^{n,n}$ such that $AB=BA=I_{n}$. 

>[!proposition]+ Unique inverse
> The inverse of an invertible matrix is unique.

