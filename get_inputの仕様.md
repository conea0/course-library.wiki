# get_inputの仕様

## 機能説明
- 本サービスが提供する実行環境で`get_input()`を実行すると、`実行`と`提出`でそれぞれに応じた標準入力を受け取ることができる。
- 各courseリポジトリの`part/problems/nnn.md`のテストケースにおける`input=`の形式によって異なる動作をする。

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

| value | converted |
| :-: | :-: |
| "1" **or** 1 | "1" or str(1) |
| "shuya" | "shuya" |
| "i am shuya" | "i am shuya" |

- number

| value | converted |
| :-: | :-: |
| 1 | 1 |
| -23 | -23 |
| 4.56 | 4.56 |

- boolean

| value | converted |
| :-: | :-: |
| true **or** 1 | true |
| false **or** 0 | false |

- list of str

| value | converted |
| :-: | :-: |
| "1 2 3" | ["1", "2", "3"] |
| "apple banana" | ["apple", "banana"] |
| "'apple banana'" | ["apple banana"] |

- list of number

| value | converted |
| :-: | :-: |
| "1 2 3" | ["1", "2", "3"] |

- list of boolean

| value | converted |
| :-: | :-: |
| "true false 1" | [true, false, true] |

## 仕様
### 実行時

実行環境画面下部にてinputエリアが表示され、標準入力を受け取ることができる。

#### 例
```python
name1 = get_input()
name2 = get_input()
```
とすることで一つinputエリアが表示され、標準入力を一つ入力した後enterを押せば、もう一度inputエリアが表示される。

### 提出時

`part/problems/nnn.md`のテストケースにおけるinputを標準入力として受け取ることができる。
#### jsonのフォーマット
<pre>
input = <type>
```json
[
	{
		"input": [],
		"output": []
  	},
]
```
</pre>

#### 自動生成について
上記にのinputキーの個数に応じて、実行環境のエディタ上にget_inputが自動生成される。

#### inputキーにおけるvalueの個数に応じた仕様

inputのvalueにおけるリストの要素は、標準入力における一つの変数に相当する。
つまり、get_inputの戻り値は常に一つである。

#### outputキーにおけるvalueの個数に応じた仕様
outputのvalueにおけるリストの要素は、標準出力における一行に相当する。

#### テンプレート
例について、[template](https://github.com/conea0/python-basic-course/tree/template/template)を参照すること。