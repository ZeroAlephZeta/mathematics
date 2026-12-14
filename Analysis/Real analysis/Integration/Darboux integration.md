---
tags:
  - integration
  - real-analysis
  - analysis
---
## Integrability

Integrability, for now, is defined entirely on closed intervals exclusively, and the definitions on other domains depend on the definition on the current ones.

#### Partitions and refinements

>[!definition]+ Partition
> For $a<b\in \mathbb{R}$, a *partition* of $[a,b]\subseteq \mathbb{R}$ is a finite subset $P=\{ x_{0}<x_{1}<\dots<x_{n} \}\subseteq[a,b]$ for some $n\in \mathbb{N}$ such that $x_{0}=a$ and $x_{n}=b$. This results in a collection of intervals $\{ I_{k}: 1\leq k\leq n \}$ where $I_{k}\coloneqq[x_{k-1},x_{k}]$, for all $k\in \{ 1,\dots,n \}$.

Let $\mathscr{P}[a,b]$ denote the set of all patitions of $[a,b]$. The partitions do in fact form a [[Order#^7d6dea|poset]] with inclusion, with no maximal element, and the minimal element $\{ a,b \}$. Arbitrary meets and finite joins exist in $\mathscr{P}[a,b]$ in the form of intersections and unions.

>[!definition]+ Refinements
> Given two partitions $P_{1},P_{2}\in \mathscr{P}[a,b]$, $P_{2}$ is called a *refinement* of $P_{1}$ if $P_{1}\subseteq P_{2}$.

#### Darboux sums

>[!definition]+ Darboux sums
> Given a bounded function $f:[a,b]\to \mathbb{R}$ and a partition $P$ of $[a,b]$, define $$  M_{k}\coloneqq \sup_{x\in I_{k}}f(x)\quad \text{and}\quad m_{k}\coloneqq \inf _{x\in I_{k}}f(x) \quad \text{and}\quad \Delta x_{k} \coloneqq x_{k}-x_{k-1}, $$
> and by this the *upper* and *lower Darboix sums* are defined to be $$  U(P,f)\coloneqq \sum_{k=1}^{n} M_{k} \Delta x_{k} \quad \text{and}\quad L(P,f)\coloneqq \sum_{k=1}^{n} m_{k} \Delta x_{k}.  $$

>[!corollary]+ Order of sums
> For any bounded $f:[a,b]\to \mathbb{R}$ and partition $P$ of $[a,b]$, $L(P,f)\leq U(P,f)$.

>[!proposition]+ Refinements
> For bounded $f:[a,b]\to \mathbb{R}$ and paritions $P\subseteq Q\in \mathscr{P}[a,b]$, the following holds: $$  L(P,f)\leq L(Q,f)\leq U(Q,f)\leq U(P,f).  $$

>[!proof]-
> Since $P,Q$ are finite and $P\subseteq Q=\{ x_{1},\dots,x_{n} \}$, we can induct on $m\coloneqq \lvert Q \rvert-\lvert P \rvert$. For $m=0$, clearly $P=Q$ and the inequality trivially holds. For $m=1$, suppose $x_{k}\in Q\setminus P$. Then note that $$  \begin{align}
(x_{k+1}-x_{k-1}) \sup _{[x_{k-1},x_{k+1}]} f = (\Delta x_{k+1} + \Delta x_{k}) \sup _{[x_{k-1},x_{k+1}]} f  & \geq \Delta x_{k+1} \sup _{I_{k+1}} f + \Delta x_{k} \sup _{I_{k}} f,\text{ and} \\
(x_{k+1}-x_{k-1}) \inf _{[x_{k-1},x_{k+1}]} f = (\Delta x_{k+1} + \Delta x_{k}) \inf _{[x_{k-1},x_{k+1}]} f  & \leq \Delta x_{k+1} \inf _{I_{k+1}} f + \Delta x_{k} \inf _{I_{k}} f.
\end{align}  $$
> Therefore adding these to the rest of the sums, we get that $$  \begin{align}
U(P,f) = (x_{k+1}-x_{k-1}) \sup _{[x_{k-1},x_{k+1}]} f + \sum_{i\ne k,k\pm 1} \Delta x_{i} M_{i} &  \geq  \sum_{i=1}^{n} \Delta x_{i}M_{i} = U(Q,f) ,\text{ and} \\
L(P,f) = (x_{k+1}-x_{k-1}) \sup _{[x_{k-1},x_{k+1}]} f + \sum_{i\ne k,k\pm 1} \Delta x_{i} m_{i}  & \leq  \sum_{i=1}^{n} \Delta x_{i}m_{i} = L(Q,f).
\end{align}  $$
> This shows the case for $m=1$, For any $m>1$, by countable choice, there are refinements $$  P=P_{0}\subseteq P_{1}\subseteq \dots \subseteq P_{m}=Q , $$
> such that $\lvert P_{i} \rvert-\lvert P_{i-1} \rvert=1$ for all $i\leq m$. And by the case for $m=1$ we see that the following inequality holds: $$  L(P,f)\leq \dots \leq L(Q,f)\leq U(Q,f)\leq \dots \leq U(P,f).  $$
> Therefore for any refinement $P\subseteq Q$, we have our desired result. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Upper sums are always greater
> Let $f:[a,b]\to \mathbb{R}$ be bounded. Then for any two partitions of $[a,b]$, $$  L(P,f)\leq U(Q,f), \quad \forall P,Q\in \mathscr{P}[a,b].  $$
> 
> This is trivial because taking the common refinement (join) of the two patitions we see that $$  L(P,f)\leq L(P\cup Q,f)\leq U(P\cup Q,f)\leq U(Q,f).  $$

#### Darboux integrals

So we see that for any bounded function $f$, the upper sum decresases and has a lower bound, and the lower sum increases with an upper bound. And the the branch of refinements in the poset $\mathscr{P}[a,b]$ is unbounded above, therefore we might seek a pair of limiting values. These are essentially the upper and lower integrals.

>[!definition]+ Upper and lower integrals
> For bounded $f:[a,b]\to \mathbb{R}$, we define the upper and lower integrals of $f$ to be $$  \overline{\int_{a}^{b}} f \coloneqq \inf _{P\in \mathscr{P}[a,b]} U(P,f)\quad \text{and}\quad \underline{\int_{a}^{b}} f \coloneqq \sup _{P\in \mathscr{P}[a,b]}L(P,f).    $$

>[!proposition]+ Existence and inequality
> For bounded $f:[a,b]\to \mathbb{R}$, the upper and lower integrals $\overline{\int_{a}^{b}} f$ and $\underline{\int_{a}^{b}} f$ exist in $\mathbb{R}$ and $$  \underline{\int_{a}^{b}} f \leq \overline{\int_{a}^{b}} f.    $$

>[!proof]-
> Since $f$ is bounded, $m\coloneqq\inf_{[a,b]}f$ and $M\coloneqq \sup_{[a,b]}f$ exist in $\mathbb{R}$. So taking the minimal partition $\{ a,b \}$, we see that $$  L(P,f)\leq M(b-a)\quad \text{and}\quad U(P,f)\geq m(b-a),\quad \forall P\in \mathscr{P}[a,b] . $$
> Therefore $M(b-a)$ and $m(b-a)$ are upper and lower bounds respectively for the sets $$  \mathcal{U}(f)\coloneqq \{ U(P,f) \mid P\in \mathscr{P}[a,b] \}\subseteq \mathbb{R} \quad \text{and}\quad \mathcal{L}(f)\coloneqq  \{ L(P,f)\mid P\in \mathscr{P}[a,b] \}\subseteq \mathbb{R} . $$
> Also these sets are non-empty, so their supremum and infimum exist, respectively.
> 
> Since $L(P,f)\leq U(Q,f)$ for all $P,Q$, we see that $l\leq u$ for all $l\in \mathcal{L}(f)$ and $u\in \mathcal{U}(f)$. Therefore $$  \underline{\int_{a}^{b}} f = \sup \mathcal{L}(f) \leq \inf \mathcal{U}(f) = \overline{\int_{a}^{b}} f.  $$ <p align="Right">$\blacksquare$</p>

>[!definition]+ Darboux integrability
> A bounded function $f:[a,b]\to \mathbb{R}$ is said to be *Darboux integrable* if $\underline{\int_{a}^{b}} f=\overline{\int_{a}^{b}} f$, denoted $f\in \mathcal{D}[a,b]$, where $\mathcal{D}[a,b]$ is the set of all Darboux integrable functions on $[a,b]$. In that case we denote the *Darboux integral* of $f$ to be $$  \int_{a}^{b} f \coloneqq  \underline{\int_{a}^{b}} f = \overline{\int_{a}^{b}} f   $$

## Properties of the Darboux integral

>[!theorem]+ Cauchy criterion
> For bounded $f:[a,b]\to \mathbb{R}$, $f\in \mathcal{D}[a,b]$ if and only if for all $\varepsilon>0$ there is a partition $P\in \mathscr{P}[a,b]$ such that $U(P,f)-L(P,f)<\varepsilon$.

^537e53

>[!proof]-
> ($\quad\Longrightarrow\quad$) Trivial from properties of suprema and infima.
> ($\quad\Longleftarrow\quad$) Since $L(P,f)\leq \underline{\int_{a}^{b}} f\leq \overline{\int_{a}^{b}} f \leq U(P,f)$, we know that $\overline{\int_{a}^{b}} f -\underline{\int_{a}^{b}} f\leq U(P,f)-L(P,f)$, for all $P\in \mathscr{P}[a,b]$. If for all $\varepsilon>0$ there is $P\in \mathscr{P}[a,b]$ such that given condition is satisfied, we see that $\overline{\int_{a}^{b}} f - \underline{\int_{a}^{b}} f<\varepsilon$ for all $\varepsilon>0$. Therefore $\underline{\int_{a}^{b}} f =\overline{\int_{a}^{b}} f$ and $f\in \mathcal{D}[a,b]$. <div style="text-align: right;"> Q.E.D.  </div>

>[!proposition]+ Linearity
> Integrable functions $\mathcal{D}[a,b]$ are a subspace of all functions $\mathbb{R}^{[a,b]}$, i.e. for all $f,g\in \mathcal{D}[a,b]$ and $\alpha\in \mathbb{R}$, $f+g\in \mathcal{D}[a,b]$ and $\alpha f\in \mathcal{D}[a,b]$. Moreover, the integral $\int_{a}^{b}:\mathcal{D}[a,b]\to \mathbb{R}$ is linear, i.e. $$  \int_{a}^{b}(f+g) = \int_{a}^{b} f + \int_{a}^{b} g \quad \text{and}\quad \int_{ab}^{b} (\alpha f)=\alpha \int_{a}^{b} f.  $$

>[!proof]-
>**Addition.** By properties of infima and suprema we see that $$  \begin{align}
U(P,f+g) = \sum_{k=1}^{n} \sup_{I_{k}}(f+g) \Delta x_{k}  & \leq \sum_{k=1}^{n} \Delta x_{k}\sup _{I_{k}} f + \sum_{k=1}^{n} \Delta x_{k} \sup _{I_{k}}g = U(P,f)+U(P,g), \\
L(P,f+g) = \sum_{k=1}^{n} \inf _{I_{k}}(f+g) \Delta x_{k}  & \geq \sum_{k=1}^{n} \Delta x_{k}\inf _{I_{k}} f + \sum_{k=1}^{n} \Delta x_{k} \inf _{I_{k}}g = L(P,f)+L(P,g).
\end{align}  $$
> By taking appropriate common refinement we see that for all $\varepsilon>0$, there is $P\in \mathscr{P}[a,b]$ such that $$  \begin{align}
 & \left( U(P,f)-\int_{a}^{b} f \right),\left( \int_{a}^{b} f-L(P,f) \right) \leq U(P,f)-L(P,f)< \frac{\varepsilon}{4}, \\
 & \left( U(P,g)-\int_{a}^{b} g \right),\left( \int_{a}^{b} g -L(P,g) \right)\leq U(P,g)-L(P,g)< \frac{\varepsilon}{4}.
\end{align}  $$
> Therefore, $$  \begin{align}
\int_{a}^{b} f+\int_{a}^{b} g - L(P,f+g)  & \leq  \int_{a}^{b} f-L(P,f) +\int_{a}^{b} g-L(P,g) < \frac{\varepsilon}{2}, \\
U(P,f+g)-\int_{a}^{b} f-\int_{a}^{b} g & \leq U(P,f)-\int_{a}^{b} f+U(P,g)-\int_{a}^{b} g < \frac{\varepsilon}{2}.
\end{align}  $$
> This shows that $U(P,f+g)-L(P,f+g)<\varepsilon$, [[Darboux integration#^537e53|so]] $f+g\in \mathcal{D}[a,b]$, and also, since for all $\varepsilon>0$,  $$ \int_{a}^{b} (f+g)- \frac{\varepsilon}{2}\leq  U(P,f+g)- \frac{\varepsilon}{2}< \int_{a}^{b} f+\int_{a}^{b} g < L(P,f+g) + \frac{\varepsilon}{2} \leq \int_{a}^{b} (f+g) + \frac{\varepsilon}{2}.  $$
> Therefore $\int_{a}^{b}(f+g)=\int_{a}^{b}f+\int_{a}^{b}g$. 
> 
> **Scaling.** Suppose $\alpha>0$. Then for any partition $P\in \mathscr{P}[a,b]$, $$  \begin{align}
L(P,\alpha f) = \sum_{k=1}^{n} \inf _{I_{k}}(\alpha f)\Delta x_{k} & = \alpha \sum_{k=1}^{n} \Delta x_{k}\inf _{I_{k}}f = \alpha L(P,f),\text{ and} \\
U(P,\alpha f) = \sum_{k=1}^{n} \sup _{I_{k}}(\alpha f)\Delta x_{k} & = \alpha \sum_{k=1}^{n} \Delta x_{k}\sup _{I_{k}}f = \alpha U(P,f).
\end{align}  $$
> Since for any $\varepsilon>0$ there is $P\in \mathscr{P}[a,b]$ such that $U(P,f)-L(P,f)< \frac{\varepsilon}{\alpha}$, we see that for all $\varepsilon>0$, there is a partition $P\in \mathscr{P}[a,b]$ such that $U(P,\alpha f)-L(P,\alpha f)< \varepsilon$. Therefore $\alpha f\in \mathcal{D}[a,b]$, and $$  \sup _{P} L(P,\alpha f) = \inf _{P}U(P,\alpha f) = \int_{a}^{b} \alpha f = \alpha \int_{a}^{b} f  = \alpha\inf _{P}U(P,f)= \alpha\sup _{P}L(P,f).  $$
> The case of $\alpha=0$ is trivial, and for $\alpha<0$, we only need to treat the case of $\alpha=-1$. Since $\sup_{I_{k}}(-f)=-\inf_{I_{k}}f$, and $\inf_{I_{k}}(-f)=-\sup_{I_{k}}f$, we see that $L(P,-f)=-U(P,f)$ and $U(P,-f)=-L(P,f)$. Therefore for all $\varepsilon>0$ there is partition $P\in \mathscr{P}[a,b]$ such that $$  U(P,-f)-L(P,-f) = U(P,f)-L(P,f)<\varepsilon,  $$ and $\int_{a}^{b}(-f)=-\int_{a}^{b}f$. <p align="Right">$\blacksquare$</p>

