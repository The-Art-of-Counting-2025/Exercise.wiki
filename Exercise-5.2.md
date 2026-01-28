# 問題

Prove Proposition 5.1.1.

<img width="888" height="370" alt="image" src="https://github.com/user-attachments/assets/1d31b46b-f7b5-4593-91a1-94c1286cd289" />

# 解答

(えすびて)

* $C_n$ は長さ $n$ の chain であり、大小関係は各ノードの番号に対して（通常の整数と同様に）定義される。この定義から明らかに $\hat{0}=0, \hat{1}=n$である
* $B_n$ は $[n]$ の部分集合全体からなるposetであり、 $b_1, b_2 \in B_n$ に対して $b_1 \leq b_2 \iff b_1 \subseteq b_2$ である。この定義から明らかに $\hat{0}=\phi, \hat{1} = [n]$ である
* $D_n$ は $n$ の約数全体からなる poset であり、 $d_1, d_2 \in D_n$ に対して $d_1 \leq d_2 \iff d_1 \mid d_2$ である。この定義から明らかに $\hat{0}=1, \hat{1}=n$ である
* $\Pi_n$ は $n$ の分割全体からなる poset であり、 $p_1, p_2 \in \Pi_n$ に対して $p_1 \leq p_2 \iff \forall p' \in p_1,\ \exists p'' \in p_2 \text{ such that } p' \subseteq p''$  である。この定義から明らかに $\hat{0}={1/2/.../n}, \hat{1}=[n]$ である
* $Y$ は整数のパーティション全体の集合からなる poset であり、 $y_1, y_2 \in Y$ に対して $y_1$ が $y_2$ の (対応するヤング図形の) containment である時 $y_1 \leq y_2$ である。本書では 0 に対応するパーティションを $\phi$ として定義しているため、 $\hat{0} = \phi$ であり、また任意のパーティションに対するヤング図形にはcontainment となるヤング図形が存在するため $\hat{1}$ は存在しない
* $K_n$: 
* $\mathfrak{S}$ は順列全体からなるposet であり、 $s_1, s_2 \in \mathfrak{S}$ に対して $s_1$ が $s_2$ のパターンである時 $s_1 \leq s_2$ である。よって $\hat{0} = \phi$ である。また、ここでこの poset は無限の要素を持ち、長さ n の順列をパターンとして持つ順列は必ず長さ n+1 以上である必要があるため $\hat{1}$ は存在しない
* $L(V)$ :