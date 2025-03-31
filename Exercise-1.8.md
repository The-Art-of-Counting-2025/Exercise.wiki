# Statement
![image](https://github.com/user-attachments/assets/0bcf65fd-ab07-4457-bc98-3a9248ba215d)

# Solution
by physics

定義: $S \Delta T = (S-T) \cup (T-S)$ ($S,T$ の丁度一方のみに属す)  

(a)  
属するなら 1, 属さないなら 0 として、 $S,T$ それぞれに 属す / 属さない $4$ 通りを尽くす。

| $S$ | $T$ | $S \Delta T$ | $S \cup T$ | $S \cap T$ | $(S \cup T) - (S \cap T)$ |
|--|--|--|--|--|--|
|0|0|0|0|0|0|
|0|1|1|1|0|1|
|1|0|1|1|0|1|
|1|1|0|1|1|0|

3 列目と 6 列目 より、確かに両辺は等価である。

(b)  
(a) と同様。

| $S$ | $T$ | $S \Delta T$ | $(S \Delta T) \Delta T$ |
|--|--|--|--|
|0|0|0|0|
|0|1|1|0|
|1|0|1|1|
|1|1|0|1|

1 列目と 4 列目 より、確かに両辺は等価である。
