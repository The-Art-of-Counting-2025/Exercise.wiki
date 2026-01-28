りーふ

# 問題
(a) let $L$ be a finite lattice with atom set $\mathcal{A}$.
Show that if $\bigvee \mathcal{A} \neq \hat{1}$, then $\mu(L) = 0$.

(b) Use the Crosscut Theorem (Theorem 5.8.4) to rederivate the formula for $\mu(D_n)$.

# 解答
(a)

$r \coloneqq \bigvee \mathcal{A}$ とする．
任意の $x \in L$ について「 $x \not\leq r$ ならば $\mu(x) = 0$ 」が成り立つことを言えば良い
（これを $x \coloneqq \hat{1}$ に適用して所望の結果 $\mu(L) = \mu(\hat{1}) = 0$ を得る）．
$\hat{0}$ から $x$ への極大鎖の長さに関する帰納法で示す．

まず，メビウス関数の定義より，
```math
\mu(x) = - \sum_{y < x} \mu(y) = - \sum_{\substack{y < x,\\ y \leq r}} \mu(y) - \sum_{\substack{y < x,\\ y \not\leq r}} \mu(y).
```
第二項は帰納法の仮定より $0$ なので，
```math
\mu(x) = - \sum_{\substack{y < x,\\ y \leq r}} \mu(y).
```
$x \not\leq r$ より $(x \land r) < x$ であるので，「 $y < x$ かつ $y \leq r$ 」と $y \leq (x \land r)$ は同値である．
よって，
```math
\mu(x)  = - \sum_{y \leq (x \land r)} \mu(y).
```
ここで， $x \land r \neq \hat{0}$ である．
なぜなら， $x \not\leq r$ なので $x$ は $\hat{0}$ でもatomではないが，
$x$ がatomではないので， $a \leq x$ となるatom $a$ が存在して， $a \leq (x \land r)$ となるからである．
よって，メビウス関数の定義より 
$\sum_{y \leq (x \land r)} \mu(y) = 0$ であるから，所望の結果 $\mu(x) = 0$ を得る.

(b)
Crosscut Theoremにおいて crosscut $K$ として $n$ のすべての素因数からなる集合をとると，
```math
\mu(\hat{1}) = \sum_{\substack{\bigvee B = \hat{1},\\ \bigwedge B = \hat{0}}} (-1)^{\#B}.
```
$\bigvee B = \hat{1}$ かつ $\bigwedge B = \hat{0}}$ 

