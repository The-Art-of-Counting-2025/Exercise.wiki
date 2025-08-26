## Statement

<img width="807" height="322" alt="image" src="https://github.com/user-attachments/assets/7dc2dd0c-5bd9-4313-9da8-2727156e834f" />

## 説明

* $f(x)\in \mathbb{C}\lbrack\lbrack x\rbrack\rbrack$ に対して、ある $g(x)\in \mathbb{C}\lbrack\lbrack x\rbrack\rbrack$ が $f(x)=g(x)^2$ を満たすとき、 $f(x)$ は**平方根**を持つという。

(a) : $\mathrm{mdeg}\ f(x)$ が偶数 $\iff$ $f(x)$ は平方根をもつ。

(b) : 以下の FPS の等式を示せ。

$$(1+x)^{1/2} = \sum_{k\geq 0}\binom{1/2}{k}x^k.$$

(c) : 以下の FPS の等式を示せ。

$$(e^x)^{1/2} = \sum_{k\geq 0} \frac{x^k}{2^kk!}.$$

(d) : (a～c) を一般化せよ。すなわち、"平方根"の部分を任意の素数 $m$ に対して $m$ 乗根に置き換えて同じことをやれ。

## Solution

### (a) ←

$g(x)\neq 0$ である限り $\mathrm{mdeg}\ f(x)=2\cdot \mathrm{mdeg}\ g(x)$ が成り立つから、 $\mathrm{mdeg}\ f(x)=2$ は偶数。

### (a) →

$\mathrm{mdeg}\ f(x)=0$ の場合の平方根の存在さえ示されれば、それ以外の場合には、 $\mathrm{mdeg}\ f(x)=k$ とおいて $g(x)=x^{k/2}(f(x)/x^k)^{1/2}$ である。

$\mathrm{mdeg}\ f(x)=0$ の場合の平方根の存在を示す。 $f(x)=g(x)^2$ を満たす $g(x)$ を低次の項から順に計算できる。（ここで $\lbrack x^k\rbrack f(x)$ を $f _ k$ と略記する。）

まず、 $g _ 0={f _ 0}^{1/2}$ とする。( $\mathbb{C}$ 係数なので常に存在する。)

次に、 $0\leq k$ に対して $g _ {k+1}$ の値を以下の通りに導出する。

$$f(x)=g(x)^2$$
$$f'(x)=2g(x)g'(x)$$
$$\lbrack x^k\rbrack f'(x)=\lbrack x^k\rbrack 2g(x)g'(x)$$
$$(k+1)f _ {k+1}=2\sum _ {i=0}^{k} (k-i+1)g _ {i} g _ {k-i+1}$$
$$\frac{1}{2}(k+1)f _ {k+1}=\sum _ {i=0}^{k} (k-i+1)g _ {i} g _ {k-i+1}$$
$$\frac{1}{2}(k+1)f _ {k+1}-\sum _ {i=1}^{k} (k-i+1)g _ {i} g _ {k-i+1}=(k+1)g _ {k+1}g _ 0$$
$$\frac{1}{(k+1)g _ 0}\left( \frac{1}{2}(k+1)f _ {k+1}-\sum _ {i=1}^{k} (k-i+1)g _ {i} g _ {k-i+1} \right)=g _ {k+1}$$

左辺は $f$ の係数と $g$ の $k$ 次以下の係数のみからなる。

### (b)

$f(x)=1+x$ とする。

$$ f'(x)= 2g(x)g'(x)$$

両辺に $g(x)$ を掛けて

$$ f'(x)g(x)= 2g(x)^2g'(x)$$

$f(x)=g(x)^2$ で代入して

$$ f'(x)g(x)= 2f(x)g'(x)$$

$$ \frac{1}{2} f'(x)g(x)= f(x)g'(x)$$

$$ \lbrack x^k\rbrack \frac{1}{2}f'(x)g(x)= \lbrack x^k\rbrack f(x)g'(x)$$

$f(x)=1+x$ , $f'(x)=1$ とすると、

$$ \frac{1}{2}g _ k= kg _ k + (k+1)g _ {k+1}$$

$$ g _ {k+1}= \frac{\frac{1}{2}-k}{k+1} g _ k$$

$k$ について数学的帰納法を使うと、帰納法の仮定により、

$$ g _ {k+1}= \frac{\frac{1}{2}-k}{k+1}\binom{1/2}{k}$$

よって

$$ g _ {k+1}= \binom{1/2}{k+1}$$

よって題意成立。

### (c)

まず $(e^x)^2=e^{2x}$ を示す。

$$\lbrack x^n\rbrack (e^x)^2=\sum _ {k=0}^{n}\frac{1}{k!}\frac{1}{(n-k)!}=\sum _ {k=0}^{n}\frac{1}{n!}\binom{n}{k}=\frac{2^n}{n!}=\lbrack x^n\rbrack e^{2x}$$

$(e^x)^2=e^{2x}$ の $x$ を $x/2$ で置き換えることにより、 $(e^{x/2})^2=e^{x}$ である。従って、

$$(e^{x})^{1/2}=e^{x/2}=\sum _ {k\geq 0}\frac{x^k}{2^kk!}$$

### (d)-(a)

次数の条件は自明。 $\mathrm{mdeg}=0$ のときは $f'(x)=mg(x)^{m-1}g'(x)$ によって漸化式を得る。

### (d)-(b)

$$ \lbrack x^k\rbrack \frac{1}{m}f'(x)g(x)= \lbrack x^k\rbrack f(x)g'(x)$$

より同様にすれば

$$ g _ {k+1}= \binom{1/m}{k+1}$$

を得る。

### (d)-(c)

二項定理を繰り返し用いれば $(e^x)^m=e^{mx}$ を示すことができるので、


$$(e^{x})^{1/m}= e^{x/m}=\sum _ {k\geq 0}\frac{x^k}{m^kk!}$$
