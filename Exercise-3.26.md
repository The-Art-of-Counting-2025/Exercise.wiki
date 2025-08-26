りーふ
# Problem Statement
Prove for the $𝑛$-cycle that
$P(C_n; t) = (t-1)^n + (-1)^n(t-1)$
in two ways: using deletion-contraction and using NBC sets.

# Solution
(deletion-contraction)
$n$に関する帰納法．$n = 2$のときは$2$頂点を異なる色で塗る方法の個数なので，$P(C_2; t) = t(t-1) = (t-1)^2+(t-1) = (t-1)^2 + (-1)^2(t-1)$でOK．
$n \geq 3$のとき，deletion-contraction lemma より
```math
P(C_n; t) = P(L_n; t) - P(C_{n-1}; t) = t(t-1)^{n-1} - P(C_{n-1}; t)．
```
ただし，$L_n$は$n$頂点のパスグラフ．
帰納法の仮定より，
```math
\begin{aligned}
(C_n; t) &= t(t-1)^{n-1} - P(C_{n-1}; t) \\
&= t(t-1)^{n-1} - ((t-1)^{n-1} + (-1)^{n-1}(t-1))\\
&= (t-1)^n + (-1)^n(t-1).\\
\end{aligned}
```




