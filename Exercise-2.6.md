# Problem Statement

![image](https://github.com/user-attachments/assets/c5b412d1-20c0-43da-b886-1af2a0f2c7d6)

# Solution
by 物理好き  

$n$ の素因数の重複を削除したものを $n'$ とする。また、このとき $n=tn'$ であったとする。  
$n$ を与えた時、 $\gcd(n,k)=1$ であることと $\gcd(n',k)=1$ であることとは同値なので、 $k\ {\rm mod}\ n'$ しか判定に影響しない。  
このことから、 $\phi(n) = t\phi(n')$ が言える。以上より、後は $n$ が square-free である場合の証明を行うことで題意が示される。

$n$ が square-free であるとし、これが $c$ 個の素因数を含むとする。このとき、 $n = p_1p_2 \dots p_c$ と書く。
$c=0$ ( すなわち $n=1$ )の時は自明。  
$c \le C$ である場合の成立を仮定し、 $c = C+1$ である場合の証明を行う。  
[Exercise 2.1](https://github.com/The-Art-of-Counting-2025/Exercise/wiki/Exercise-2.1) より、 $\phi$ は

$\displaystyle \phi(n) = n - \sum_{i} \frac{n}{p_i} + \sum_{i<j} \frac{n}{p_ip_j} - \sum_{i<j<k} \frac{n}{p_ip_jp_k} + \dots$

と書き換えられる。ここで、床関数は外せることに注意。  

右辺の分母に $p_c$ を含むかどうかを利用して整理すると、

$\displaystyle \phi(n) = p_c \left ( 1 - \frac{1}{p_c} \right ) \phi \left ( \frac{n}{p_c} \right )$

と整理される。というのも、分子を $1$ であると思って各項を比較すると $\phi ( \frac{n}{p_c} )$ の全ての項とそれらに $- \frac{1}{p_c}$ を掛けた項とが現れている。  

$\frac{n}{p_c}$ は素因数を $c-1$ 個しか含まず、 $\phi ( \frac{n}{p_c} )$ の場合は仮定より示されている。以上より、数学的帰納法から $n$ が square-free である場合は証明が完了した。

全ての事実を統合することにより、題意は示された。
