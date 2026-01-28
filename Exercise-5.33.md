Nachia

## Problem Statement

<img width="743" height="85" alt="image" src="https://github.com/user-attachments/assets/f24b8c64-e41d-4381-918f-c1ab32ddd21a" />

Lemma 5.8.1

If $P$ is a lattice, then so is $P/\sim$ with $[x] ∨ [y] = [x ∨ y]$ for all $x, y ∈ P$ and
$[x] ∧ [y] = [x ∧ y]$ for all $[x], [y] ≠ [\hat{1}]$.

## Solution (a) $[x] ∨ [y] = [x ∨ y]$

* (1) $x$ , $y$ のどちらかが $c$ に等しい場合。

  一般性を失わずに $x=c$ とする。 $\hat{1}$ は明らかに $x,y$ upper bound である。 $x=c$ より、 upper bound としてあり得るものは $c,\hat{1}$ のみであり、 $c$ が upper bound となれば $x ∨ y=c$ 、ならなければ $x ∨ y=\hat{1}$ である。また、 $x=c$ だから $[x]=[c]=[\hat{1}]$ で、よって $[x] ∨ [y]=[\hat{1}]$ 。 よって $[x] ∨ [y] = [x ∨ y]$ が成立。

* (2) $x ∨ y\in \lbrace c, \hat{1} \rbrace$ かつ $x,y\neq c$

  本文で証明されている。

* (3) $x ∨ y\in P - \lbrace c, \hat{1} \rbrace$ かつ $x,y\neq c$

  $x,y\neq \hat{1}$ も成り立つので、 $x$ , $y$ , $x ∨ y$ のいずれも、 $c$ , $\hat{1}$ のいずれとも異なる。よって、 $[x]$ と $[y]$ は upper bound $[x ∨ y]$ をもつ。

  $[x ∨ y]\leq [z]$ を満たさない upper bound $[z]$ が存在すると仮定すると、 $[x ∨ y],[z]\neq [\hat{1}]$ より $x ∨ y \leq z$ を満たさずかつ $z$ は $x,y$ の upper bound となり、 $x ∨ y$ の性質に矛盾する。よって、 $[x] ∨ [y] = [x ∨ y]$ である。


## Solution (a) $[x] ∧ [y] = [x ∧ y]$ for all $[x], [y] ≠ [\hat{1}]$.

* $[x ∧ y] \leq [x]$
* $[x ∧ y] \leq [y]$
* $[c] \leq [x]$ かつ $[c] \leq [y]$ ならば、 $[c] \leq [x ∧ y]$ ( $[x ∧ y]$ が最小の lower bound ということ)

を確かめればよいが、 $[x], [y] ≠ [\hat{1}]$ (よって $[x ∧ y] \neq [\hat{1}]$ ) なので、 $[\hat{1}]$ が現れず、つまり関わる同値類はすべて 1 元集合。よってすべて $[]$ を外しても同値である。それで証明できる。

## Solution (b)

$P=\lbrace \hat{0}, c, d, \hat{1} \rbrace$ とし、 $c,d$ 間には関係 $\leq$ がないとする。これは $B _ 2$ と同型な Lattice である。

$[c] ∧ [d] = [\hat{1}] ∧ [d] = [d]$ であるが、 $c ∧ d = \hat{0}$ であるから、 $[c] ∧ [d] = [c ∧ d]$ が成立しない。
