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
\begin{eqnarray*}

\begin{vmatrix}
nI_{m-1} & -J_{m-1,n} \\
-J_{n,m-1} & mI_n \\
\end{vmatrix}
&=
\begin{vmatrix}
nI_{m-1} & -J_{m-1,n} & -1 \\
-J_{n-1,m-1} & mI_{n-1} & 0 \\
0 & 1 & 1 \\
\end{vmatrix} \\
&=
\begin{vmatrix}
nI_{m-1} & O_{m-1,n} & 0 \\
-J_{n-1,m-1} & mI_{n-1} & 0 \\
0 & 1 & 1 \\
\end{vmatrix} \\
&=
\begin{vmatrix}
nI_{m-1} & O_{m-1,n} & 0 \\
-J_{n-1,m-1} & mI_{n-1} & 0 \\
0 & 0 & 1 \\
\end{vmatrix} \\
&=
\begin{vmatrix}
nI_{m-1} & O_{m-1,n} & n \\
-J_{n-1,m-1} & mI_{n-1} & 1 \\
0 & 0 & 1 \\
\end{vmatrix} \\
&=
\begin{vmatrix}
nI_{m-1} & O_{m-1,n} & 0 \\
-J_{n-1,m-1} & mI_{n-1} & 1 \\
0 & 0 & 1 \\
\end{vmatrix} \\
&=
\begin{vmatrix}
nI_{m-1} & O_{m-1,n} & 0 \\
O_{n-1,m-1} & mI_{n-1} & 1 \\
0 & 0 & 1 \\
\end{vmatrix} \\
&=
n^{m-1}m^{n-1}


\end{eqnarray*}
```


---

by えすびて

行列式の導出までは yosswi414 さんの解答と同様

[ブロック行列の行列式に対する公式](https://manabitimes.jp/math/1203) より


```math
\begin{vmatrix}
nI_{m-1} & -J_{m-1,n} \\
-J_{n,m-1} & mI_n \\
\end{vmatrix}
= \begin{vmatrix}
nI_{m-1}  
\end{vmatrix}
 \begin{vmatrix}
mI_n -  J_{n,m-1}(nI_{m-1})^{-1} J_{m-1,n} 
\end{vmatrix} 
= n^{m-1} \begin{vmatrix}
mI_n - \frac{m-1}{n} \mathbb{v} \mathbb{v}^t
\end{vmatrix} 
```

ただし、 $\mathbb{v}$ はすべての要素が $1$ の $n$ 次元ベクトル

ここで、[Matrix determinant lemma](https://en.wikipedia.org/wiki/Matrix_determinant_lemma) より


```math
 \begin{vmatrix}
mI_n - \frac{m-1}{n} \mathbb{v} \mathbb{v}^t
\end{vmatrix} = (1-\frac{m-1}{nm} \mathbb{v}^t \mathbb{v}  )  \begin{vmatrix}
mI_n 
\end{vmatrix}= (1-\frac{m-1}{m}  )  \begin{vmatrix}
mI_n 
\end{vmatrix}
= \frac{1}{m}   \begin{vmatrix}
mI_n 
\end{vmatrix}
= m^{n-1}
```

よって、

```math
\# \mathscr{ST}(G) = n^{m-1}   m^{n-1}
```