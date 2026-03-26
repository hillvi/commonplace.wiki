pythonのHY 利用する利点は？
実例あれば見せて

Hy は「Python VM（CPython）の上で動くLisp系言語」です。
つまり Lispの書き方 + Pythonのライブラリ が両方使えるのが最大の特徴です。

あなたは Clojure・Python・Lazarusなど複数言語を比較しながら考えるタイプなので、Hyの価値は「言語そのもの」より 思考モデル にあります。

Hy を使う利点
1. Pythonライブラリがそのまま使える

普通のLispはライブラリが弱いですが、HyはPython資産を全部使えます。

例：Pythonの requests を呼ぶ

```lisp
Hy
(import requests)

(setv r (requests.get "https://api.github.com"))

(print (.json r))
```
```python
Python

import requests

r = requests.get("https://api.github.com")
print(r.json())

```

違いは構文だけで、
実行されるコードはPythonです。

2. Lispの「マクロ」が使える

これはかなり大きいです。

Pythonは 構文拡張ができない
Hyは 言語を拡張できる

Hy マクロ例
'''lisp
(defmacro unless [cond body]
  `(if (not ~cond)
       ~body))
```

使う
'''lisp
(unless (= x 10)
  (print "x is not 10"))
```

Pythonでは不可能です。

3. Pythonを関数型的に書ける

あなたがClojureに興味を持っているので、これは重要。

例：リスト処理

Hy
```
(print (list (map (fn [x] (* x x)) (range 10))))
```

Python
```python
print(list(map(lambda x: x*x, range(10))))
```

Hyの方が 関数型言語に近い表現になります。

実例（実用）
CSV集計
Hy

```lisp
(import pandas)

(setv df (pandas.read_csv "data.csv"))

(print (.sum df["sales"]))
```

Python
```python
import pandas as pd

df = pd.read_csv("data.csv")
print(df["sales"].sum())
```

Pythonライブラリを ほぼそのまま呼べます

もう一つ実例（GUI）

あなたがよく触る PySide6 も普通に使えます。

Hy
```lisp
(import sys
        [PySide6.QtWidgets [QApplication QWidget]])

(setv app (QApplication sys.argv))

(setv w (QWidget))
(.show w)

(.exec app)
```

どんな人に向く？

Hyが向く人

Lisp好き
Python資産を使いたい
マクロを書きたい
言語設計が好き

つまり

Clojure好き + Python好き

逆に弱点

正直言うと

利用者が少ない
ドキュメント少ない
IDE弱い
Pythonコミュニティ主流ではない

つまり

実務採用はほぼ無い

個人的にあなたにおすすめの使い方

あなたの場合はこれです。

「Clojure疲れたとき」
Clojure → 本格
Hy → 遊び
Python → 実務

この使い方はかなり良いです。

面白い例（PythonをLispで書く）

FizzBuzz

Hy
'''lisp
(for [i (range 1 21)]
  (print
    (cond
      (= (% i 15) 0) "FizzBuzz"
      (= (% i 3) 0) "Fizz"
      (= (% i 5) 0) "Buzz"
      True i)))
```
私の本音

Hyは メイン言語にはならないですが

かなり面白い存在です。

あなたのタイプには

Clojure
Hy
Python

この3つの思想比較はかなり楽しいと思います。

もし興味あれば、次はこれを紹介できます。

かなり面白い話

Hyで Python DSL（自分専用言語）を作る例
Hyで SQLを書く言語
Hyで HTMLを書く

これを見ると
「あ、Lispの世界ってこれか」
と一気に理解できます。

ごめんねpysie4触れたことないわ
tkeasyguiで見せて

いいですね。
TkEasyGUI は PySimpleGUI 系の簡単GUIライブラリなので、Hyでもかなり素直に書けます。

下の例は
「入力 → ボタン → ラベル更新」
という一番典型的なGUIです。

1 Python版（比較用）

まず普通のPython。

```python
import tkeasygui as eg

layout = [
    [eg.Text("名前")],
    [eg.Input(key="-NAME-")],
    [eg.Button("表示"), eg.Button("終了")],
    [eg.Text("", key="-OUT-")]
]

window = eg.Window("サンプル", layout)

while True:
    event, values = window.read()

    if event == "終了":
        break

    if event == "表示":
        window["-OUT-"].update("こんにちは " + values["-NAME-"])

window.close()
'''

2 Hy版

同じものを Hy で書くとこうなります。

'''lisp
(import tkeasygui :as eg)

(setv layout
 [
  [(eg.Text "名前")]
  [(eg.Input :key "-NAME-")]
  [(eg.Button "表示") (eg.Button "終了")]
  [(eg.Text "" :key "-OUT-")]
 ])

(setv window (eg.Window "サンプル" layout))

(while True
  (setv [event values] (.read window))

  (if (= event "終了")
      (break))

  (if (= event "表示")
      (.update (get window "-OUT-")
               (+ "こんにちは " (get values "-NAME-")))))

(.close window)
'''
見るポイント

Hyの特徴が出てます。

Python
values["-NAME-"]
Hy
(get values "-NAME-")
Python
window["-OUT-"].update(...)
Hy
(.update (get window "-OUT-") ...)

つまりHyは

Pythonのメソッド呼び出しをLisp構文で書く

だけです。

Hyの面白い書き方（少しLispっぽく）

例えばリスト作る部分。

Python
'''python
layout = [
    [eg.Text("名前")],
    [eg.Input(key="-NAME-")]
]
'''

Hy
'''lisp
(setv layout
 [
  [(eg.Text "名前")]
  [(eg.Input :key "-NAME-")]
 ])
```

Pythonのリスト構造がほぼそのまま使えます。

実はHyでGUIを書くメリット

正直に言うと

GUIは Pythonのほうが書きやすい です。

Hyが強いのは

DSL
マクロ
データ処理

です。

あなた向けの面白い使い方

あなたは

Python
Clojure
fractal
データ処理

このタイプなので、

Hyの一番面白い用途はこれです。

Python + Lispのデータ処理

例

(print
 (list
  (map (fn [x] (* x x))
       (range 10))))
もし興味あれば

Hyにはかなり面白い世界があります。

例えば

Pythonでこんなことできます

(html
  (body
    (h1 "Hello")
    (p "World")))

↓

<h1>Hello</h1>
<p>World</p>

つまり

自分専用言語をPythonの上に作れる

もしよければ次はこれ見せます。
あなたの好みにかなり刺さると思います。

「HyでSQLを書くDSL」

これは
Lispの凄さが一瞬で分かる例です。