![image](https://github.com/user-attachments/assets/7f863820-f9c4-45b7-a303-9f643e5e389d)

# Problem Statement

The _main diagonal_ of a Young diagram is the set of squares starting with the one at the top left and moving diagonally right and down.  So in Figure 1.5, the main diagonal of $\lambda$ consists of two squares.  Prove the following.

(a) If $\lambda$ is self-conjugate as defined in the previous exercise, then $|\lambda| \equiv d (\mathop{\mathrm{mod}} 2)$ where $d$ is the length (number of squares) of the main diagonal.

(b) Let $p_d(n)$ be the number of partitions of $n$ whose diagonal has length $d$.  Then
```math
p_d(n) = \sum_{m\geq 0} p(m, d)p(n-m-d^2, d).
```

![image](https://github.com/user-attachments/assets/be70f1b4-7994-4cc0-b7a7-36dec0a5e233)

# 問題文訳

ヤング図形の主対角成分 (main diagonal) を、(English notation で) 最も左上の四角から始めて右下に向かって対角線を辿って通るタイルの集合とする。
例として、Figure 1.5 では $\lambda$ の主対角成分はタイル $2$ 個からなる。次を示せ。

(a) $\lambda$ が自己随伴 (i.e. $\lambda^t = \lambda$) ならば $|\lambda| \equiv d \mod 2$ である。ただし、 $d$ は主対角成分の長さ (= タイルの枚数) である。

(b) $p_d(n)$ をそのヤング図形の主対角成分の長さが $d$ であるような $n$ の分割の数とする。このとき、
```math
p_d(n) = \sum_{m\geq 0} p(m, d)p(n-m-d^2, d).
```

# Solution

By yosswi414

(a) 自己随伴なヤング図形は主対角線の両側の図形が同じなので、非対角成分のタイルの合計枚数は偶数となる。よって、主対角成分のタイルの枚数と全体のタイルの枚数の偶奇は一致する。

(b) $\lambda$ の主対角成分の長さが $d$ であるとき、縦横 $d$ 枚に敷き詰めたタイルが必ず $\lambda$ に含まれ、残りのタイルはこの $d\times d$ の正方形の右側と下側にのみ存在する。このうち右側のタイルが $m$ 枚であるとき、全体 $n$ 枚から正方形分 $d^2$ 枚と右側のタイル $m$ 枚分を除いた $n-m-d^2$ 枚が下側のタイルの枚数となる。右側と下側のタイルの置き方はそれぞれ大きさ $m$, $n-m-d^2$, 幅 $d$ のヤング図形状に限るので、合わせて $p(m, d)\cdot p(n-m-d^2, d)$ 通り。 $m$ について和を取れば、与式を得る。

![image](https://github.com/user-attachments/assets/65ccdb00-7155-4430-a26a-99eb6a670bf1)

