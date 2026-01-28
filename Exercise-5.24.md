# Problem Statement

<img width="730" height="265" alt="image" src="https://github.com/user-attachments/assets/bd97be98-1d55-438c-8152-a99051368c8b" />
<img width="837" height="193" alt="image" src="https://github.com/user-attachments/assets/eb076c3a-0b9c-4e92-87df-47e0537cc483" />

# Solution
物理好き

(a) Hint 通り、 $1/n,2/n,\dots,n/n$ の中に、完全に約分した際に全ての $d|n$ について分母が $d$ である要素の数が $\phi(d)$ 個あることを示す。  
当然、分母が $n$ の約数でないような分母の分数は存在しない。  
また、全ての約数 $d$ について $1/d,2/d,\dots,d/d$ のうち既約分数であるもの (総数は $\phi(d)$ 個) を考えて分母分子を共に $n/d$ 倍(これは整数である)することを考えると、それらが全て $n$ 個の分数の中に含まれることが分かる。  
以上より、 double counting 論法が成立し証明が完了した。 (こんなんでいいのか?)

(b)