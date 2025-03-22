# Problem Statement
![image](https://github.com/user-attachments/assets/55202315-b84b-49eb-be1a-8b720f654a39)
# Solution
by りーふ

$n = k$ のときは自明．整数 $i \geq 2$ に対して $n = ik$ とし $i$ に関する帰納法を用いる．
Cor. 1.1.3より， 
```math
F_{n} = F_{(i-1)k + k} = F_{(i-1)k - 1}F_k + F_{(i-1)k}F_{k+1}
```
であり， $F_{(i-1)k}$ は帰納法の仮定から $F_k$ の倍数なので， $F_n$ も $F_k$ の倍数．