---
aliases:
  - Section 2
---
### Problem 1

Prove Lemma 2.1.

##### Solution

---

### Problem 2

Let $R$ be a UFD, and let $a, b, c$ be elements of $R$ such that $a | bc$ and $gcd(a, b) = 1$. Prove that $a$ divides $c$.

##### Solution

---

### Problem 3

Let $n$ be a positive integer. Prove that there is a one-to-one correspondence preserving multiplicities between the irreducible factors of $n$ (as an integer) and the composition factors of $\mathbb{Z}/n\mathbb{Z}$ (as a group). (In fact, the Jordan-Hölder theorem may be used to prove that $\mathbb{Z}$ is a UFD.)

##### Solution

---

### Problem 4

Consider the elements $x, y$ in $\mathbb{Z}[x, y]$. Prove that 1 is a $gcd$ of $x$ and $y$, and yet 1 is not a linear combination of $x$ and $y$.

##### Solution

---

### Problem 5

Let $R$ be the subring of $\mathbb{Z}[t]$ consisting of polynomials with no term of degree 1: $a_{0}+a_{2}t^{2}+\cdots+a_{d}t^{d}$.
• Prove that $R$ is indeed a subring of $\mathbb{Z}[t]$, and conclude that $R$ is an integral domain.
• List all common divisors of $t^{5}$ and $t^{6}$ in $R$.
• Prove that $t^{5}$ and $t^{6}$ have no $gcd$ in $R$.

##### Solution

---

### Problem 6

Let $R$ be a domain with the property that the intersection of any family of principal ideals in $R$ is necessarily a principal ideal.
• Show that greatest common divisors exist in $R$.
• Show that UFDs satisfy this property.

##### Solution

---

### Problem 7

Let $R$ be a Noetherian domain, and assume that for all nonzero $a, b$ in $R$, the greatest common divisors of $a$ and $b$ are linear combinations of $a$ and $b$. Prove that $R$ is a PID.

##### Solution

---

### Problem 8

Let $R$ be a UFD, and let $I\ne(0)$ be an ideal of $R$. Prove that every descending chain of principal ideals containing $I$ must stabilize.

##### Solution

---

### Problem 9

The height of a prime ideal $P$ in a ring $R$ is (if finite) the maximum length $h$ of a chain of prime ideals $P_{0}\subsetneq P_{1}\subsetneq\cdots\subsetneq P_{h}=P$ in $R$. (Thus, the Krull dimension of $R$, if finite, is the maximum height of a prime ideal in $R$.) Prove that if $R$ is a UFD, then every prime ideal of height 1 in $R$ is principal.

##### Solution

---

### Problem 10

It is a consequence of a theorem known as Krull's Hauptidealsatz that every nonzero element in a Noetherian domain is contained in a prime ideal of height 1. Assuming this, prove a converse to Exercise 2.9, and conclude that a Noetherian domain $R$ is a UFD if and only if every prime ideal of height 1 in $R$ is principal.

##### Solution

---

### Problem 11

Let $R$ be a PID, and let $I$ be a nonzero ideal of $R$. Show that $R/I$ is an artinian ring, by proving explicitly that the d.c.c. holds in $R/I$.

##### Solution

---

### Problem 12

Prove that if $R[x]$ is a PID, then $R$ is a field.

##### Solution

---

### Problem 13

For $a, b, c$ positive integers with $c>1$, prove that $c^{a}-1$ divides $c^{b}-1$ if and only if $a|b$. Prove that $x^{a}-1$ divides $x^{b}-1$ in $\mathbb{Z}[x]$ if and only if $a|b$. (Hint: For the interesting implications, write $b=ad+r$ with $0\le r<a$, and take 'size' into account.)

##### Solution

---

### Problem 14

Prove that if $k$ is a field, then $k[[x]]$ is a Euclidean domain.

##### Solution

---

### Problem 15

Prove that if $R$ is a Euclidean domain, then $R$ admits a Euclidean valuation $\overline{v}$ such that $\overline{v}(ab)\ge\overline{v}(b)$ for all nonzero $a, b\in R$. (Hint: Since $R$ is a Euclidean domain, it admits a valuation $v$ as in Definition 2.7. For $a\ne 0$ let $\overline{v}(a)$ be the minimum of all $v(ab)$ as $b\in R, b\ne 0$. To see that $R$ is a Euclidean domain with respect to $\overline{v}$ as well, let $a, b$ be nonzero in $R$, with $b \nmid a$; choose $q, r$ so that $a=bq+r$, with $v(r)$ minimal; assume that $\overline{v}(r)\ge\overline{v}(b)$, and get a contradiction.)

##### Solution

---

### Problem 16

