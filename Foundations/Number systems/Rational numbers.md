---
tags:
  - foundations
---

We construct the rational numbers as the [[Field of fractions|field of fractions]] of the [[Integers|integers]] $(\mathbb{Z},+,\cdot)$.

>[!construction]+ 
> 1. On pairs of integers $Q\coloneqq\mathbb{Z}\times(\mathbb{Z}\setminus \left\{ 0 \right\})$ define the following equivalence: $$  (a,b) \approx (c,d) \quad \text{if and only if}\quad ad=bc  $$
>    where the multiplication is in $\mathbb{Z}$.
>    >[!claim]+ 
> > The relation $\approx$ defined above is an equivalence.
>
>    >[!proof]-
> > For all $(a,b)\in Q$, note that $ab=ba$, so $(a,b)\approx(a,b)$, so $\approx$ is reflextive. If $(a,b)\approx(c,d)$ then $ad=bc$, i.e. $cb=da$, so $(c,d)\approx(a,b)$, so $\approx$ is symmetric. And if $(a,b)\approx(c,d)$ and $(c,d)\approx(e,f)$, then $ad=bc$ and $cf=de$, so $$  afd = (ad) f = b(cf) = (be) d,    $$
> > and since $d\ne 0$, we have $af=be$, so $\approx$ is transitive as well, hence and equivalence. <p align="Right">$\blacksquare$</p>
>
> 2. Define $\mathbb{Q}\coloneqq Q/\approx$ (denote $[(a,b)]_{\approx}$ by simply $\frac{a}{b}$) with the following operations: $$   \begin{gather}  \frac{a}{b} + \frac{c}{d} \coloneqq \frac{ad+bc}{bd} \quad \text{and}\quad \frac{a}{b} \cdot \frac{c}{d} \coloneqq \frac{ac}{bd} .  \end{gather}    $$
>    >[!claim]+ 
>    > The operations defined above are well-defined, i.e. if $\frac{a}{b}=\frac{a'}{b'}$ and $\frac{c}{d}=\frac{c'}{d'}$ then $$  \frac{ad+bc}{bd} =\frac{a'd'+b'c'}{b'd'} \quad \text{and}\quad \frac{ac}{bd}=\frac{a'c'}{b'd'} .  $$
>    
>    >[!proof]-
>    > Firstly note that if $b,d\ne 0$, then $bd\ne 0$, so the operations do not output undefined elements. #tbd  Now suppose $ab'=a'b$ and $cd'=c'd$. Then $$  (ad+bc) (b'd') = (ab'dd'+bb'cd')=(a'bdd'+ b b'c'd) = (a'd'+b'c') (bd) ,    $$
>    > so $\frac{ad+bc}{bd} =\frac{a'd'+b'c'}{b'd'}$. Also, $acb'd'=a'c'bd$ so $\frac{ac}{bd}=\frac{a'c'}{b'd'}$. Therefore both operations are well-defined. <p align="Right">$\blacksquare$</p>
>    
>    >[!claim]+ 
>    > Under these operations, $\mathbb{Q}$ is a field.
>
>    >[!proof]-
>    > For $\frac{a}{b}, \frac{c}{d}, \frac{e}{f}\in \mathbb{Q}$, notice the following: $$  \begin{gather}  \frac{a}{b}+ \frac{c}{d} = \frac{ad+bc}{bd} = \frac{cb+da}{db} = \frac{c}{d}+ \frac{a}{b}, \\ \frac{a}{b}\cdot \frac{c}{d} = \frac{ac}{bd} = \frac{ca}{db} = \frac{c}{d}\cdot \frac{a}{b}\\   \left( \frac{a}{b}+ \frac{c}{d} \right) + \frac{e}{f} = \frac{(ad+bc) f+bde}{bdf} = \frac{adf + b(cf+de) }{bdf} = \frac{a}{b}+\left( \frac{c}{d}+ \frac{e}{f} \right) ,\\     \left( \frac{a}{b}\cdot \frac{c}{d} \right) \cdot \frac{e}{f} = \frac{(ac) e}{(bd) f}= \frac{a(ce) }{b(df) } = \frac{a}{b}\cdot\left( \frac{c}{d}\cdot \frac{e}{f} \right), \\ \frac{a}{b}+ \frac{0}{1} = \frac{a 1+b0}{b1} = \frac{a}{b},\\ \frac{a}{b}\cdot \frac{1}{1} = \frac{a 1}{b 1} = \frac{a}{b},\\ \frac{a}{b}+ \frac{-a}{b} = \frac{ab+b(-a)}{b^{2}} = \frac{0}{b^{2}}=\frac{0}{1},\\  \frac{a}{b} \cdot \frac{b}{a} = \frac{ab}{ab} = \frac{1}{1}.   \end{gather}  $$
>    > The last equation holds if $a\ne 0$, i.e. $\frac{a}{b}\ne \frac{0}{1}$. Therefore $(\mathbb{Q},+,\cdot)$ is a field with identities $\frac{0}{1}$ and $\frac{1}{1}$ respectively. <p align="Right">$\blacksquare$</p>
>    
> 3. The canonical inclusion $\iota: \mathbb{Z}\to \mathbb{Q}$ is given by $n\mapsto \frac{n}{1}$. Note that $0\mapsto \frac{0}{1}$ and $1\mapsto \frac{1}{1}$, so the identities naturally correspond. For notational purposes, $\frac{n}{1}$ will be denoted by the integer $n$ itself.
> 4. The rationals $\mathbb{Q}$ also form an ordered field. Let $\pi: Q\twoheadrightarrow \mathbb{Q}$ be the projection function. Recalling that $\mathbb{N}$ forms the [[Positive cone|positive cone]] for integers, consider the image $\mathbb{Q}^{+}\coloneqq\pi(\mathbb{N}^{2})$. This gives us a positive cone for $\mathbb{Q}$.
>    >[!claim]+ 
>    > 1. For $\frac{a}{b}\in \mathbb{Q}$, $\frac{a}{b}\in \mathbb{Q}^{+}$ if and only if $ab\in \mathbb{N}$.
>    > 2. The subset $\mathbb{Q}^{+}$ is closed under addition, multiplication, and for any $r\in \mathbb{Q}$, exactly one of $r=0$ or $r\in \mathbb{Q}^{+}$ or $(-r)\in \mathbb{Q}^{+}$ is true.
>    > 3. Define the relation $<$ on $\mathbb{Q}$ by $\frac{a}{b}< \frac{c}{d}$ if and only if $\frac{c}{d}- \frac{a}{b}\in \mathbb{Q}^{+}$. This relation is a strict linear order on $\mathbb{Q}$.
>    > 4. If $r< s\in \mathbb{Q}$, $t\in \mathbb{Q}$ and $p\in \mathbb{Q}^{+}$, then $$  r+t< s+t\quad \text{and}\quad rp<sp.  $$
>    > 5. If $m<n\in \mathbb{Z}$ then $m<n\in \mathbb{Q}$.
>    
>    >[!proof]-
>    > 1. ($\quad\Longrightarrow\quad$) Suppose $\frac{a}{b}\in \pi(\mathbb{N}^{2})$. Then there are $m,n\in \mathbb{N}$ such that $\frac{a}{b}= \frac{m}{n}$, i.e. $an=bm$. Hence $abn=b^{2}m\in \mathbb{N}$, so #d $ab\in \mathbb{N}$.
>    >   ($\quad\Longleftarrow\quad$) Suppose $ab\in \mathbb{N}$ with $\frac{a}{b}\in \mathbb{Q}$. Clearly, $a,b\ne 0$. If $a\in \mathbb{N}$ then $b\in \mathbb{N}$ so immediately $\frac{a}{b}\in \mathbb{Q}^{+}$. Otherwise, if $-a\in \mathbb{N}$, then $(-a)(-b)\in \mathbb{N}$ so $-b\in \mathbb{N}$ as well, so $\frac{-a}{-b}=\frac{a}{b}\in \mathbb{Q}^{+}$.
>    > 2. Suppose $\frac{a}{b}, \frac{c}{d}\in \mathbb{Q}^{+}$. Then $ab,cd\in \mathbb{N}$, hence $$  (ad+bc) bd = abd^{2}+cdb^{2}\in \mathbb{N}\quad \implies \quad \frac{a}{b}+\frac{c}{d} = \frac{ad+bc}{bd} \in \mathbb{Q}^{+}.  $$
>    >    Also, $(ac)(bd)=(ab)(cd)\in \mathbb{N}$, so $\frac{ac}{bd}\in \mathbb{Q}^{+}$. Hence $\mathbb{Q}^{+}$ is closed under addition and multiplication.
>    >    Now, firstly, $0\not\in \mathbb{Q}^{+}$, since if $\frac{a}{b}=0$ then necessarily $a=0$, so $ab=0\not\in \mathbb{N}$. Let $r= \frac{a}{b}$. Either $ab\in \mathbb{N}$ or $-ab\in \mathbb{N}$, so exactly one of $r\in \mathbb{Q}^{+}$ or $-r\in \mathbb{Q}^{+}$ is true. Therefore the trichotomy holds.
>    > 3. For any $r\in \mathbb{Q}$, $r-r=0\not\in \mathbb{Q}^{+}$, so $r<r$ is false. If $r<s<t$, then $t-s,s-t\in \mathbb{Q}^{+}$, hence $t-r\in \mathbb{Q}^{+}$, so $r<t$. Lastly, for $r,s\in \mathbb{Q}$, exactly one of $r-s=0$, or $r-s\in \mathbb{Q}^{+}$ or $s-r\in \mathbb{Q}^{+}$ is true. Therefore exactly one of $r=s$, $s<r$, or $r<s$ is true. This shows that $<$ is a strict linear order on $\mathbb{Q}$.
>    > 4. If $r<s\in \mathbb{Q}$, then $s-r\in \mathbb{Q}^{+}$, hence $(s+t)-(r+t)\in \mathbb{Q}^{+}$, and $(s-r)p\in \mathbb{Q}^{+}$. Therefore $$  r+t< s+t\quad \text{and}\quad rp<sp.  $$
>    > 5. If $m<n\in \mathbb{Z}$ then $n-m\in \mathbb{N}$, so $\frac{n-m}{1}\in \mathbb{Q}^{+}$, so $n-m\in \mathbb{Q}^{+}$, and $m<n\in \mathbb{Q}$.
>    
>    We have therefore constructed the ordered field $\mathbb{Q}$ containing $\mathbb{Z}$ as a suborder.

