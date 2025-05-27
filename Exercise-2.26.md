## Statement 

Consider the sequence 𝑐(𝑛, 0), . . . , 𝑐(𝑛, 𝑛) of signless Stirling numbers of the first kind.

(a) Use Lemma 2.5.2 to prove that this sequence is log-concave. Hint: Try to con- struct 𝐷 with 𝑉 = Z2 such that the number of paths from (0, 0) to (𝑛, 𝑘) is 𝑐(𝑛, 𝑘). It will be helpful to use multiple, but distinguishable, arcs.

(b) Use Lemma 2.5.4 to show that, in fact, this is a PF sequence.

## Solution

(a) 頂点集合を $V = \lbrace {(x, y) \mid x \geq 0, y \geq 0, x, y \in \mathbb{Z}\rbrace}$ とし，各 $(x, y) \in V$ について， $(x, y)$ から $(x+1, y)$ に $x$ 本， $(x, y)$ から $(x+1, y+1)$ に $1$ 本の有向辺を張ったグラフを考える．
このとき，任意の $n, k$ で $c(n, k) = (n-1)c(n-1, k) + c(n-1, k-1)$ なので，任意の $n, k$ で $(0, i)$ から $(n, i+k)$ への有向パスの本数が $c(n, k)$ と一致する．
よって，交わらないパス $P_1 \colon (0, 0) \to (n, k), P_2 \colon (0, 1) \to (n, k+1)$ の組 $(P_1, P_2)$ の個数は，LGV公式から，
 $c(n, k)^2 - c(n, k-1)c(n, k+1)$ に等しい．その個数は非負なので，log-concave性が成り立つ．