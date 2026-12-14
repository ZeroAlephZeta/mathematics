---
aliases:
  - Section 17
  - Closed Sets and Limit Points
---

### Problem 1
Let $\mathcal{C}$ be a collection of subsets of $X$. Suppose that $\emptyset$ and $X$ are in $\mathcal{C}$, and that finite unions and arbitrary intersections of elements of $\mathcal{C}$ are in $\mathcal{C}$. Show that the collection $$  \mathcal{T}:=\{ X\setminus C\ |\ C\in \mathcal{C} \}  $$
is a topology on $X$.
##### Solution

We see that $\emptyset,X\in \mathcal{T}$, and that for any collection $\mathcal{G}\subseteq \mathcal{T}$, and the corresponding arbitrary collection $\mathcal{F}:=\{ X\setminus G\,|\,G\in \mathcal{G} \}\subseteq \mathcal{C}$, $$  \bigcup \mathcal{G}= \bigcup_{G\in \mathcal{G}}G = \bigcup_{F\in \mathcal{F}}X\setminus F = X\setminus \left( \bigcap_{F\in \mathcal{F}}F \right) . $$
Since the latter intersection is in $\mathcal{C}$, the former union is in $\mathcal{T}$.
Similarly, since any finite union in $\mathcal{C}$ is also in $\mathcal{C}$, the corresponding finite intersection in $\mathcal{T}$ is also in $\mathcal{T}$.

---

### Problem 2