>[!definition]+ Rational numbers
> On $\mathbb{Z}\times(\mathbb{Z}\setminus \left\{ 0 \right\})$ define the equivalence $$  (a,b) \approx (c,d) \quad \text{if and only if}\quad ad=bc,  $$
> and define the *rational numbers* $\mathbb{Q} \coloneqq \mathbb{Z}\times (\mathbb{Z} \setminus \left\{ 0 \right\})/\approx$, which is an [[Ordered ring|ordered]] [[Algebraic structures#Field|field]] under the following operations $$   \frac{a}{b}+ \frac{c}{d}\coloneqq \frac{ad+bc}{bd}\quad \text{and}\quad \frac{a}{b}\cdot \frac{c}{d}\coloneqq \frac{ac}{bd},  $$
> with additive identity $0=\frac{0}{1}$ and multiplicative identity $1= \frac{1}{1}$, and has $\mathbb{Z}$ as an ordered subring.

>[!remark]+ Notation
> We use the following notations for these sets: $$ \mathbb{Q}_{+}\coloneqq \mathbb{Q}^{+}\cup \left\{ 0 \right\} ,\quad\mathbb{Q}^{-}\coloneqq \left\{ r\in \mathbb{Q}: (-r) \in \mathbb{Q}^{+} \right\} ,\quad \mathbb{Q}_{-}\coloneqq \mathbb{Q}^{-}\cup \left\{ 0 \right\}.  $$

>[!corollary]+ Characteristic
> Being an ordered field, $\mathbb{Q}$ has characteristic $0$.

>[!theorem]+ Countability of $\mathbb{Q}$
> The set $\mathbb{Q}$ of rational numbers is [[Cardinality#^74451e|countably]] infinite.

>[!proof]-
> Since there is an injection $\mathbb{N}\hookrightarrow\mathbb{Q}$, we see that $\mathbb{Q}$ is at least countably infinite. Moreover, there are obvious injections $\mathbb{Q}\hookrightarrow Q$ where $Q\coloneqq \mathbb{Z}\times\left( \mathbb{Z}\setminus \left\{ 0 \right\} \right)$ is countable.
> >[!claim]+ 
> > The set $Q\coloneqq \mathbb{Z}\times(\mathbb{Z}\setminus \left\{ 0 \right\})$ is countable.
> 
> >[!proof]-
> > There are bijections $\mathbb{N}\to \mathbb{Z}$ and $\mathbb{N}\to \mathbb{Z}\setminus \left\{ 0 \right\}$, giving us a bijection $\mathbb{N}^{2}\to Q$. There are several simple arguments to show that $\mathbb{N}^{2}$ is countable.
> > 1. Since #d $\mathbb{N}$ is infinite, there is also a bijection $\mathbb{N}\to \mathbb{N}^{2}$, therefore $\mathbb{N}\cong Q$, making it countable. Though this uses a special case of this proposition #d that requires the axiom of choice, this proposition itself does not require choice, as shown in the following argument.
> > 2. Consider the injection $f: \mathbb{N}^{2}\hookrightarrow \mathbb{N}$ given by $f(m,n)\coloneqq 2^{m}3^{n}$. This is indeed injective by the fundamental theorem of arithmetic. #d Also there are obvious injections $\mathbb{N}\hookrightarrow \mathbb{N}^{2}$. Therefore by the [[Schröder-Bernstein theorem]], we conclude that $\mathbb{N}^{2}$ is countable.
> > 3. There are several explicit bijections $\mathbb{N}\to \mathbb{N}^{2}$. <p align="Right">$\blacksquare$</p>
> 
> Therefore by the [[Schröder-Bernstein theorem]] we conclude that $\mathbb{Q}$ is countable. <div style="text-align: right;"> Q.E.D.  </div>

## Analysis in $\mathbb{Q}$

>[!proposition]+ Order properties of $\mathbb{Q}$
> 1. For all $a,b,c\in \mathbb{Q}$, if $a<b$ then $a+c< b+c$.
> 2. For $a<b\in \mathbb{Q}$, if $c\in \mathbb{Q}^{+}$ i.e. $c>0$ then $ac< bc$ and if $-c\in \mathbb{Q}^{+}$ i.e. $c<0$ then $ac>bc$.
> 3. For all $a\in \mathbb{Q}$, $a^{2}\geq 0$.
> 4. The order $\mathbb{Q}$ is dense, i.e. for all $a<b\in \mathbb{Q}$ there is $c\in \mathbb{Q}$ such that $a<c<b$.
> 5. $\mathbb{Q}$ is unbounded, and the identified subset $\mathbb{Z}\subseteq \mathbb{Q}$ is unbounded both above and below
> 6. $\mathbb{Q}$ is not order complete, i.e. there are subsets $B\subseteq \mathbb{Q}$ such that $B\ne \emptyset$ is bounded but $\sup(A)$ or $\inf(A)$ do not exist.

>[!proof]-
> 1. If $b-a\in \mathbb{Q}^{+}$ then $(b+c)-(a+c)\in \mathbb{Q}^{+}$ as well.
> 2. If $b-a\in \mathbb{Q}^{+}$ and $c\in \mathbb{Q}^{+}$ then $bc-ac=(b-a)c\in \mathbb{Q}^{+}$ as well. If $-c\in \mathbb{Q}^{+}$ then $ac-bc\in \mathbb{Q}^{+}$, so $bc<ac$.
> 3. If $a=0$ then $a^{2}=0\geq 0$. Otherwise, if $a\in \mathbb{Q}^{+}$ then $a^{2}\in \mathbb{Q}^{+}$, or of $-a\in \mathbb{Q}^{+}$ then $a^{2}=(-a)^{2}\in \mathbb{Q}^{+}$.
> 4. If $a<b\in \mathbb{Q}$ then $b-a\in \mathbb{Q}^{+}$, so $d\coloneqq \frac{b-a}{2}\in \mathbb{Q}^{+}$ as well, and $d< b-a$, since $(b-a)-d=d\in \mathbb{Q}^{+}$. Therefore taking $c\coloneqq a+d$ we see that $a<c<b$.
> 5. Let $\frac{a}{b}\in \mathbb{Q}$ with $b\in \mathbb{N}$. If $a\in \mathbb{N}$ then $$  -a-1 < \frac{a}{b} < a+1,  $$
>    and otherwise $$  a-1 < \frac{a}{b}< 1-a.  $$
>    Therefore $\mathbb{Z}$ is unbounded in $\mathbb{Q}$ both above and below, and $\mathbb{Q}$ is unbounded as well.
> 6. The empty set $\emptyset$ has neither a supremum nor infimum in $\mathbb{Q}$, that is to say that $\mathbb{Q}$ does not have a maximum or a minimum element. For the same reason, subsets unbounded above or below do not have suprema or infima respectively, since by definition they do not have upper or lower bounds, respectively.
>    >[!claim]+ 
>    > Among non-empty bounded subsets, we show that $$  S\coloneqq \left\{ x\in \mathbb{Q}^{+} : x^{2}< 2 \right\}  $$
>    > does not have an upper bound. Note that $1\in S$ and $2$ is an upper bound of $S$. 
>    
>    >[!proof]-
>    > Suppose there is $t\in \mathbb{Q}$ such that $t=\sup(S)$. [[Rational numbers|Clearly]] $t^{2}\ne 2$, so either $t^{2}<2$ or $t^{2}>2$. Let $t= \frac{a}{b}$ with $a,b\in \mathbb{N}$. Also, clearly $t>1$.
>    > If $t^{2}<2$ then choose $n\in \mathbb{N}$ such that $n> \frac{2t+1}{2-t^{2}}$, since $\mathbb{N}\subseteq \mathbb{Z}\subseteq \mathbb{Q}$ is unbounded above. Then $$  \left( t+ \frac{1}{n} \right) ^{2} = t^{2} + \frac{2t}{n}+ \frac{1}{n^{2}} \leq t^{2} + \frac{2t+1}{n} < 2.  $$
>    > Therefore $t+\frac{1}{n}\in S$, of which $t$ is an upper bound. ($\rightarrow\leftarrow$)
>    > Simiarly, if $t^{2}>2$, then choose $n\in \mathbb{N}$ with $n> \frac{2t+1}{t^{2}-2}$, so that $$  \left( t- \frac{1}{n} \right) ^{2} = t^{2} - \frac{2t}{n}+ \frac{1}{n^{2}} \geq  t^{2}- \frac{2t+1}{n} > 2,  $$
>    > so $u\coloneqq t- \frac{1}{n}$ satisfies $u^{2}>2$. If there is $s\in S$ with $u\leq s$ then $s ^{2}\geq su\geq u^{2}>2$, which is not possible, hence $u<t$ is an upper bound of $S$. ($\rightarrow\leftarrow$)
>    > Therefore neither of $t^{2}=2$, or $t^{2}<2$, or $t^{2}>2$ are satisfied. <p align="Right">$\blacksquare$</p>
>    
>    This shows that $\mathbb{Q}$ is not order complete. <p align="Right">$\blacksquare$</p>

>[!corollary]+ Archimedean principle
> The *Archimedean principle* in $\mathbb{Q}$ is one of several equivalents statements, like $$  \begin{gather} \forall x,y\in \mathbb{Q}^{+}, \; \exists n\in \mathbb{N}: x> ny, \\ \forall x\in \mathbb{Q},\;\exists n\in \mathbb{N}: n>x, \end{gather}  $$

>[!proposition]+ Multiplicative norm
> The *absolute value function* $\lvert \cdot \rvert: \mathbb{Q}\to \mathbb{Q}_{+}$ given by $$ \forall x\in \mathbb{Q},\quad  \lvert x \rvert \coloneqq \begin{cases}  0 & \text{if }x=0 \\ x & \text{if }x\in \mathbb{Q}^{+} \\ -x  & \text{if }(-x) \in \mathbb{Q}^{+}  \end{cases}  $$
> is a multiplicative norm, #d i.e. the following hold:
> 1. For all $x\in \mathbb{Q}$, $\lvert x \rvert=0$ if and only if $x=0$.
> 2. For all $x,y\in \mathbb{Q}$, $\lvert xy \rvert= \lvert x \rvert\lvert y \rvert$.
> 3. For all $x\in \mathbb{Q}$ and $y\in \mathbb{Q}_{+}$, $\lvert x \rvert<y$ if and only if $-y<x<y$, and $\lvert x \rvert\leq y$ if and only if $-y\leq x\leq y$. Moreover, if $\lvert x \rvert=y$ then exactly one equality holds, and both equalities do not hold unless $y=0$.
> 4. For all $x,y\in \mathbb{Q}$, $\lvert x+y \rvert\leq \lvert x \rvert+\lvert y \rvert$, with equality if and only if $xy\in \mathbb{Q}_{+}$.

>[!proof]-
> 4. By definition, if $x=0$ then $\lvert x \rvert=0$. Otherwise, $\lvert x \rvert=x\in \mathbb{Q}^{+}$ or $\lvert x \rvert= -x\in \mathbb{Q}^{+}$, so $\lvert x \rvert\ne 0$.
> 5. If $x=0$ or $y=0$ then $\lvert xy \rvert=0=\lvert x \rvert\lvert y \rvert$. If $x,y\in \mathbb{Q}^{+}$ then $xy\in \mathbb{Q}^{+}$ so $\lvert xy \rvert=xy=\lvert x \rvert\lvert y \rvert$. If $x,y\in \mathbb{Q}^{-}$ then $xy=(-x)(-y)\in \mathbb{Q}^{+}$, so $$\lvert xy \rvert=xy=(-x)(-y)=\lvert x \rvert\lvert y \rvert.$$
>    If $x,(-y)\in \mathbb{Q}^{+}$ then $\lvert xy \rvert=\lvert x(-y) \rvert=\lvert x \rvert\lvert -y \rvert=\lvert x \rvert\lvert y \rvert$, similarly for $(-x),y\in \mathbb{Q}^{+}$.
> 6. If $y=0$ then $\lvert x \rvert<0$ is not possible, and $0\leq \lvert x \rvert\leq{0}$ gives $x=0$. Suppose $\lvert x \rvert<y$. If $x=0$, then of course $-y<0<y$. If $x\in \mathbb{Q}^{+}$, then $0<x<y$ and $-y<0$, so $-y<x<y$. If $x\in \mathbb{Q}^{-}$ then $-x<y$, so $-y<x<0<y$.
>    If $\lvert x \rvert\leq y$ then either $\lvert x \rvert<y$ whence $-y<x<y$, or $\lvert x \rvert=y$ whence $-y=x<y$ or $-y<x=y$. Either way, $-y\leq x\leq y$.
> 7. We notice that $-\lvert x \rvert\leq x\leq \lvert x \rvert$ and $-\lvert y \rvert\leq y\leq \lvert y \rvert$. Therefore, $$  -\lvert x \rvert -\lvert y \rvert \leq x+y\leq \lvert x \rvert +\lvert y \rvert , $$
>    therefore $\lvert x+y \rvert\leq \lvert x \rvert+\lvert y \rvert$. Equality holds if and only if either $x+y =\lvert x \rvert+\lvert y \rvert$ or $x+y=-\lvert x \rvert-\lvert y \rvert$. In the first case, necesarily $x=\lvert x \rvert$ and $y=\lvert y \rvert$ is required, and in the latter case $x=-\lvert x \rvert$ and $y=-\lvert y \rvert$ is required, so either way $xy\in \mathbb{Q}_{+}$. <p align="Right">$\blacksquare$</p>

