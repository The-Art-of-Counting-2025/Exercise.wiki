りーふ
# Problem Statement
Prove for the $𝑛$-cycle that
$P(C_n; t) = (t-1)^n + (-1)^n(t-1)$
in two ways: using deletion-contraction and using NBC sets.

# Solution
(deletion-contraction)
$n$に関する帰納法． $n = 2$ のときは $2$ 頂点を異なる色で塗る方法の個数なので， $P(C_2; t) = t(t-1) = (t-1)^2+(t-1) = (t-1)^2 + (-1)^2(t-1)$ でOK．
$n \geq 3$ のとき，deletion-contraction lemma より
```math
P(C_n; t) = P(L_n; t) - P(C_{n-1}; t) = t(t-1)^{n-1} - P(C_{n-1}; t)．
```
ただし， $L_n$ は $n$ 頂点のパスグラフ．
帰納法の仮定より，
```math
\begin{aligned}
P(C_n; t) &= t(t-1)^{n-1} - P(C_{n-1}; t) \\
&= t(t-1)^{n-1} - ((t-1)^{n-1} + (-1)^{n-1}(t-1))\\
&= (t-1)^n + (-1)^n(t-1).\\
\end{aligned}
```

(NBC)
辺をtotal orderの昇順に $e_1, e_2, \ldots, e_n$ とすると，唯一のbroken circuitは $\lbrace e_2, \ldots, e_n\rbrace$ ．
よって，
```math
\mathrm{nbc}_k(C_n) =
\begin{cases}
0 &(k = n)\\
n-1  &(k = n-1)\\
\binom{n}{k} &(k \leq n-2).
\end{cases}
```
Theorem 3.8.5より，
```math
\begin{aligned}
P(C_n; t) &= \sum_{k = 0}^n(-1)^k \mathrm{nbc}_k(C_n)t^{n-k}\\
&= \sum_{k = 0}^{n-2}(-1)^k \binom{n}{k}t^{n-k} + (-1)^{n-1}(n-1)t\\
&= \sum_{k = 0}^n(-1)^k \binom{n}{k}t^{n-k} - ((-1)^{n-1}nt + (-1)^n)) + (-1)^{n-1}(n-1)t\\
&= (t-1)^n + (-1)^n(nt-1) - (-1)^n(n-1)t\\
&= (t-1)^n + (-1)^n(t-1).
\end{aligned}
```