Show that if $A$ is closed in $Y$ and $Y$ is closed in $X$ then $A$ is closed in $X$.
##### Solution
If $A$ is closed in the [[Subspace topology#^7ef335|subspace topology]] of $Y$ then there is some $F$ closed in $X$ such that $A=Y\cap F$. Since it is given that $Y$ is also closed in $X$, we conclude that the intersection $A$ is also closed in $X$.

---

### Problem 3

Show that if $A$ is closed in $X$ and $B$ is closed in $Y$ then $A\times B$ is closed in $X\times Y$.

##### Solution

The goal is to show that $(X\times Y)\setminus(A\times B)$ is open in $X\times Y$ given that $X\setminus A$ and $Y\setminus B$ are both open in $X\times Y$. 
Firstly we notice that the complement of the cartesian product is $$  (X\times Y)\setminus (A\times B)=\{ (x,y)\ |\ x\in A\land y\in B \}^\mathrm{c} = \{ (x,y)\ |\ x\not\in A\lor y\not\in B \}= A^\mathrm{c}\times Y\cup X\times B^\mathrm{c}. $$
Since $A^\mathrm{c}$ and $B^\mathrm{c}$ are open in $X$ and $Y$, $(A^\mathrm{c}\times Y)$ and $(X\times B^\mathrm{c})$ are both open in $X\times Y$, and so is their union. Therefore $(A\times B)^\mathrm{c}$ is also open in $X\times Y$, making $(A\times B)$ closed.

---

### Problem 4

Show that if $U$ is open and $A$ is closed in $X$, then $(U\setminus A)$ is open and $(A\setminus U)$ is closed in $X$.

##### Solution

Clearly, $U^\mathrm{c}$ is closed and $A^\mathrm{c}$ is open in $X$, then $$  U\setminus A= U\cap  A^\mathrm{c} \quad \text{open, and}  $$
$$  A\setminus U= A\cap U^\mathrm{c} \quad \text{closed.}  $$

---

### Problem 5

Given order topology on $X$, show that $\overline{(a,b)}\subseteq[a,b]$. Under what condition does equality hold?

##### Solution

To show that suppose that $x\in \overline{(a,b)}$, then for any neighbourhood $U$ of $x$, $U$ intersects $(a,b)$. We claim that it is impossible to have $x<a$ or $x>b$, since in these cases the neighbourhoods $(-\infty,a)$ or $(b,\infty)$ of $x$ do not intersect $(a,b)$. Therefore necessarily $a\le x\le b$, i.e. $x\in [a,b]$.
For equality to hold in this, $a$ and $b$ also have to be limit points of $(a,b)$, so any neighbourhood of both $a$ and $b$ must contain points greater than $a$ and less than $b$. Therefore we see that $a$ cannot have an immediate predecessor and $b$ cannot have an immediate successor.

---

### Problem 6

Given $A,B,A_{\alpha}\subseteq X$, show that
1. If $A\subseteq B$ then $\overline{A}\subseteq  \overline{B}$.
2. $\overline{A\cup B}=\overline{A}\cup \overline{B}$.
3. $\overline{\bigcup_{\alpha}A_{\alpha}}\supseteq \bigcup_{\alpha}\overline{A_{\alpha}}$; give an example where the equality fails. 

##### Solution

1. We first assume that $A\subseteq B$. Now if $x\in \overline{A}$ then for any neighbourhood $U\in \mathcal{T}$ of $x$, $U\cap A\ne \emptyset$, then $U\cap A\subseteq U\cap B\ne \emptyset$, and therefore $x\in \overline{B}$. This shows that $\overline{A} \subseteq  \overline{B}$.
2. We show a bi-directional inclusion. 
	If $x\in \overline{A\cup B}$, then for any neighbourhood $U$ of $x$, $U\cap(A\cup B)\ne\emptyset\Longrightarrow(U\cap A)\cup(U\cap B)\ne\emptyset$ $$  \Longrightarrow U\cap A\ne\emptyset \quad\text{or}\quad U\cap B\ne\emptyset .  $$ This means $x\in \overline{A}$ or $x\in \overline{B}$, hence $\overline{A\cup B}\subseteq  \overline{A}\cup \overline{B}$.
	Conversely, if $x\in \overline{A}\cup \overline{B}$, then for any neighbourhood $U$ of $x$, we have $U\cap A\ne\emptyset$ or $U\cap B\ne\emptyset$, which implies that $(U\cap A)\cup(U\cap B)=U\cap(A\cup B)\ne\emptyset$, so $x\in \overline{A\cup B}$. Therefore $\overline{A}\cup \overline{B}\subseteq  \overline{A\cup B}$.
	With this we have shown the equality.

3. Suppose $x\in \bigcup_{\alpha}\overline{A_{\alpha}}$, then there is some $\lambda$ such that $x\in \overline{A_{\lambda}}$. This means for any neighbourhood $U\in \mathcal{T}$ of $x$, $A_{\lambda}\cap U\ne \emptyset$, which means $U\cap\bigcup_{\alpha}A_{\alpha}\ne \emptyset$, and therefore $x\in \overline{\bigcup_{\alpha}A_{\alpha}}$, and $\bigcup_{\alpha}\overline{A_{\alpha}}\subseteq  \overline{\bigcup_{\alpha}A_{\alpha}}$. 
	A better proof (due to Aritra) is to notice that $\overline{\bigcup_{\alpha}A_{\alpha}}$ is closed and contains every $A_{\alpha}$, and so contains every $\overline{A_{\alpha}}$ and therefore $\overline{\bigcup_{\alpha}A_{\alpha}}\supseteq \bigcup_{\alpha}\overline{A_{\alpha}}$.
	One counterexample to a general equality would be for the collection defined by $A_{n}:=(2^{-n},2^{-n+1})$. Here $0$ is a limit point of the union of the sets, but is not a limit point of any of the sets themselves.

---

### Problem 7

Criticise the following "proof" that $\overline{\bigcup_{\alpha}A_{\alpha}}\subseteq \bigcup_{\alpha}\overline{A_{\alpha}}$: if $\{ A_{\alpha} \}$ is a collection of sets in $X$, and if $x\in \overline{\bigcup_{\alpha}A_{\alpha}}$, then every neighbourhood of $x$ intersects $\bigcup_{\alpha}A_{\alpha}$. Thus $U$ must intersect some $A_{\alpha}$, so $x$ must belong to some $\overline{A_{\alpha}}$.

##### Solution

The error lies in the forest of words and can be revealed by formalising the proof in set theoretic terms. 
$$  \begin{align}
x\in \overline{\bigcup_{\alpha}A_{\alpha}}  & \iff \left(  x\in U\in \mathcal{T}\Rightarrow \emptyset \ne U\cap \bigcup_{\alpha}A_{\alpha}=\bigcup_{\alpha}(U\cap A_{\alpha})  \right) \\
 & \iff  \forall U\ni x,\,\exists \lambda:\,U\cap A_{\lambda}\ne \emptyset   \\
 & \boxed{\Longrightarrow }\quad \exists \lambda: \Bigg( x\in U\in \mathcal{T}\Rightarrow  U\cap A_{\lambda}\ne \emptyset \Bigg)\\
 & \iff \exists \lambda: x\in \overline{A_{\lambda}} \iff x\in \bigcup_{\alpha}\overline{A_{\alpha}}.
\end{align}   $$
The issue is with the boxed implication. That implication runs the opposite way just right but does not hold in general in the way used here. So $$  \forall P,\exists Q:R \not\Rightarrow \exists Q: \forall P, R.  $$
Sometimes losing the forest in necessary to make sure the trees are real.

---

### Problem 8

Let $A,B,A_{\alpha}\subseteq X$, determine which equalities, or at least which inclusions, hold: 
1. $\overline{A\cap B}=\overline{A}\cap \overline{B}$.
2. $\overline{\bigcap_{\alpha}A_{\alpha}}\subseteq \bigcap_{\alpha}\overline{A_{\alpha}}$.
3. $\overline{A\setminus B}=\overline{A}\setminus  \overline{B}$.

##### Solution

1. Since $\overline{A}\cap \overline{B}$ is closed and contains both $A$ and $B$ and therefore $A\cap B$, we conclude that $\overline{A\cap B}\subseteq  \overline{A}\cap \overline{B}$. For a counterexample to general equality, take $A:=(-1,0)$ and $B:=(0,1)$.
2. Since $\bigcap_{\alpha} \overline{A_{\alpha}}$ is closed and contains every $A_{\alpha}$, hence contains $\bigcap_{\alpha}A_{\alpha}$, we conclude that $\overline{\bigcap_{\alpha}A_{\alpha}}\subseteq \bigcup_{\alpha}\overline{A_{\alpha}}$. Again by the previous counterexample, we do not have general equality.
3. If $x\in \overline{A}\setminus  \overline{B}$, then for any neighbourhood $U$ of $x$, there is $a\in A\cap U$. And clearly $x\not\in B$. Therefore every neighbourhood of $x$ contains points in both $A$ and $B^\mathrm{c}$, hence intersects $A\setminus B$. Therefore $\overline{A}\setminus  \overline{B}\subseteq  \overline{A\setminus B}$.

---

### Problem 9

Let $A\subseteq X$ and $B\subseteq Y$. Show that in the product topology $$  \overline{A\times B}=\overline{A}\times  \overline{B}.  $$

##### Solution

($\Longrightarrow$) Given that $x\in \overline{A\times B}$ and every neighbourhood $\mathcal{O}\in \mathcal{T}_{X\times Y}$ of $x$ intersects $A\times B$, consider any two neighbourhoods $U$ and $V$ of $\pi_{1}(x)$ and $\pi_{2}(x)$ respectively. Then since $U\times V$ being a neighbourhood of $x$, intersects $A\times B$, i.e. $$  \emptyset \ne (U\times V)\cap (A\times B)=(U\cap A)\times (V\cap B),  $$
we see that necessarily both $U\cap A$ and $V\cap B$ are non-empty. Therefore $\pi_{1}(x)\in \overline{A}$ and $\pi_{2}(x)\in \overline{B}$, hence $x\in \overline{A}\times  \overline{B}$.
($\Longleftarrow$) Given that $x\in \overline{A}\times  \overline{B}$ and every neighbourhood of $\pi_{1}(x)$ and $\pi_{2}(x)$ intersect $A$ and $B$ respectively, we consider any neighbourhood $\mathcal{O}\in \mathcal{T}_{X\times Y}$ contains some basis element $\mathcal{B}=U\times V$ such that $U$ and $V$ are neighbourhoods of $\pi_{1}(x)$ and $\pi_{2}(x)$ respectively. This means $\mathcal{B}$ intersects $A\times B$, and so does $\mathcal{O}$, and therefore $x\in \overline{A\times B}$.

Therefore we have shown that $\overline{A\times B}=\overline{A}\times  \overline{B}$.

---

### Problem 10

Show that every order topology is Hausdorff.

##### Solution

In order topology $(X,\mathcal{T})$, if $x<y$ (without loss of generality) then $x\in(-\infty,y)\in \mathcal{T}$ and $y\in(x,\infty)\in \mathcal{T}$ and both sets are disjoint. 

---

### Problem 11

Show that the product of two Hausdorff spaces is Hausdorff.

##### Solution

Given $(X,\mathcal{T}_{X})$ and $(Y,\mathcal{T}_{Y})$ Hausdorff, consider $\mathbf{x}\ne \mathbf{y}\in X\times Y$. Then $\pi_{1}(\mathbf{x})\ne\pi_{1}(\mathbf{y})$ or $\pi_{2}(\mathbf{x})\ne\pi_{2}(\mathbf{y})$, which means there are sets $U_{1},U_{2}\in \mathcal{T}_{X}$ and $V_{1},V_{2}\in \mathcal{T}_{Y}$ such that $\pi_{1}(\mathbf{x})\in U_{1}$, $\pi_{1}(\mathbf{y})\in U_{2}$, $\pi_{2}(\mathbf{x})\in V_{1}$, and $\pi_{2}(\mathbf{y})\in V_{2}$, and $$  U_{1}\cap U_{2}= \emptyset \quad\text{or}\quad V_{1}\cap V_{2}= \emptyset .  $$
Therefore $\mathbf{x}\in U_{1}\times V_{1}$ and $\mathbf{y}\in U_{2}\times V_{2}$, and $$  (U_{1}\times V_{1})\cap (U_{2}\times V_{2})=(U_{1}\cap U_{2})\times (V_{1}\cap V_{2})=\emptyset .  $$
This means $(X\times Y,\mathcal{T}_{X\times Y})$ is Hausdorff.

---

### Problem 12

Show that any subspace of a Hausdorff space is Hausdorff.

##### Solution

Suppose $(X,\mathcal{T})$ is Hausdorff, and $(Y,\mathcal{T}_{Y})$ is a subspace. For $y_{1}\ne y_{2}\in Y\subseteq X$, there is are $U_{1}\ni y_{1}$ and $U_{2}\ni y_{2}$ such that $U_{1}\cap U_{2}=\emptyset$, therefore necessarily $$  \begin{align}
y_{1}\in V_{1} & :=U_{1}\cap Y, \\ y_{2}\in V_{2} & := U_{2}\cap Y, \\ \text{and }V_{1}\cap V_{2} & = \emptyset,
\end{align}  $$
and therefore the subspace is Hausdorff as well.

---

### Problem 13

Show that $(X,\mathcal{T})$ is Hausdorff if and only if the diagonal $\Delta:=\{ (x,x)\,|\,x\in X \}$ is Hausdorff, i.e. $(\Delta,\mathcal{T}_{\Delta})$ as a subspace of $(X\times X,\mathcal{T}_{X\times X})$. 

##### Solution

Notice that since all subsets of the diagonal $\Delta$ are of the form $A\times A$, all the open sets are necessarily of the form $U\times U$ where $U$ is open in $X$. Therefore if there are $U_{1}\times U_{1}\ni(x,x)$ and $(U_{2}\times U_{2})\ni(y,y)$ such that $$  (U_{1}\times U_{1})\cap (U_{2}\times U_{2})=\emptyset, $$
then necessarily $x\in U_{1}$ and $y\in U_{2}$ and $U_{1}\cap U_{2}=\emptyset$, and therefore $(X,\mathcal{T})$ is also Hausdorff.

---

### Problem 14

In the finite complement topology of $\mathbb{R}$, to what point(s) does the sequence $\left( \frac{1}{n} \right)$ converge?

##### Solution

The claim is that it converges to every point in $\mathbb{R}$. For any $x\in \mathbb{R}$, any neighbourhood $U$ of $x$ does not contain at most finitely many terms of the sequence, and therefore contains a tail of the sequence. So the sequence converges to $x$. 
Note that we did not use anything regarding the specific sequence. Any sequence, therefore, convergent or not, converges to every real point in the finite complement topology. 

---

### Problem 15

Show that the $\mathbf{T_{1}}$ axiom is equivalent to the condition that for each pair of points in $X$, each has a neighbourhood not containing the other. 

##### Solution

^b066a4

($\Longrightarrow$) Suppose $(X,\mathcal{T})$ satisfies the $\mathbf{T_{1}}$ axiom. Then for distinct points $x,y\in X$, $\{ x \}^\mathrm{c}$ is a neighbourhood of $y$ not containing $x$ and $\{ y \}^\mathrm{c}$ is a neighbourhood of $x$ not containing $y$.
($\Longleftarrow$) Suppose for any pair of points in $(X,\mathcal{T})$, there is a neighbourhood of each that does not contain the other. Then given $x\in X$, we [[Axiom of Choice|choose]] a corresponding neighbourhood $U_{y}$ for each $y\ne x$, and we form the union $\bigcup_{y\ne x}U_{y}=\{ x \}^\mathrm{c}$ (clearly) which is open and therefore $\{ x \}$ is closed. 

---

### Problem 16

1. Consider the five topologies on $\mathbb{R}$ given in exercise $7$ of $\S13$. Determine the closures of the set $K:=\left\{  {\frac{1}{n}}\ |\ n\in \mathbb{N}  \right\}$ in each of these topologies.
2. Which of these topologies satisfy the Hausdorff ($\mathbf{T_{2}}$) axiom? Which follow the $\mathbf{T_{1}}$ axiom?

##### Solution

1. $K$ is not closed in the standard topology. $K$ is closed in $\mathbb{R}_{K}$ since $\mathbb{R}\setminus K$ is open by definition. $K$ is not closed in the finite complement topology because the only open sets are all finite. $K$ is closed in the upper limit topology since $(-\infty,0]$ is open and so are all the intervals $(1,\infty)$ and $\left( \frac{1}{n+1}, {\frac{1}{n}} \right)$. $K$ is not closed in the last topology since the only closed sets are of the form $[b,\infty)$.
2. Standard topology is very obviously Hausdorff. So are the $K$-topology and upper limit topology, being strictly finer than the standard. The finite complement topology is not Hausdorff but satisfies $\mathbf{T_{1}}$, since by definition every $\{ x \}^\mathrm{c}$ is open. The last topology does not even satisfy $\mathbf{T_{1}}$, since any neighbourhood of a greater element always contains all lesser elements.

---

### Problem 17

Consider the lower limit topology on $\mathbb{R}$ and the topology generated by $\mathcal{C}$ in exercise $8$ of $\S 13$. Determine the closures of the intervals $(0,\sqrt{ 2 })$ and $(\sqrt{ 2 },3)$ in each of these topologies. 

##### Solutions

In the lower limit topology, $\overline{(0,\sqrt{ 2 })}=[0,\sqrt{ 2 })$ and $\overline{(\sqrt{ 2 },3)}=[\sqrt{ 2 },3)$, since the upper limits of these intervals have their lower limit neighbourhoods which do not intersect these intervals, so they are not limit points.
In the "rational" lower limit topology, $\overline{(0,\sqrt{ 2 })}=[0,\sqrt{ 2 }]$ whereas $\overline{(\sqrt{ 2 },3)}=[\sqrt{ 2 },3)$. This is because $\sqrt{ 2 }$ does not have a similar rational-lower-limit neighbourhood as $3$ has.

---

### Problem 18

Determine the closures of the following subsets of the (dictionary) ordered square:
$$  \begin{align}
A & =\left\{  \left( \frac{1}{n}\times 0 \right)\,|\,n\in\mathbb{N}  \right\}, \\
B & = \left\{  \left( 1-{\frac{1}{n}}\times {\frac{1}{2}} \right)\,|\,n\in \mathbb{N}  \right\} ,\\
C & = \{ (x\times 0)\,|\,0<x<1 \}, \\
D & = \left\{  \left( x \times {\frac{1}{2}} \right)\,|\,0<x<1  \right\}, \\
E & =\left\{  \left( {\frac{1}{2}}\times y \right)\,|\,0<y<1  \right\}.
\end{align}  $$

##### Solution
#d
$\overline{A}=A\cup \{ (0\times1) \}$.
$\overline{B}=B\cup \left\{  \left( 1\times0 \right)  \right\}$.
$\overline{C}=C\cup \{ (0\times 1),(1\times 0) \}$.
$\overline{D}=D\cup \{ (0\times{1}),(1\times 0) \}$.
$\overline{E}=E\cup \left\{  \left( {\frac{1}{2}}\times 0 \right),\left( {\frac{1}{2}}\times 0 \right)  \right\}$.

---

### Problem 19

If $A\subseteq X$, we define the boundary of $A$ by $$  \partial A:=\overline{A}\cap \overline{X\setminus A}.  $$
1. Show that $A^{\circ}$ and $\partial A$ are disjoint.
2. Show that $\partial A=\emptyset$ if and only if $A$ is both open and closed. 
3. Show that $U$ is open if and only if $\partial U=\overline{U}\setminus U$.
4. If $U$ is open, is it true that $U=(\overline{U})^{\circ}$? Justify.

##### Solution

1. We [[Closure and interior#^5cfc2e|see]] that $\partial A=\overline{A}\cap \overline{X\setminus A}=\overline{A}\cap (X\setminus A^{\circ})=\overline{A}\setminus A^{\circ}$. This shows that $A^{\circ}\cap \partial A=\emptyset$.
2. If $\partial A=\emptyset$ then $\overline{A}\subseteq A^{\circ}\subseteq  \overline{A}$ hence $A=\overline{A}=A^{\circ}$, which means $A$ is clopen. Conversely, if $A$ is clopen, then $A=A^{\circ}=\overline{A}$, so $\overline{A}\setminus A^{\circ}=\partial A=\emptyset$.
3. If $U$ is open then $\partial U=\overline{U}\setminus U^{\circ}=\overline{U}\setminus U$. Conversely, if $\partial U=\overline{U}\setminus U^{\circ}=\overline{U}\setminus U$, then by complementation we see that $U=U^{\circ}$, so $U$ is open.
4. If $U$ is open, since $U\subseteq  \overline{U}$, we can say that $U^{\circ}=U\subseteq(\overline{U})^{\circ}$. Also since $(\partial U)^{\circ}=\emptyset$ (because every neighbourhood of any point on the boundary intersects both the set and its complement), if $x\in(\overline{U})^{\circ}$ then it cannot be the case that $x\in \partial U$ since any neighbourhood of $x\in \partial U$ intersects the interior of $U^\mathrm{c}$. Therefore it must be the case that $x\in U$, showing that $(\overline{U})^{\circ}\subseteq U$, and therefore $U=(\overline{U})^{\circ}$.

---

### Problem 20

Find the boundary and interior of each of the following subsets of $\mathbb{R}^{2}$: 
1. $A=\{ (x \times y)\,|\,y=0 \}$.
2. $B=\{ (x \times y)\,|\,x>0\land y\ne 0 \}$.
3. $C=A\cup B$.
4. $D=\{ (x \times y)\,|\,x\in \mathbb{Q} \}$.
5. $E=\{ (x \times y)\,|\,0<x^{2}-y^{2}\le 1 \}$.
6. $F=\left\{  (x \times y)\,|\,x\ne 0\land y\le{\frac{1}{x}}  \right\}$.

##### Solution

1. $A^{\circ}=\emptyset\quad \partial A=A$.
2. $B^{\circ}=B\quad \partial B=\{ (0\times y)\,|\,y\in \mathbb{R} \}\cup \{ (x,0)\,|\,x>0 \}$.
3. $C^{\circ}=\mathbb{R}^+\times \mathbb{R}\quad \partial C=\{ (0\times y)\,|\,y\in \mathbb{R} \}\cup \{ (x \times 0)\,|\,x<0 \}$.
4. $D^{\circ}=\emptyset\quad \partial D=\mathbb{R}^{2}$.
5. $E^{\circ}=\{ (x \times y)\,|\,0<x^{2}-y^{2}< 1 \}\quad \partial E=\{ (x \times y)\,|\,x^{2}-y^{2}=0\text{ or }1 \}$.
6. $F^{\circ}=\left\{  (x \times y)\,|\,x\ne 0\land y<{\frac{1}{x}}  \right\}\quad \partial F=\left\{  (x \times y)\,|\,x=0\text{ or }y={\frac{1}{x}}  \right\}$.

---

### Problem \*21 (Kuratowski)

On the power set of topological $X$, we can define the closure and complementation functions $A\mapsto \overline{A}$ and $A\mapsto A^\mathrm{c}$.
1. Show that starting from a given subset $A$, one can form no more than $14$ distinct sets by applying these two operations successively.
2. Find a subset $A\subseteq \mathbb{R}$ such that this maximum of $14$ is obtained.

##### Solution



---