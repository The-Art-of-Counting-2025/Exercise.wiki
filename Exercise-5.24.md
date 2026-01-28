# Problem Statement

<img width="730" height="265" alt="image" src="https://github.com/user-attachments/assets/bd97be98-1d55-438c-8152-a99051368c8b" />
<img width="837" height="193" alt="image" src="https://github.com/user-attachments/assets/eb076c3a-0b9c-4e92-87df-47e0537cc483" />

# Solution
物理好き

(a) Hint 通り、 $1/n,2/n,\dots,n/n$ の中に、完全に約分した際に全ての $d|n$ について分母が $d$ である要素の数が $\phi(d)$ 個あることを示す。  
当然、分母が $n$ の約数でないような分母の分数は存在しない。  
また、全ての約数 $d$ について $1/d,2/d,\dots,d/d$ のうち既約分数であるもの (総数は $\phi(d)$ 個) を考えて分母分子を共に $n/d$ 倍(これは整数である)することを考えると、それらが全て $n$ 個の分数の中に含まれることが分かる。  
以上より、 double counting 論法が成立し証明が完了した。 (こんなんでいいのか?)

(b) [メビウス反転](https://ja.wikipedia.org/wiki/%E3%83%A1%E3%83%93%E3%82%A6%E3%82%B9%E3%81%AE%E5%8F%8D%E8%BB%A2%E5%85%AC%E5%BC%8F)を利用する。  
古典的な反転公式を利用すると $n = \sum_{d|n} \phi(d)$ が成り立つ時 $\phi(n) = \sum_{d|n} \mu(d)\frac{n}{d}$ が成り立つ。  
$\mu(d)$ は square-free な $d$ に対して素因数が奇数個なら $-1$ 、偶数個なら $1$ である。  
あとは $\sum_{d|n} \mu(d)\frac{n}{d} = n \prod_{p|n} (1 - \frac{1}{p})$ を示せばよい。  

$n=1$ の場合は自明  
$n$ の場合での成立を仮定し、全ての素数 $p$ について $np$ の場合での成立を示せば ok  
$n$ が $p$ の倍数である場合、左辺右辺が共に単に $p$ 倍されるだけであることが分かる。  
$n$ が $p$ の倍数でない場合、左辺の $d|p$ なる項が新しく生える。  
この時、「元の $n$ に対する左辺の項の和」「左辺の $d|p$ なる項の和」「左辺の $d|p$ でない項の和」の比を考えると、 $1:-1:p$ であることが分かる。  
よって、 $n \rightarrow np$ になる際、値が $p-1$ 倍される。これはまさに右辺で起きた変化と一致するので、等式が示された。