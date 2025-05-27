# Problem Statement

![image](https://github.com/user-attachments/assets/19f4c5d2-92e7-4d1e-b8ee-84e730d1ab27)

# Solution
by 物理好き  
https://proofwiki.org/wiki/Number_of_Multiples_less_than_Given_Number より、正整数 $n,m$ が与えられた時 $n$ 以下の整数であって $m$ で割り切れるものは $\left \lfloor \frac{n}{m} \right \rfloor$ である。  

包除原理の式を再確認する。  
![image](https://github.com/user-attachments/assets/ac33e582-86bf-4a6b-8f21-a4fa0e17728f)

ここで、 $S$ を $n$ 以下の整数全体の集合、 $S_i$ を $p_i$ で割り切れる $n$ 以下の整数全体の集合とする。  
ここで、 $x$ と $y$ が互いに素である時 $x$ と $y$ の双方で割り切れることと $xy$ で割り切れることとが同値であることに注意すると、包除原理の式の各項をそのまま問題文中の式に書き換えることができる。よって題意は示された。