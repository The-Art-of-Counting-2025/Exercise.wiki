# Problem Statement

> (31) Finish the proof of Theorem 1.10.3

つまり、 $f \circ f^{-1}$ が恒等写像であることを示せ。

つまり、 Plüfer algorithm において　列→木→列　の変換が恒等写像になるということを示せ。

# Solution

by Nachia

列 $w _ 1\ldots w _ {n-2}$ に対して式 (1.10) に従って $l _ i$ を定めて木 $T$ を構築する。
この木に対して Plüfer algorithm を実行したときに $i$ 回目に取り除かれる頂点を $l _ i^{\prime}$ とする。

$T$ から頂点 $l _ 1,\ldots ,l _ {i-1}$ を順に削除した木において、 Plüfer algorithm の次のステップが削除する頂点 $l _ i^{\prime}$ が $l _ i$ に一致することを示す。

ここで、任意の頂点 $v$ の次数は、各辺の両端を集めた列 $l _ i\ldots l _ {n-2} l _ {n-1} l _ {n} w _ i\ldots w _ {n-2}$ に $v$ が現れる回数に等しい。

$v\in [n]-\lbrace l _ 1,\ldots ,l _ {i-1},w _ i,\ldots ,w _ {n-2} \rbrace$

$\iff$ $v$ は $l _ 1\ldots l _ {i-1}$ にも $w _ i,\ldots ,w _ {n-2}$ にも現れない、 $1$ 以上 $n$ 以下の整数である

$\iff$ $v$ は $l _ i\ldots l _ n w _ i,\ldots ,w _ {n-2}$ にちょうど $1$ 回現れる、 $1$ 以上 $n$ 以下の整数である（ $l _ 1\ldots l _ n$ は permutation であるため。）

$\iff$ $v$ は、 Plüfer algorithm で葉を $i-1$ 回取り除いた後の状態において、葉である

よって、 Plüfer algorithm で $i$ 回目に取り除かれる頂点は、この条件を満たす $v$ の最大値である。

つまり $l _ i^{\prime} = \max([n]-\lbrace l _ 1,\ldots ,l _ {i-1},w _ i,\ldots ,w _ {n-2} \rbrace)$ 。

よって $l _ i^{\prime} = l _ i$ 。

帰納法により、すべての $i$ ($1\leq i\leq n-2$) で $l _ i = l _ i^{\prime}$ 。

$T$ が辺 $l _ iw _ i$ をもつことから、 Plüfer algorithm で得られる列は $w _ 1\ldots w _ {n-2}$ となる。

よって、 $f \circ f^{-1}$ は恒等写像である。

