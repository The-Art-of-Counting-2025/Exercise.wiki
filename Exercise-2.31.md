## Statement

![image](https://github.com/user-attachments/assets/b6953183-886e-4c69-a7ca-2258d1abbb78)


## Solution (一部)

### (b) by Nachia

(i) $\mathrm{rank}\ QR \leq \mathrm{rank}\ Q\leq\min\lbrace n,m \rbrace = n\lt m$ より、 $\det QR = 0$

(ii)

$QR$ の $i$ 行 $j$ 列の要素は $\sum _ k q _ {i,k} r _ {k,j}$ である。

行列式を置換にわたる sum で書くと

$$\displaystyle \det QR = \sum _ {\tau\in P([n])}\mathrm{sgn}(\tau)\prod _ i \left(\sum _ k q _ {\tau _ i,k} r _ {k,i}\right)$$

分配法則で

$$\displaystyle \det QR = \sum _ {\tau\in P([n])}\mathrm{sgn}(\tau)\sum _ {\pi\in P(([n],m))} \prod _ i q _ {\tau _ i,\pi _ i} r _ {\pi _ i,i}$$

並べ替えて

$$\displaystyle \det QR = \sum _ {\pi\in P(([n],m))} \sum _ {\tau\in P([n])}\mathrm{sgn}(\tau) \prod _ i q _ {\tau _ i,\pi _ i}\prod _ i r _ {\pi _ i,i}$$

よって ( $\prod _ i r _ {\pi _ i,i}$ は $\tau$ によらないので)

$$\displaystyle \det QR = \sum _ {\pi\in P(([n],m))} \left( \det Q _ {\bullet,\pi} \right)\prod _ i r _ {\pi _ i,i}$$

(iii) つまり、まったく同じ列がある。列基本変形で全部 0 の行ができるので、 $\pi$ に同じ要素が 2 個以上含まれるなら $\det Q _ {\bullet,\pi}=0$ である。

(iv)

$\pi$ の要素が相異なるものだけ残すと、

$$\displaystyle \det QR = \sum _ {\pi\in P([n],m)} \left( \det Q _ {\bullet,\pi} \right)\prod _ i r _ {\pi _ i,i}$$

$$\displaystyle \det QR = \sum _ {\pi\in \binom{[n]}m} \sum _ {\tau\in P([m])} \left( \det Q _ {\bullet,\pi\circ \tau} \right)\prod _ i r _ {\tau _ { \pi _ i },i}$$

$$\displaystyle \det QR = \sum _ {\pi\in \binom{[n]}m} \sum _ {\tau\in P([m])} \det Q _ {\bullet,\pi}\mathrm{sgn}(\tau)\prod _ i r _ {\pi _ { \tau _ i },i}$$

$$\displaystyle \det QR = \sum _ {\pi\in \binom{[n]}m} \det Q _ {\bullet,\pi} \sum _ {\tau\in P([m])} \mathrm{sgn}(\tau)\prod _ i r _ {\pi _ { \tau _ i },i}$$

$$\displaystyle \det QR = \sum _ {\pi\in \binom{[n]}m} \det Q _ {\bullet,\pi} \det R _ {\pi,\bullet}$$