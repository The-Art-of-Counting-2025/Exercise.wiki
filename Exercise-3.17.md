# Problem Statement

![](https://github.com/user-attachments/assets/9d7805bb-580b-45cf-9e31-62c57d489365)

# Solution
by 物理好き  
自然数全体の集合を $N$ 、平方数全体の集合を $S$ とすると  
$\displaystyle a_n = [x^n] \prod_{k \in N, k \notin S} \frac{1}{(1-x^k)}$  
$\displaystyle b_n = [x^n] \prod_{k \in N} \frac{(1-x^{k \times k})}{(1-x^k)}$  
$b_n$ 側の分母に含まれる $(1-x^k)$ について、 $k$ が平方数である場合、またその時に限りそのような項は分子によってキャンセルされる。  
このことから、 2 つの母関数が等しいことが示された。