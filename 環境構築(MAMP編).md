[仮想PC](https://github.com/baserproject/basercms/wiki/%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)は敷居が高い。という場合はMAMPで環境を作りましょう。

## 準備

https://brew.sh/index_ja<br>
ターミナルが苦手な人でも、HomeBrewは入れておきましょう。上記ページに書いてあるとおり、ターミナルを開いて文字列をコピペして実行するだけです。

### ターミナルの開き方

https://www.google.com/search?q=mac+%E3%82%BF%E3%83%BC%E3%83%9F%E3%83%8A%E3%83%AB<br>
そもそもターミナルとは。

Spotlightでターミナルを開きます。ドックでもいいですが、当ページではターミナルのアイコンを説明する手間を省きます。

https://www.google.com/search?q=mac+Spotlight<br>
Spotlightとは。<br>
ターミナルなら、`cmd`＋ `space` で term・・・と数文字入力すると出てきます。それを実行です。

次に、HomeBrewをインストールしますが、同僚のMacを譲ってもらったとかで、すでにHomeBrewがインストールされている場合もあります。ターミナルを開いて `brew` と入力してエラーにならなければインストールされています。brewが存在しないとエラーが表示されたらインストールしましょう。

## MAMP をインストールする

```
brew install mamp
```

ターミナルで上記のように入力して実行してください。たったこれだけでインストール完了です。手順がこれだけなので間違えることがありません。

## SQLiteを有効にする

```
extension=php_pdo.dll
extension=php_sqlite.dll
```

MAMPフォルダ内の php.iniをテキストエディタを開いて、上記文字列の先頭に `#` が書かれていたら、SQLiteが無効になっているので、`#` を削除してください。

## MAMPを起動

SpotlightやドックなどでMAMPを起動します。これで Mac がサーバになりました。

## baserCMSを設置

https://basercms.net/download/index.html<br>
baserCMSのパッケージをダウンロードし、解凍した中身を、MAMPをインストールしたフォルダの `htdocs` フォルダ内に移動またはコピーします。サブフォルダを作って、そこに配置してもよいです。

## baserCMSをインストール

```
http://localhost
```

`htdocs` フォルダ内にbaserCMSのファイルを配置した場合はブラウザで上記を開いてください。

```
http://localhost/サブフォルダ名
```

`htdocs` フォルダ内にサブフォルダを作ってbaserCMSのファイルを配置した場合は上記を開いてください。

これでインストールが始まります。

