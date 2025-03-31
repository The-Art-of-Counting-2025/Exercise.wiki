# Statement
Given $m \in P$, show that the sequence of Fibonacci numbers is periodic modulo $m$ ;
that is, there exists $p \in P$ such that
```math
F_{n+p} \equiv F_n \mod{m}
```
for all $n \geq 0$. 
The period modulo $m$ is the smallest $p$ such that this congruence holds.
Note that it is an open problem to find the period of the Fibonacci sequence for an arbitrary $m$.

# Solution
by りーふ

以下， $\equiv$ は $\pmod{m}$ とする．
```math
F_i \equiv F_j, F_{i+1} \equiv F_{j+1} \implies F_{i+2} = F_i + F_{i+1} \equiv F_j + F_{j+1} = F_{j+2} 
```
が成り立つ．
$(F_k \bmod m, F_{k+1} \bmod m)$ としてあり得るのは有限通りなので，ある $k, p$ が存在して， $F_k \equiv F_{k+p}, F_{k+1} \equiv F_{k+p+1}$ となる．
よって，任意の $i \geq k$ について $F_i \equiv F_{i+p}$ が成り立つことが（帰納法とかから）わかる．