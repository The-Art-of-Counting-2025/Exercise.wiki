## Statement

> Prove the equivalence of (a) and (d) in Theorem 1.10.2. Hint: Use Lemma 1.9.1(b)

## Solution

by Nachia

### (a) $\implies$ (d)

Lemma 1.9.1 (a) より、 connected $\implies$ $u$ から $v$ への path が存在する。

Lemma 1.9.1 (b) の対偶より、 acyclic $\implies$ $u$ から $v$ への path は高々 $1$ 個である。

よって、 (a) $\implies$ (d)

### (d) $\implies$ (a)

path は walk なので、任意の $u$ , $v$ の間の path が存在するならば connected である。したがって (d) $\implies$ connected である。

もし cycle $v _ 1, v _ 2,\ldots , v _ l$ が存在すれば $v _ 1, v _ 2$ の間の path が $2$ 個とれるので、背理法より (d) $\implies$ acyclic である。

よって、 (d) $\implies$ (a)