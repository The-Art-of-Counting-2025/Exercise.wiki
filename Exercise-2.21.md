## 問題文
> $a_0, a_1, \cdots, a_n$ を正の実数からなる数列とする．これが log-concave であることと任意の $0 < k \leq l < n$ について $a_k a_l \geq a_{k - 1} a_{l + 1}$ が成立することが同値であることを示してください．

### 解答
log-concave は任意の $0 < i < n$ について $a_i^2 \geq a_{i - 1} a_{i + 1}$ が成立すること．よって， $\leftarrow$ は $k = l$ のときを考えれば示せる． $\rightarrow$ を考える．

まず log-concave より $\frac{a_i}{a_i - 1} \geq \frac{a_{i + 1}}{a_i}$ となる．よって $b_i = \frac{a_{i + 1}}{a_i}$ として $b$ は広義単調減少．また， $a_k a_l \geq a_{k - 1} a_{l + 1}$ は $\frac{a_k}{a_{k - 1}} \geq \frac{a_{l + 1}}{a_l}$ となる．これは $b_{k - 1} \geq b_l$ と書き直せる．これと $b$ は広義単調減少より示される．

by Mitsubachi