---
aliases:
  - Graph Models and Distance
---
### Problem 1

Compute the charactistic path lengths of each of the following graphs: $$  P_{n}, C_{n}, K_{m,n},K_{n}.  $$
##### Solution

For a path, we see that $$  \begin{align} \sum_{i<j} d(v_{i},v_{j}) &  = \sum_{k=1}^{n-1} \sum_{j=1+k}^{n-k} k = \sum_{k=1}^{n-1} k(n-2k) = \frac{n^{2}(n-1)}{2} - \frac{n(n-1)(2n-1)}{3} \\  & = \frac{n^{3}-n^{2}}{2} - \frac{2n^{3}-3n^{2}+n}{3} = \frac{3n^{3}-3n^{2}-4n^{3}+6n^{2}-2n}{6} \\ & =  \end{align}   $$