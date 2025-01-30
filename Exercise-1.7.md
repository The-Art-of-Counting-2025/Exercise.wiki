# Problem Statement

![image](https://github.com/user-attachments/assets/545278d7-4428-4efe-9b51-7106126132d0)

# Solution

by Nachia

(a) 

$\dbinom{n}{0} _ F=\dfrac{F ^ ! _ n}{F ^ ! _ 0F ^ ! _ n}=1$ 。

$\dbinom{n}{n} _ F=\dfrac{F ^ ! _ n}{F ^ ! _ n F ^ ! _ 0}=1$ 。

以降、 $0 \lt k \lt n$ とする。

Corollary 1.1.3. によると、 $F _ n=F _ {k}F _ {n-k+1}+F _ {k-1}F _ {n-k}$ 。

両辺に $\dfrac{F ^ ! _ {n-1}}{F ^ ! _ kF ^ ! _ {n-k}}$ を掛けると

$\dfrac{F _ nF ^ ! _ {n-1}}{F ^ ! _ kF ^ ! _ {n-k}}
=\dfrac{F _ {k}F ^ ! _ {n-1}}{F ^ ! _ kF ^ ! _ {n-k}} F _ {n-k+1}
+\dfrac{F _ {n-k}F ^ ! _ {n-1}}{F ^ ! _ kF ^ ! _ {n-k}} F _ {k-1}$

$\dfrac{F ^ ! _ {n}}{F ^ ! _ kF ^ ! _ {n-k}}
=\dfrac{F ^ ! _ {n-1}}{F ^ ! _ {k-1}F ^ ! _ {n-k}} F _ {n-k+1}
+\dfrac{F ^ ! _ {n-1}}{F ^ ! _ kF ^ ! _ {n-k-1}} F _ {k-1}$

$\dbinom{n}{k} _ F
=\dbinom{n-1}{k-1} _ F F _ {n-k+1}
+\dbinom{n-1}{k} _ F F _ {k-1}$

よって与式成立。

(b)

$k=0$ または $k=n$ のときは $1$ であるから明らかに整数である。

$0 \lt k \lt n$ の場合は $n$ に関する帰納法で示す。

* (a) の結果
* 帰納法による仮定より $\binom{n-1}{k-1} _ F$ と $\binom{n-1}{k} _ F$ は整数
* $0\leq n$ について $F _ n$ は整数である

より、 $\dbinom{n}{k} _ F$ は整数である。

(c)

(a) の漸化式を用いて構成する。 $\dbinom{n}{k} _ F$ の組合せ的解釈を $\mathcal{B} ^ F _ {n,k}$ と表す。

$\mathcal{B} ^ F _ {n,0}=\lbrace (n,0) \rbrace$ 、 $\mathcal{B} ^ F _ {n,n}=\lbrace (n,n) \rbrace$ とする。

$0 \lt k \lt n$ の場合は、

$\mathcal{B} ^ F _ {n,k}=
\left( \lbrace (n,k) \rbrace  \times \mathcal{B} ^ F _ {n-1,k-1} \times \mathcal{T} _ {n-k-2} \right)
\uplus
\left( \lbrace (n,k) \rbrace  \times \mathcal{B} ^ F _ {n-1,k} \times \mathcal{T} _ {k-2} \right)$

とする。
