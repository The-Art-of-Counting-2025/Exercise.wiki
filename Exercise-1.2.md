# Problem Statement
![image](https://github.com/user-attachments/assets/55202315-b84b-49eb-be1a-8b720f654a39)
# Solution
by りーふ

$k = n$ のときは自明．ある整数 $i \geq 2$ で $n = ik$ とすると，
Cor. 1.1.3より， 
```math
F_{n} = F_{(i-1)k + ik} = F_{(i-1)k - 1}F_k + F_kF_{k+1} = (F_{(i-1)k - 1} + F_{k+1})F_k
```
なので，
 $F_n$ は $F_k$ の倍数．