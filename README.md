# ゆめチェン（配布用の置き場）

あったらいいなを形に。現実にはできないイメチェンを可能にする夢アプリ。

自分の写真で、髪色・髪型・眼鏡・服・体型の「もしも」を3案ずつ試せる、PC の中で動く画像スタジオです。YouTube のサムネや X のヘッダーの絵を作って、日本語の文字を載せて書き出す工房も入っています。絵を描くのは、あなたの PC に入っている ChatGPT（Codex）の画像生成です。

家の Wi-Fi の中なら、スマホ・タブレットのブラウザからも使えます（PC でゆめチェンを動かしたまま使う形です。iPhone・iPad・Android の実機は確認中）。

- 紹介と5つの手順：https://akimo10shin5.com/apps/yumechen/
- 使い方ガイド（画面写真つき）：https://akimo10shin5.com/apps/yumechen/guide/

## ダウンロード

1. [リリースのページ](https://github.com/akimo10shin5/yumechen-download/releases/latest) を開く
2. 「Assets」の中の **`yumechen_v0.4.3_2026-12-05.zip`** を押す

「Source code (zip)」「Source code (tar.gz)」は、この説明文だけが入った別の物です。押すのは、名前が `yumechen_v` で始まる zip です。

無料です。登録は要りません。

## 版の一覧（いちばん上が、いまの版）

| 版 | 日付 | ファイル | SHA-256 |
|---|---|---|---|
| v0.4.3 | 2026-12-05 | `yumechen_v0.4.3_2026-12-05.zip` | `fc47a55b2864626e81bdb0e19b4cc22bcb60153f7911d27fdb6e006adc82bff5` |
| v0.4.2 | 2026-12-04 | `yumechen_v0.4.2_2026-12-04.zip` | `43f004f5fa0eecc5be616ea2a24e13400d59c5174e3bd48ff1bc4e71080cffc1` |
| v0.4.1 | 2026-11-13 | `yumechen_v0.4.1_2026-11-13.zip` | `88156e400456a2f6cd0ce44289e356e97edebb91ce1681ebab781fb240ed5794` |

SHA-256 は、ファイルが途中で書き換えられていないことを確かめる印です。確かめ方は次のとおりです。

- Windows：`certutil -hashfile yumechen_v0.4.3_2026-12-05.zip SHA256`
- Mac：`shasum -a 256 yumechen_v0.4.3_2026-12-05.zip`

出てきた英数字が上の表と同じなら、ここで配っている物と同じファイルです。いまの版の値は、[ゆめチェンのページ](https://akimo10shin5.com/apps/yumechen/) にも載せています。前の版は、[リリースの一覧](https://github.com/akimo10shin5/yumechen-download/releases) に残してあります。

## 使うのに要る物

- Windows または Mac（Apple シリコン。Mac は確認中）
- ChatGPT の有料プランと、Codex の入ったデスクトップアプリ（無料プランでは画像が作れません）
- Node.js 24 以上

## はじめに読んでほしい3つ

- **絵を描くのは、あなたの ChatGPT です。** このアプリは絵を描きません。あなたの PC に入れた Codex に頼んで描いてもらいます。API の料金はかからず、プランの利用枠を使います
- **写真は、このサイトにも作者にも送られません。** 絵を描くために、PC の中の Codex が写真を OpenAI へ送ります（ChatGPT に写真を貼って画像を作るのと同じです）
- **写真に付いている情報（撮った日時・場所など）は、ゆめチェンに入るときに外します**（v0.4.3 から。絵そのものは変えません）
- **試作品です。** 動かなくなることがあります。商売に使うこと・サーバーに置いて人に使わせることは、Codex の利用条件でできません。自分用と、友人に渡すまで

## この置き場について

zip を配るための置き場です。zip の中に、アプリのソースコード（`src`・`public`・`protocol`）、使い方ガイド、はじめに、起動用のファイルが入っています。写真や生成画像は入っていません。

更新のお知らせは、[ゆめチェンのページ](https://akimo10shin5.com/apps/yumechen/) の「更新のきろく」と、サイトの新着に出します。

作者：秋元進吾（https://akimo10shin5.com/）
