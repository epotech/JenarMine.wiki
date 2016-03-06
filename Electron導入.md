### 前提条件

* Windows 7 or 8(64bit)

### ソフトウェアインストール

1. Node.jsおよびnpmを右記のサイトからダウンロードしインストールする(http://nodejs.org/)
2. コマンドプロンプトを開きElectronに必要なライブラリをインストール
<pre>
npm -g install electron-prebuilt
</pre>

### Electronアプリケーションの起動

1. コマンドプロンプトよりGitHubからクローンしたディレクトリに移動
<pre>
cd $JenarMine
</pre>
2. Electronの起動コマンドを実行
<pre>
electron .
</pre>

### Electronアプリケーションのビルド

1. パッケージングを行うためのライブラリをインストール
<pre>
npm -g install electron-packager
</pre>
2. パッケージングコマンドを実行
<pre>
electron-packager ./JenarMine JenarMine --platform=darwin --arch=x64 --version=0.36.7 --icon=./JenarMine/images/logo.ico
</pre>