Let $R$ be a Euclidean domain with Euclidean valuation $v$; assume that $v(ab)\ge v(b)$ for all nonzero $a, b\in R$. Prove that associate elements have the same valuation and that units have minimum valuation.

##### Solution

---

### Problem 17

Let $R$ be a Euclidean domain that is not a field. Prove that there exists a nonzero, nonunit element $c$ in $R$ such that $\forall a\in R, \exists q, r\in R$ with $a=qc+r$ and either $r=0$ or $r$ a unit.

##### Solution

---

### Problem 18

For an integer $d$, denote by $\mathbb{Q}(\sqrt{d})$ the smallest subfield of $\mathbb{C}$ containing $\mathbb{Q}$ and $\sqrt{d}$ with norm $N$ defined as in Exercise III.4.10. See Exercise 1.17 for the case $d=-5$; in this problem, you will take $d=-19$.
Let $\delta=(1+i\sqrt{19})/2$ and consider the following subring of $\mathbb{Q}(\sqrt{-19})$:
$$ \mathbb{Z}[\delta]:=\{a+b\frac{1+i\sqrt{19}}{2}|a,b\in\mathbb{Z}\}. $$
• Prove that the smallest values of $N(z)$ for $z=a+b\delta\in\mathbb{Z}[\delta]$ are 0, 1, 4, 5. Prove that $N(a+b\delta)\ge 5$ if $b\ne 0$.
• Prove that the units in $\mathbb{Z}[\delta]$ are $\pm 1$.
• If $c\in\mathbb{Z}[\delta]$ satisfies the condition specified in Exercise 2.17, prove that $c$ must divide 2 or 3 in $\mathbb{Z}[\delta]$, and conclude that $c=\pm 2$ or $c=\pm 3$.
• Now show that $\nexists q\in\mathbb{Z}[\delta]$ such that $\delta=qc+r$ with $c = \pm 2, \pm 3$ and $r=0, \pm 1$. Conclude that $\mathbb{Z}[(1+\sqrt{-19})/2]$ is not a Euclidean domain.

##### Solution

---

### Problem 19

A discrete valuation on a field $k$ is a homomorphism of abelian groups $v:(k^{*},\cdot)\rightarrow(\mathbb{Z},+)$ such that $v(a+b)\ge min(v(a), v(b))$ for all $a, b\in k^{*}$ such that $a+b\in k^{*}$.
• Prove that the set $R:=\{a\in k^{*}|v(a)\ge 0\}\cup\{0\}$ is a subring of $k$.
• Prove that $R$ is a Euclidean domain.
Rings arising in this fashion are called discrete valuation rings, abbreviated DVR.
• Prove that the ring of rational numbers $a/b$ with $b$ not divisible by a fixed prime integer $p$ is a DVR.

##### Solution

---

### Problem 20

As seen in Exercise 2.19, DVRs are Euclidean domains. In particular, they must be PIDs. Check this directly, as follows. Let $R$ be a DVR, and let $t\in R$ be an element such that $v(t)=1$. Prove that if $I\subseteq R$ is any nonzero ideal, then $I=(t^{k})$ for some $k\ge 1$.

##### Solution

---

### Problem 21

Prove that an integral domain is a PID if and only if it admits a Dedekind-Hasse valuation. (Hint: For the $\Rightarrow$ implication, adapt the argument in Proposition 2.8; for $\Leftarrow$, let $v(a)$ be the size of the multiset of irreducible factors of $a$.)

##### Solution

---

### Problem 22

Suppose $R\subseteq S$ is an inclusion of integral domains, and assume that $R$ is a PID. Let $a, b\in R$ and let $d\in R$ be a $gcd$ for $a$ and $b$ in $R$. Prove that $d$ is also a $gcd$ for $a$ and $b$ in $S$.

##### Solution

---

### Problem 23

Compute $d = gcd(5504227617645696, 2922476045110123)$. Further, find $a, b$ such that $d=5504227617645696a+2922476045110123b$.

##### Solution

---

### Problem 24

Prove that there are infinitely many prime integers. (Hint: Assume by contradiction that $p_{1},\dots,p_{N}$ is a complete list of all positive prime integers. What can you say about $p_{1}\cdots p_{N}+1$?)

##### Solution

---

### Problem 25

Variation on the theme of Euclid from Exercise 2.24: Let $f(x)\in\mathbb{Z}[x]$ be a nonconstant polynomial such that $f(0)=1$. Prove that infinitely many primes divide the numbers $f(n)$, as $n$ ranges in $\mathbb{Z}$. (If $p_{1},\dots,p_{N}$ were a complete list of primes dividing the numbers $f(n)$, what could you say about $f(p_{1}\cdots p_{N}x)$?) Once you are happy with this, show that the hypothesis $f(0)=1$ is unnecessary.

##### Solution

---