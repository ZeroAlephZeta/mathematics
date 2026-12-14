---
context:
  - "[[Abstract algebra]]"
  - "[[Algebra/Abstract algebra/Group theory]]"
tags:
  - algebra
  - abstract-algebra
  - group-theory
---
## Definitions and $G\text{-}\mathsf{Set}$

>[!definition]+ Group action
> Given a [[Group|group]] $G$ and a set $X$, the *action* of $G$ on $X$ is a function $\alpha: G\times X\to X$ satisfying the following:
> 1. For all $x\in X$, we have $\alpha(e,x)=x$.
> 2. For all $g,h\in G$ and $x\in X$, we have $\alpha(gh,x)=\alpha(g,\alpha(h,x))$.

>[!remark]+ Notation
> The group action is also denoted $G \circlearrowright X$, and $\alpha(g,x)$ is commonly written $g\cdot x$ or just $gx$. This simplifies the axioms to $ex=x$ and $(gh)x=g(hx)$.

>[!proposition]+ Curried forms 
> Let $G$ be a group, $X$ be a set. Any action $\alpha: G\times X\to X$ is uniquely corresponds to a homomorphism $\varphi:G\to \mathrm{Sym}(X)$ to the [[Group#Symmetric groups|symmetric group]] on $X$, and to a family of maps $\beta: X\to X^{G}$ such that $\beta_{x}(gh)=\alpha(g,\beta_{x}(h))$ and $\beta_{x}(e)=x$.

>[!proof]-
> We prove two separate correspondences.
> >[!claim]+ 
> > Every action $\alpha: G\times X\to X$ uniquely corresponds to a homomorphism $\varphi : G\to \mathrm{Sym}(X)$.
> 
> >[!proof]-
> > Given an action $\alpha: G\times X\to X$, define $\varphi': G\to X^{X}$ by $\varphi'_{g}\coloneqq \alpha(g,-)$. By the axioms of an action, we see that $\varphi'_{e}=\mathrm{id}_{X}$ and $\varphi'_{gh}=\varphi'_{g}\circ\varphi'_{h}$, i.e. $\varphi': G\to X^{X}$ is a [[Monoid#^454fd0|monoid homomorphism]]. Since $G$ is a group, the image of $\varphi'$ is contained in the group of units of $X^{X}=\mathrm{End}_{\mathsf{Set}} (X)$, namely, we can corestrict $\varphi'$ to get the group homomorphism $\varphi: G\to \mathrm{Sym}(X)$ given by the same mapping $g\mapsto \varphi'_{g}$.
> > 
> > Now given a homomorphism $\varphi: G\to \mathrm{Sym}(X)$, define the action by $\alpha(g,x)=\varphi_{g}(x)$. Clearly, since $\varphi_{g}=\mathrm{id}_{X}$, we have $\alpha(e,x)=\mathrm{id}_{X}(x)=x$, and $$  \alpha(gh,x) = \varphi_{gh}(x) =\varphi_{g}(\varphi_{h}(x) ) =\varphi_{g}(\alpha(h,x) ) =\alpha(g,\alpha(h,x) ) ,   $$
> > proving that $\alpha$ is an action $G \circlearrowright X$.
> > 
> > And indeed, by the above process, $\alpha$ is obtained from $\varphi$ if and only if $\varphi$ is obtained from $\alpha$. <p align="Right">$\blacksquare$</p>
> 
> Moreover, for every action $\alpha$, we can define $\beta: X\to X^{G}$ by $\beta_{x}\coloneqq \alpha(-,x)$. Then $\beta_{x}(e)=\alpha(e,x)=x$ and $$  \beta_{x}(gh) = \alpha(gh,x) = \alpha(g, \alpha(h,x) ) = \alpha(g, \beta_{x}(h) ) .  $$
> This correspondence is trivially unique. <p align="Right">$\blacksquare$</p>

>[!definition]+ Equivariant maps
> Given a group $G$ and sets $X$, $Y$, with actions $\varphi: G\to \mathrm{Sym}(X)$ and $\psi: G\to \mathrm{Sym}(Y)$. A *$G$-equivariant map* is a function $f: X\to Y$ such that $$  f\circ \varphi_{g}= \psi_{g}\circ f,\quad \forall g\in G.  $$

>[!proposition]+ Composition and identity
> Let group $G$, set $X$, $Y$, $Z$, and actions $\varphi$, $\psi$, and $\rho$ respectively be given.
> 1. The identity $\mathrm{id}_{X}$ is $G$-equivariant.
> 2. If $p: X\to Y$ and $q: Y\to Z$ are $G$-equivariant then $q\circ p:X\to Z$ is also $G$-equivariant.

>[!proof]-
> 1. For all $g\in G$ we have $\mathrm{id}_{X}\circ \varphi_{g}=\varphi_{g}=\varphi_{g}\circ\mathrm{id}_{X}$.
> 2. Let $g\in G$. If $p\circ\varphi_{g}=\psi_{g}\circ p$ and $q\circ\psi_{g}\circ \rho_{g}\circ q$, then $$  (q \circ p) \circ \varphi_{g} = q\circ \psi_{g}\circ p = \rho_{g}\circ (q\circ p) .  $$<p align="Right">$\blacksquare$</p>

Therefore we have obtained a certain category, where objects are sets with an action of a fixed group $G$, and $G$-equivariant maps between sets. Call this category $G\text{-}\mathsf{Set}$.

If one regards $G$ as a one-object category $\mathcal{G}$ then we see that $G\text{-}\mathsf{Set}$ precisely becomes the [[Natural transformations#^f9db27|functor category]] $[\mathcal{G},\mathsf{Set}]$, and the $G$-equivariant maps are natural transformations in $[\mathcal{G},\mathsf{Set}]$. To see why, note that any functor $F: \mathcal{G}\to \mathsf{Set}$ has the object mapping $F(*)=X$ for some set $X\in \mathsf{Set}$, and the arrow mapping defines a monoid homomorphism $$F: G\to \mathrm{Hom}_{\mathsf{Set}}(X, X)$$
which just gives a group homomorphism $\varphi: G\to \mathrm{Aut}_{\mathsf{Set}} (X)$.
Also, naturality is apparent from the definition of $G$-equivariance.

>[!definition]+ Full, faithful, free, transitive
> Let $G$ be a group, $X$ be a set, and $\alpha: G\times X\to X$ be a group action with corresponding curried forms $\varphi: G\to \mathrm{Sym}(X)$ and $\beta: X\to X^{G}$.
> 3. The action is *faithful* if $\varphi$ is [[Group homomorphism#^4d749a|monic]].
> 4. The action is *full* if $\varphi$ is [[Group homomorphism#^f9c7e4|epic]].
> 5. The action is *free* if $\beta_{x}$ is injective for every $x\in X$.
> 6. The action is *faithful* if $\beta_{x}$ is surjective for every $x\in X$.

The obvious question then is, *does every group $G$ have a faithful, full, free, or transitive action on some set?*

>[!theorem]+ Cayley's theorem
> Every group has a faithful action on some set.

>[!proof]-
> Consider the group $G$ and let the set be the underlying set $G$ itself. Define the action $\varphi: G\to \mathrm{Sym}(G)$ by $\varphi_{g}(h)=gh$ with the operation being that of $G$. If $\varphi_{g}=\varphi_{h}$ then $g=\varphi_{g}(e)=\varphi_{h}(e)=h$. Therefore the action is faithful. <div style="text-align: right;"> Q.E.D.  </div>

The theorem states something simple, and the proof is trivial. But looking at it categorically we see that this is precisely the [[Yoneda embedding]] $\mathcal{G}\hookrightarrow[\mathcal{G},\mathsf{Set}]$, where the only object $*$ is sent to the functor $\mathrm{Hom}_{\mathcal{G}}(*, -)$, which directly corresponds to the Cayley action of $G$.

>[!proposition]+ Orbit maps
> Given a group $G$, set $X$, action $\varphi: G\to \mathrm{Aut} (X)$ and the Cayley action $\chi: G\hookrightarrow \mathrm{Sym}(G)$, let $\beta: X\to X^{G}$ be the other form of the action $\varphi$. Then for every $x\in X$, $\beta_{x}$ is $G$-equivariant between the actions $\chi$ and $\varphi$, and for any $G$-equivariant $f: G\to X$ there is $x\in X$ such that $f=\beta_{x}$.

>[!proof]-
> Firstly, for any $x\in X$ and $g,h\in G$ we know that $$  \beta_{x}(\chi_{g}(h) ) = \beta_{x}(gh) = \varphi_{g}(\beta_{x}(h) ) ,  $$
> i.e. $\beta_{x}\circ \chi_{g}=\varphi_{g}\circ \beta_{x}$, so $\beta_{x}$ is $G$-equivariant.
> 
> Let $f: G\to X$ be $G$-equivariant. Let $\alpha: G\times X\to X$ be the decurried form of $\varphi$. Then $$f(g)=f(\chi_{g}(e))=\varphi_{g}(f(e))=\alpha(g,f(e))$$ for all $g\in G$, so $f= \alpha(-, f(e))=\beta_{f(e)}$. <p align="Right">$\blacksquare$</p>

>[!proof]- Alternative proof.
> Let $F\in[\mathcal{G},\mathsf{Set}]$ be the functor corresponding to the action $\varphi$. Then the $G$-equivariant maps are given by $$  \mathrm{Nat}(\mathrm{Hom}_{\mathcal{G}}(*, -) ,F) \cong F(*) = X,  $$
> by the [[Yoneda's lemma#^bc232d|Yoneda lemma]], and the isomorphism is precisely given by $\eta \mapsto \eta(\mathrm{id}_{*})$, so any equivariant map is determined by its image of the identity. <p align="Right">$\blacksquare$</p>

## Orbits and stabilisers

>[!definition]+ Stabiliser
> Given a group action $\varphi: G\to \mathrm{Sym}(X)$ and an element $x\in X$, the *stabiliser* or *isotropy* of $x$ is defnied to be $$  \mathrm{stab}_{\varphi}(x) \coloneqq \varphi ^{-1}\left\{ \sigma\in \mathrm{Sym}(X) \mid \sigma(x) =x \right\}.  $$

>[!corollary]+ Subgroup
> It is trivially seen that the stabiliser of any element is is a subgroup of $G$. Moreover, if $\beta$ is the second curried form, then $\mathrm{stab}_{\varphi}(x)=\beta_{x}^{-1}\left\{ x \right\}$, so the action is free if and only if the stabiliser of every element is trivial.

>[!definition]+ Orbit
> Given a group action $\beta: X\to X^{G}$, and $x\in X$, the *orbit* of $x$ is defined to be $$  \mathrm{orb}_{\varphi}(x) \coloneqq Gx\coloneqq \mathrm{im}(\beta_{x}) .  $$

>[!proposition]+ Orbit-stabiliser theorem
> Let $\varphi: G\to \mathrm{Sym}(X)$ be a group action with second curried form $\beta: X\to X^{G}$.
> 1. For $x,y\in X$ if $y\in Gx$ then $Gy=Gx$.
> 2. The orbits form a paritition $\left\{ Gx: x\in X \right\}$ of $X$.
> 3. If there is $x_{0}\in X$ such that $\beta_{x_{0}}$ is surjective then all maps $\beta_{x}$ are surjective.
> 4. The action is transitive if and only if there is only one orbit under $G$.
> 5. For all $x\in X$ there is bijection $$  \frac{G}{\mathrm{stab}_{\varphi }(x) }\cong  Gx.  $$

>[!proof]-
> 1. If $y\in Gx=\mathrm{im}(\beta_{x})$ then there is $g\in G$ such that $y=gx$. Then $hy=hgx\in Gx$ so $Gy\subseteq Gx$ and $hx = hg^{-1} y\in Gy$ so $Gx\subseteq Gy$. So the two orbits are equal.
> 2. Note that $x\in Gx$ for all $x\in X$, so $\bigcup_{x\in X} Gx=X$. If $z\in Gx\cap Gy$ then $Gx=Gz=Gy$. Therefore $\left\{ Gx\mid x\in X \right\}$ is indeed a partition of $X$.
> 3. If $\beta_{x_{0}}$ is surjective then $Gx_{0}=\mathrm{im}(\beta_{x_{0}})=X$, so for all $x\in X$, we have $x\in Gx_{0}$, i.e. $\mathrm{im}(\beta_{x})=\mathrm{im}(\beta_{x_{0}})=X$. Therefore all maps $\beta_{x}$ are surjective.
> 4. If there is only one orbit $X$ then $Gx=X$ for all $x\in X$, i.e. all $\beta_{x}$ are surjective, so the action is transitive. If the action is transitive, then $Gx=\mathrm{im}(\beta_{x})=X$ for all $x\in X$, i.e. the only orbit is $X$ itself, so there is only one orbit.
> 5. For any $x\in X$ we decompose the map $\beta_{x}$ to see that ${G/\sim} \cong \mathrm{im}(\beta_{x})$ where $g\sim h$ if and only if $\beta_{x}(g)=\beta_{x}(h)$, i.e. $gx=hx$. Clearly this equivalence is [[Quotient group#^47314d|left congruent]], and therefore $G/\sim$ is the set of cosets of $[e]_{\sim}$ in $G$, i.e. $G /\sim = G/ \mathrm{stab}_{\varphi}(x)$. Therefore $$  G /\mathrm{stab}_{\varphi}(x) \cong Gx.  $$ <p align="Right">$\blacksquare$</p>

>[!corollary]+ Class equation
> If $G$ and $X$ are finite then for any $x\in X$ we have $$  \lvert G \rvert = \lvert \mathrm{stab}_{\varphi}(x)  \rvert \cdot \lvert Gx \rvert .  $$
> Moreover, since $X= \coprod Gx$, in the finite case we conclude that if $C\subseteq X$ is a set of orbit representatives, then $$  \lvert X \rvert = \sum_{x\in C} [G: \mathrm{stab}_{\varphi}(x) ] .  $$
> This is called the *class equation* for the particular action $G\circlearrowright X$ and holds for even infinite groups $G$ as long as $X$ is finite. Note that every term of the class equation has to divide the cardinality $\lvert X \rvert$.

## The conjugation action

The conjugation action is given by $$  (g,x) \mapsto gxg^{-1}.  $$

#### Action on the set $G$

The conjugation action is primarily on the underlying set $G$ of the group. For any element $x\in X$, the stabiliser is called the *centraliser* or *normaliser* of $x$, denoted $\mathrm{N}_{G}(x)$. The orbit of $x$ is called the *conjugacy class* of $x$. Since this action defines a homomorphism $\varphi: G\to \mathrm{Sym}(G)$, the *centre* of $G$ is the kernel $Z_{G}=\mathrm{ker}(\varphi)$.

#### Action on the group $G$

Observing that given the conjugation action $\varphi: G\to \mathrm{Sym}(G)$, each map $\varphi_{g}$ is a homomoprhism, hence a group automorphism of $G$. Therefore we also note that $G$ acts on the group $G$ itself, and we have the corresponding homomorphism $\varphi: G\to \mathrm{Aut}_{\mathsf{Grp}} (G)$.

1. Since this is a corestriction of the action on the set $G$, the kernel of this action is the same, the centre $Z_{G}$.
2. The image of $\varphi$ is known as the *inner automorphisms* of $G$, denoted $\mathrm{Inn}(G)\coloneqq\mathrm{im}(\varphi)$.
3. Applying the first isomorphism theorem we see that $$  \frac{G}{Z_{G}}\cong \mathrm{Inn}(G) .  $$

#### Action on the lattice $\mathcal{P}(G)$.

The conjugation on the set $G$ defines an action on the subsets of $G$ as well. Namely, we consider the direct image map $\varphi_{g}: \mathcal{P}(G)\to \mathcal{P}(G)$.