---
aliases:
  - Bolzano-Weierstras
  - Bolzano-Weierstrass
  - Bolzano-Weierstrass theorem
  - Bolzano-Weierstras theorem
  - Bolzano-Weierstraß
tags:
  - real-analysis
  - topology
  - analysis
---

>[!theorem]+ Monotone subsequence theorem
> Any sequence of real numbers has a monotone subsequence.

>[!proof]- 
> Given any real sequence $\{ a_{n} \}_{n\in \mathbb{N}}$, we consider the set of the peaks of this sequence. 
>- **Case 1.** If there are no peaks, we know that for every term of the sequence $a_{p}$ there is some greater consequent term, i.e. there is $a_{q}>a_{p}$ with $q>p$. So we construct an increasing subsequence out of it. Letting $n_{1}:=1$, consider any $a_{n_{2}}>a_{n_{1}}=a_{1}$, with that, $n_{2}>1=n_{1}$. Having defined $n_{k}$, consider any $n_{k+1}\in \mathbb{N}$ such that $n_{k+1}>n_{k}$ and $a_{n_{k+1}}>a_{n_{k}}$. Therefore we have an infinite increasing subsequence $\{ a_{n_{k}} \}_{k\in \mathbb{N}}$.
>- **Case 2.** If there are finitely many peaks, we consider the last peak $a_{p^*}$, and letting $n_{1}:=p^*+1$, we can find an increasing sequence like in the previous case.
>- **Case 3.** If there are infinitely many peaks, being countable, it gives a subsequence of peaks, $\{ a_{p_{k}} \}_{k\in \mathbb{N}}$. Now for any $k\in \mathbb{N}$, we know that necessarily $a_{p_{k+1}}\le a_{p_{k}}$ by the definition of a peak, and by the fact that $p_{k+1}>p_{k}$. Therefore we see that this subsequence of peaks is a decreasing one, and again we have found a monotone subsequence of $\{ a_{n} \}_{n\in \mathbb{N}}$. <div style="text-align: right;"> Q.E.D.  </div>

>[!corollary]+ Troughs
>We can similarly define troughs instead of peaks and using them find subsequences of different monotonicities.

>[!corollary]+ Bolzano-Weierstraß theorem
> Every bounded sequence of real numbers has a convergent subsequence.
> This is trivial using [[Monotone convergence theorem]].

>[!remark]- Finding subsequential limits
> In this method using peaks, (if the third case works out) we find the greatest subsequential limit, or the $\lim\sup$ if it exists, and using the troughs, we find the $\lim\inf$, if it exists.
