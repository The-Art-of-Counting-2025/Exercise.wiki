# Statement

![image](https://github.com/user-attachments/assets/46da13f8-4dce-4f5f-ba90-dbc600e17087)

# Solution

by えすびて

(a)
* → 対偶を示す：

![image](https://github.com/user-attachments/assets/02eb9391-d002-4488-a0cf-fbd5a4d45526)

* ←

要素数が2以下の場合については成り立つ。3以上の場合、 $\sigma$ の先頭要素を用いたパターンで場合分けすると、より短い列の場合に分解できる。そのため、帰納法によってなりたつ。

![image](https://github.com/user-attachments/assets/4b9c111e-1345-490f-be7d-3d260c741ffa)


(b)

* スタックが空の時、必ずpushする必要がある
* $\sigma$ が空の時、必ずpopする必要がある
* スタックの先頭が $a$, $\sigma$ の先頭が $b$ の時
  * $a<b$ ならば、 $b$ を pushしてしまうと（ $b$ → $a$ の順でしか pop できなくなるため）最終的な $\tau$ は $\cdots b,a \cdots$ となりソートできない。よって pop する必要がある
  * $b<a$ ならば、上と同様の議論によりpushする必要がある

以上であり得るすべての場合にpush/popのどちらを取らなければいけないかが決定されたが、この分岐はアルゴリズムによる操作列と一致する

