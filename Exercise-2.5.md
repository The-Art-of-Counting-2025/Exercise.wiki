## Problem Statement
Prove $D(n) = nD(n) + (-1)^n$.

## Solution
```math
\begin{aligned}
D(n)
&= n!\sum_{i = 0}^n \frac{(-1)^i}{i!}\\
&= n! \left(\sum_{i = 0}^{n-1} \frac{(-1)^i}{i!} + \frac{(-1)^n}{n!} \right)\\
&= n! \left(\sum_{i = 0}^{n-1} \frac{(-1)^i}{i!} \right) + (-1)^n\\
&= n\cdot (n-1)! \left(\sum_{i = 0}^{n-1} \frac{(-1)^i}{i!} \right) + (-1)^n\\
&= nD(n) + (-1)^n.
\end{aligned}
```