## ちょっとしたこともメモっておいて膨らます
----
[[HOME]]

## instagramで良かったもの
 - [ダブルメッシュクロス](https://www.instagram.com/reels/DZAAESSBmDd/)
 - [手書きメモのアイコンの書き方](https://www.instagram.com/reels/DWsMvSOk66j/)

## windows terminalを使うのも多くなると思うので powershellについても習熟しておく
 - out-gridview とか憶えない手はないよな
 - babashkaとの連携やjqを使うのとf#とのコラボはハマりそう

## f#のaccdbを開くコード　copilotで作らせた奴 特にdbエンジン入れなくても64-64環境だと動いた
```fsharp
#r "nuget: Dapper"
#r "nuget: System.Data.OleDb"

open System
open System.Data
open System.Data.OleDb
open Dapper

// Access の接続文字列
let connStr =
    @"Provider=Microsoft.ACE.OLEDB.12.0;Data Source=C:\access\test.accdb"

// Example テーブルの型
type Example = {
    Id: int
    Name: string
    Value: int
}

// SELECT 実行
use conn = new OleDbConnection(connStr)
conn.Open()

let rows =
    conn.Query<Example>("SELECT [管理連番] as [Id],[名前] as [Name],[値] as [Value] FROM [Example]")
    |> Seq.toList

// レコード単位で表示
for r in rows do
    printfn "%A" r

```
 - 自宅の環境でどうなるのか実験をする(5/15から週末まで)
 - 32bitアリアス dot32を用意して解決
 - 今後のためにbombe用のルーチンは用意する

## f#でデータベース

 - 基本dapperを使うよね
 - この記事を熟読して身につけよう
 - [集合指向への頭の切り替え](https://qiita.com/ryucciarati/items/4b8c45f5c09295b6ff01)

## inkscape
- あんまり触る機会無かったけど面白い機能がいろいろあるようになったみたいなので深堀する
1. https://ja.wikipedia.org/wiki/Inkscape
1. https://inkscape.paix.jp/manual/extention/rendering/lsystem/
 - vectorグラフィックスができるとか動画埋め込みのスライド作成とかできるみたい

## github pagesでコメント欄をつくるなら
- まずは **Cusdis** を入れてみよう

## [L-System](https://ja.wikipedia.org/wiki/L-system)

- フラクタルファンとしては深堀しないわけにはいかない

## f#学習でmicrosoft learnのドキュメントをもっと見よう

## 青空文庫作品覚書

スマホ用i読書すすめる（縦書きで読む)  
PC用の安心して見れるサイトも紹介する
ビアトリクス・ポター作『ねこぬこタムのはなし』 https://puboo.jp/book/read/33401/138576　朗読　https://www.youtube.com/watch?v=glIdYthnqQw
BGM 踊る子猫　ルロイアンダーソン https://www.youtube.com/watch?v=QbFW4-oGH5w&list=RDQbFW4-oGH5w&start_radio=1
※現代の通りに訳すとワルツを踊る猫　だしアンダーソンはアンデルセンだから童話向けか　気に入ったら　ねこばんばんせんせん　も　
オーヘンリー／最後の一枚の葉　https://www.hyuki.com/trans/leaf.html  
BGM 太田裕美　最後の一葉　https://www.youtube.com/watch?v=alQ8qIN7MOE&list=RDalQ8qIN7MOE&start_radio=1  
朗読　https://www.youtube.com/watch?v=UokUvqbfEVc  
翻訳者の結城博さんはプログラムの世界でも著名な方で数学関連でもいろいろ著作があります。

## 下の画像はD&Dで入れてサイズを調整したもの

<img width="240" height="240" alt="Gemini_Generated_Image_mohk2fmohk2fmohk" src="https://github.com/user-attachments/assets/5c2988c6-268f-4454-aa39-0a287c8854b2" />

## コードハイライト
```BASIC
10 print "abc"
20 goto 10
```


