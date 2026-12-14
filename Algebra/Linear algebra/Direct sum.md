---
context:
  - "[[Linear algebra]]"
---

>[!definition]+ Direct sum
> Given a family $\left\{ V_{\alpha} : \alpha\in \Lambda\right\}$ of vector spaces over $\mathbb{F}$, their *direct sum* or *external direct sum* $\bigoplus_{\alpha\in \Lambda}V_{\alpha}$ is defined as the subspace (of the [[Product spaces|product]]) of all functions $f\in \prod_{\alpha \in\Lambda} V_{\alpha}$ of [[Monoid#^dc5f0a|finite support]], along with *inclusion maps* $i_{\lambda}:V_{\lambda}\to \bigoplus V_{\alpha}$ for all $\lambda\in\Lambda$, given by $$  i_{\lambda}(v) \coloneqq f\in \bigoplus V_{\alpha} \quad \text{with}\quad f(\alpha) = \begin{cases}
v & \text{if }\alpha=\lambda \\
0 & \text{otherwise}
\end{cases}  $$

>[!proposition]+ Existence and universality of direct sum
> 1. For a family $\left\{ V_{\alpha}: \alpha\in \Lambda \right\}$ of vector spaces over $\mathbb{F}$, the direct sum $\bigoplus V_{\alpha}$ is a vector space over $\mathbb{F}$, and each inclusion map $i_{\lambda}:V_{\lambda}\to \bigoplus V_{\alpha}$ is monic, for all $\lambda\in\Lambda$.
> 2. Moreover, for any family of maps $\left\{ S_{\alpha}:V_{\alpha}\to W \mid \alpha\in\Lambda \right\}$, there is a unique $\sigma: \bigoplus V_{\alpha}\to W$ such that $\sigma \circ i_{\lambda}=S_{\lambda}$ for all $\lambda\in \Lambda$.
> 

>[!proof]-
> First we show that the direct sum $\bigoplus V_{\alpha}$ is indeed a vector space.
> >[!proof]-
> > We only need to show that the direct sum is a subspace of the [[Product spaces|product]]. Consider vectors $f,g\in \bigoplus V_{\alpha}$ and scalar $x\in \mathbb{F}$. There are finite sets $\Omega_{1},\Omega_{2}\subseteq\Lambda$ such that $f(\alpha)=g(\beta)=0$ for all $\alpha\in\Lambda \setminus\Omega_{1}$ and $\beta\in\Lambda \setminus\Omega_{2}$. Then defining $\Omega\coloneqq\Omega_{1}\cup\Omega_{2}$, we see that $(f+xg)(\alpha)=0$ for all $\alpha\in\Lambda \setminus\Omega$, so $f+xg\in \bigoplus V_{\alpha}$, having finite support. Therefore $\bigoplus V_{\alpha}\subseteq \prod V_{\alpha}$ is indeed a subspace. <p align="Right">$\blacksquare$</p>
> 
> Let $j:\bigoplus V_{\alpha}\hookrightarrow\prod V_{\alpha}$ be the subspace inclusion. Define $\pi_{\lambda}': \bigoplus V_{\alpha}\to V_{\lambda}$ by $\pi'_{\lambda}\coloneqq \pi_{\lambda}\circ j$, i.e. $\pi'_{\lambda}$ is the restriction of $\pi_{\lambda}$ to $\bigoplus V_{\alpha}$. Then we see that $\pi'_{\lambda}\circ i_{\lambda}=\mathrm{id}_{V_{\lambda}}$, since $$  \pi'_{\lambda}(i_{\lambda}(v)) = i_{\lambda}(v)(\lambda) = v, \quad \forall v\in V_{\lambda},  $$ so $i_{\lambda}$ is indeed left-invertible hence monic.
> >[!claim]- Lemmata
> > If $\alpha\ne \beta\in\Lambda$, then $\pi'_{\alpha}\circ i_{\beta}=0$.
> > >[!proof]-
> > > For any $v\in V_{\beta}$, $f\coloneqq i_{\beta}(v)$ is given by $f(\beta)=v$ and $f(\alpha)=0$ for $\alpha\ne \beta$. Then, $\pi_{\alpha}(f)=f(\alpha)=0$, for all $v\in V_{\beta}$. <p align="Right">$\blacksquare$</p>
> > 
> > Any $f\in \bigoplus V_{\alpha}$ is given by $$  f = \sum_{\alpha\in\Lambda} i_{\alpha}f(\alpha).  $$
> > >[!proof]-
> > > For $f(\alpha)\in V_{\alpha}$, we know that $g_{\alpha}\coloneqq i_{\alpha}f(\alpha)\in \bigoplus V_{\lambda}$ is given by $g_{\alpha}(\alpha)=f(\alpha)$ and $g_{\alpha}(\beta)=0$ if $\beta\ne \alpha\in\Lambda$. Then for any $\lambda\in\Lambda$, $$  \sum_{\alpha\in\Lambda} g_{\alpha}(\lambda) = g_{\lambda}(\lambda) + \sum_{\alpha\ne \lambda} g_{\alpha}(\lambda) = f_{\lambda} .   $$
> > > Therefore $f=\sum i_{\alpha}f(\alpha)$. <p align="Right">$\blacksquare$</p>
> 
> >[!claim]+
> > For any family of maps $\left\{ S_{\alpha}:V_{\alpha}\to W \mid \alpha\in\Lambda \right\}$, there is a unique $\sigma: \bigoplus V_{\alpha}\to W$ such that $\sigma \circ i_{\lambda}=S_{\lambda}$ for all $\lambda\in \Lambda$. The map is given by $\sigma \coloneqq\left( \sum_{\alpha\in\Lambda} S_{\alpha}\circ\pi_{\alpha} \right)\circ j$.
> 
> >[!proof]-
> > Define the map $\sigma: \bigoplus V_{\alpha}\to W$ by $\sigma(f)\coloneqq\sum_{\alpha\in\Lambda} S_{\alpha}f(\alpha)$. This matches the claimed definition since $$  \left( \sum_{\alpha\in\Lambda} S_{\alpha}\circ \pi_{\alpha}\circ j  \right)f = \sum_{\alpha\in\Lambda} S_{\alpha}(\pi_{\alpha}(f)) = \sum_{\alpha\in\Lambda} S_{\alpha}(f(\alpha)), \quad \forall f\in \bigoplus_{\alpha\in\Lambda} V_{\alpha}.  $$
> > This is well-defined, since each $f$ has finite support, so has $S_{\alpha}\circ f$, so the sum is finite linear combination, hence a vector in $W$. The map is linear because it is a [[Linear maps#^d74cfe|sum]] of [[Linear maps#^fe869f|compositions]] of linear maps. 
> > Also notice that $$  \sigma \circ i_{\lambda} = \sum_{\alpha\in\Lambda} S_{\alpha}\circ \pi_{\alpha}\circ j\circ i_{\alpha} = \sum_{\alpha\in\Lambda} S_{\alpha} \circ (\pi'_{\alpha}\circ i_{\lambda}) = S_{\lambda}\circ \underbrace{ (\pi'_{\lambda}\circ i_{\lambda}) }_{ \mathrm{id}_{V_{\lambda}} } + \sum_{\alpha\ne \lambda} S_{\alpha}\circ \underbrace{ (\pi'_{\alpha}\circ  i_{\lambda}) }_{ 0 } = S_{\lambda}.  $$
> > Now suppose there is $\sigma,\tau: \bigoplus V_{\alpha}\to W$ such that $S_{\lambda}=\sigma \circ i_{\lambda}=\tau \circ i_{\lambda}$ for all $\lambda\in\Lambda$. Let $f\in \bigoplus V_{\alpha}$ and let $\Omega \subseteq\Lambda$ be the corresponding finite support. Then $$  \underbrace{ \sigma(f) = \sigma\left( \sum_{\alpha\in\Lambda} i_{\alpha}f(\alpha)  \right) }_{ \text{lemma }2 } = \underbrace{ \sum_{\alpha\in\Lambda} (\sigma \circ i_{\alpha}) f(\alpha) = \sum_{\alpha\in\Lambda} (\tau \circ i_{\alpha})f(\alpha) }_{ \text{linearity of }\sigma\text{ and assumption of }\sigma, \tau } = \underbrace{ \tau \left( \sum_{\alpha\in\Lambda} i_{\alpha}f(\alpha)  \right) = \tau(f) }_{ \text{linearity of }\tau \text{ and lemma }2 }.    $$
> > Therefore $\sigma=\tau$. <p align="Right">$\blacksquare$</p>
> 
> This shows the existence and universal mapping property of direct sum. <p align="Right">$\blacksquare$</p>

#### Finite dimensional vector spaces

>[!proposition]+ Finite products and direct sums
> For a finite family $\left\{ V_{1},\dots,V_{n} \right\}$ of vector spaces over $\mathbb{F}$, the product $\prod_{i=1}^{n}V_{i}$ and the direct sum $\bigoplus_{i=1}^{n}V_{i}$ are equal: $$  V_{1}\times \cdots \times V_{n} = V_{1}\oplus\dots \oplus V_{n}.  $$

>[!proof]-
> For a finite family, we see that the indexing set $\left\{ 1,\dots,n \right\}$ finite, so every $f\in \prod_{i=1}^{n}V_{i}$ has finite support. Therefore $\prod V_{i}\subseteq \bigoplus V_{i}$, i.e. $$  V_{1}\times \dots \times V_{n} = V_{1} \oplus \cdots \oplus V_{n}.  $$ <p align="Right">$\blacksquare$</p>

