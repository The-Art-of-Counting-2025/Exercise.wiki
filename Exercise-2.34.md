# Problem Statement

![image](https://github.com/user-attachments/assets/1945adae-80de-451b-8514-cb04df849669)


# Solution
by yosswi414

まず、 $K_{m,n}$ のラプラシアンは
```math
L(K_{m,n}) = \begin{pmatrix}
nI_m & -J_{m,n} \\
-J_{n,m} & mI_n \\
\end{pmatrix}
```
である。 行列木定理 (Theorem 2.6.4) より $`\# \mathscr{ST}(G) = \mathscr{l}_{\hat{i},\hat{j}} \ (\forall i,j\in[m+n])`$ なので、
```math
\# \mathscr{ST}(G) = \mathscr{l}_{\hat{1},\hat{1}} = \begin{vmatrix}
nI_{m-1} & -J_{m-1,n} \\
-J_{n,m-1} & mI_n \\
\end{vmatrix}
```
を計算すればよい。

```math
\begin{vmatrix}
nI_{m-1} & -J_{m-1,n} \\
-J_{n,m-1} & mI_n \\
\end{vmatrix}
\to
\begin{vmatrix}
nI_{m-1} & -J_{m-1,n} \\
-J_{n-1,m-1} & mI_{n-1,n} \\
{\mathbf{0}_{m-1}}^T & {\mathbf{1}_n}^T \\
\end{vmatrix}
\to
\begin{vmatrix}
nI_{m-1} & -J_{m-1,n-1} & {\mathbf{0}_{m-1}} \\
-J_{n-1,m-1} & mI_{n-1} & \mathbf{1}_{n-1} \\
{\mathbf{0}_{m-1}}^T & {\mathbf{1}_{n-1}}^T & n \\
\end{vmatrix}
```

(けいさんちゅう)