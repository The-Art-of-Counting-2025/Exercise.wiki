# Problem Statement
![image](https://github.com/user-attachments/assets/86f06c8d-a0a5-43fd-b3aa-75e130a37880)

# Solution
by えすびて

$n=1\text{の時、}L_1=1=0+1=F_0+F_2\text{より与式は成り立つ。}$
$n=2\text{の時、}L_2=3=1+2=F_1+F_3\text{より与式は成り立つ。}$
$n\text{が}2\text{以上の時、}k\leq n\text{なるすべての}k\text{について与式が成り立つとすると}$



```math
\begin{eqnarray*}
L_{n+1}&=L_n+L_{n-1}\\
&=F_{n-1}+F_{n+1}+F_{n-2}+F_n\\
&=F_{n}+F_{n+2}\\
\end{eqnarray*}
```


$\text{より}n+1\text{の場合についても成り立つ。よって数学的帰納法によりすべての}n\text{について与式が成り立つ。}$
```