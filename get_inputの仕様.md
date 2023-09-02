# get_inputの仕様

## 機能説明
- 本サービスが提供する実行環境で`get_input()`を実行すると、`実行`と`提出`でそれぞれに応じた標準入力を受け取ることができる。
- 各courseリポジトリの`part/problems/nnn.md`のテストケースにおける`input=`の形式によって異なる動作をする。

### 実行時

コンソール画面にてinputエリアが表示され、標準入力を受け取ることができる。

### 提出時

`part/problems/nnn.md`のテストケースにおけるinputを標準入力として受け取ることができる。

## inputが取れる型
`input = <type>`とすることでget_input()の挙動を制御することができる。
例えば、"my name is shuya"を標準入力として与えるとき、`input = str`であれば
```
greet = get_input()
print(greet)
# 出力: "my name is shuya"
```
となるが、`input = list of str`とすると
```
greet = get_input()
print(greet)
# 出力: ["my", "name", "is", "shuya"]
```
となる。
### 一覧

- str
- number
- boolean
- list of str
- list of number
- list of boolean