# 環境構築手順 - 開発クライアント

## ソースコードの入手
いちばん簡単なのは GitHub の [gae-py-attendance ページ](https://github.com/eagan/gae-py-attendance) から
Code -> Download ZIP で Zip ファイルをダウンロードする方法です。

または Git で入手したければ `git clone https://github.com/eagan/gae-py-attendance.git` を実行します。

## Python の導入
gae-py-atendance を動作させるには Python 3 が必要です。
コマンドプロンプトから `python --version` または `python3 --version` を実行して、Python のバージョンが表示されるか確認してください。
[app.yaml ファイル](https://github.com/eagan/gae-py-attendance/blob/master/src/app.yaml) の runtime 行で指定されたバージョンを用意してください。
必要なバージョンがインストールされていない場合は [www.python.org](https://www.python.org/downloads/) からインストールするか、
または OS が提供するインストール手段を使ってください。

## Google Cloud SDK の導入
ここから先は、Google App Engine の
[Python3 スタンダード環境 開発環境の設定](https://cloud.google.com/appengine/docs/standard/python3/setting-up-environment)
に従います。
[Cloud SDK のインストール](https://cloud.google.com/sdk/docs/install) から、各 OS に応じた SDK を
ダウンロードおよびインストールしてください。

## Python venv の設定

## サーバーへのサービス API の登録

## ローカルサーバーの起動
