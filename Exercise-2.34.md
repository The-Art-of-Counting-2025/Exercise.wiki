# Problem Statement

![image](https://github.com/user-attachments/assets/1945adae-80de-451b-8514-cb04df849669)


# Solution
by yosswi414

まず、$K_{m,n}$ のラプラシアンは
```math
L(K_{m,n}) = \begin{pmatrix}
-nI_m & -J_{m,n} \\
-J_{n,m} & -mI_n \\
\end{pmatrix}
```
である。 行列木定理 (Theorem 2.6.4) より、
```math
\# \mathscr{ST}(G) = \mathscr{l}_{\hat{i},\hat{j}} \quad (\forall i,j)
```
なので、
```math
\# \mathscr{ST}(G) = \mathscr{l}_{\hat{1},\hat{1}} = \begin{vmatrix}
-nI_{m-1} & -J_{m-1,n} \\
-J_{n,m-1} & -mI_n \\
\end{vmatrix}
```
を計算すればよい。