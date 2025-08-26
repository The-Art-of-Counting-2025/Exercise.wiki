# Statement

<img width="803" height="130" alt="image" src="https://github.com/user-attachments/assets/cb97ff9d-6caa-4afc-a054-5e55c1aaf72d" />

# Solution 
## by えすびて

(a)

$F_{-1}+F_0=F_1$ より $F_{-1}=F_1$ 。また、 $F_{-2}+F_{-1}=F_0$ より $F_{-2}=-1=-F_2$ なので、 $n=-1, -2$ に対しては与式を満たす。

$k$ を $2$ 以上の整数として、 $n$  が $-k$ の時に与式を満たすとすると、

$F_{-k-1}+F_{-k}=F_{-k+1}$ より

$F_{-k-1}=F_{-k+1}-F_{-k}=(-1)^{k-2}F_{k-1}+(-1)^{k-2}F_{k}=(-1)^{k}F_{k+1}$

なので、 $n=-k-1$ の場合にも与式が成り立つ。よって数学的帰納法によってすべての $n<0$ について与式が成り立つ。

(b)

* (a) を用いた導出

$n \ge 0$ に対する $F_n$ の母関数は $f(x)=\frac{x}{1-x-x^2}$ である。

$n \lt 0$  に対する $F_n$ の母関数 $g(x)$ は、 $F_0=0$ に注意すると

```math
\begin{eqnarray*}
g(x):=\sum_{k \ge 1} F_{-k} x^k &= \sum_{k \ge 1} (-1)^{k+1} F_{k} x^k \\
&=-\sum_{k \ge 0} F_{k} (-x)^{k} \\
&=-f(-x) \\
&=\frac{x}{1+x-x^2} \\
\end{eqnarray*}
```

* Theorem 3.9.1 を用いた導出

$f(x)$ は $p(x):=x$ と $q(x):=1-x-x^2$ を用いて $f(x)=\frac{p(x)}{q(x)}$ とあらわせる。この時、 $\deg(p)\le\deg(q)=2$ である。
よって Theorem 3.9.1を適用すると

```math
\begin{eqnarray*}
g(x) &= -f(\frac{1}{x}) \\
&= -\frac{x^2p(\frac{1}{x})}{x^2q(\frac{1}{x})} \\
&= -\frac{x^2\frac{1}{x}}{x^2(1-\frac{1}{x}-\frac{1}{x^2})} \\
&= -\frac{x}{x^2-x-1} \\
&= \frac{x}{1+x-x^2} \\
\end{eqnarray*}
```

となり、上で求めた結果と一致する