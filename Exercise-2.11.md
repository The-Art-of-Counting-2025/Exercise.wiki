## Statement

$S\cup T=\emptyset$ として、順列 $\pi\in P(S)$ と $\sigma \in P(T)$ を考える。
$\pi$ と $\sigma$ の shuffle (変な記号のやつ) を次で定義：

$\pi\ {\tiny\text{shuffle}}\ \sigma=\lbrace \tau\in P(S\uplus T)\mid\pi \text{ and }\sigma\text{ は }\tau\text{ の部分列 }\rbrace$

例えば、 $31{\tiny\text{shuffle}}24=\lbrace 3124,3214,3241,2314,2341,2431\rbrace$ である。

順列の線形結合を、それらがベクトルであるのと同様にしてとる。例えば

$6(3124)-7(3241)-9(3124)+(3241)=-3(3124)-6(3241)$

そして、順列の集合は、その要素の係数をすべて $1$ として総和をとったものを表す。すると、次のように書く：

$31\ {\tiny\text{shuffle}}\ 24=3124+3214+3241+2314+2341+2431$

そしてこのとき、 $31\ {\tiny\text{shuffle}}\ 24$ が集合を表すか和を表すのかは、文脈で区別するとする。

次式を証明せよ：

![image](https://github.com/user-attachments/assets/c6ab7fa5-6ec9-4d74-b6c4-543edb8d9a04)

ここで、総和は $w _ 1\cdot w _ 2\cdot\ldots\cdot w _ k =12\ldots n$ なる連結全体をわたるものとする。例えば、 $n=3$ のとき、連結全体は $123=1\cdot 2\cdot 3=1\cdot 23=12\cdot 3=123$ である。


Hint : $w _ 1\ {\tiny\text{shuffle}}\ \cdots \ {\tiny\text{shuffle}}\ w _ k$ に含まれる順列 $v$ を考え、次の (i) (ii) を満たす最大の $j\geq 0$ をとる。

(i) $|w _ 1|=|w _ 2|=\ldots =|w _ j|=1$ (このとき $w _ i=i$ である)

(ii) $j\ldots 21$ は $v$ の部分列である。

$v$ 内における $j$ と $j+1$ の位置関係を使って、 merge/split を行い、異なる符号をもつ shuffle として再度 $v$ が現れる場合を見つけよ。

