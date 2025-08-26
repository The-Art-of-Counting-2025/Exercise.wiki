# Problem Statement

![](https://github.com/user-attachments/assets/5775c59c-2793-4fb8-b1c6-f1dfb35469c5)

# Solution
by 物理好き  
自然数全体の集合を $N$ 、 $m$ の倍数全体の集合を $S$ とすると  
$\displaystyle 1 個目 = [x^n] \prod_{k \in N} \frac{(1-x^{k \times m})}{(1-x^k)}$  
$\displaystyle 2 個目 = [x^n] \prod_{k \in N, k \notin S} \frac{1}{(1-x^k)}$  
$b_n$ 側の分母に含まれる $(1-x^k)$ について、 $k$ が $m$ の倍数である場合、またその時に限りそのような項は分子によってキャンセルされる。  
このことから、 2 つの母関数が等しいことが示された。