## Statement

<img width="778" height="230" alt="image" src="https://github.com/user-attachments/assets/74eb2fe7-4db5-42f9-b314-00e38e588e25" />

## Theorem 3.2.4

$$\prod _ {k=0}^{n-1}(1+q^kt)=\sum _ {k=0}^n q^\binom{k}{2}\binom {n}{k} _ qt^k$$

## (a) integer partition

左辺の $t^iq^j$ の係数は、 $0$ から $n-1$ までの整数から相異なる $i$ 個を総和が $j$ になるように選ぶ方法の個数を表す。

Theorem 3.2.5 によると、 $\binom {n}{k} _ q$ の $q^j$ の係数は、 $0$ から $n-k$ までの整数から重複可で $k$ 個、総和が $j$ となるように選ぶ方法の個数である。ここで選んだ整数を昇順に並べ、 $d$ 番目 (0-indexed) に $d$ を足すことにより、総和が $j+\binom{k}{2}$ なる相異なるように $0$ 以上 $n-1$ 以下の整数を選ぶ方法と一対一対応する。
