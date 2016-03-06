### 前提条件

* Windows 7 or 8(64bit)
* gitコマンドがインストール済みでパスが通っている

### ソフトウェアインストール

1. Node.jsおよびnpmを右記のサイトからダウンロードしインストールする(http://nodejs.org/)
2. npmコマンドにプロキシ設定を行う
<pre>
npm -g config set proxy http://XXXXXXXXXX:8080
npm -g config set https-proxy http://XXXXXXXXXX:8080
</pre>
3. コマンドプロンプトを開きElectronに必要なライブラリをインストール
<pre>
npm -g install electron-prebuilt
</pre>

### Electronアプリケーションの起動

1. コマンドプロンプトよりJenarMineをclone
<pre>
git clone https://github.com/epotech/JenarMine.git
</pre>
2. コマンドプロンプトよりGitHubからcloneしたディレクトリに移動
<pre>
cd $JenarMine
</pre>
3. Electronの起動コマンドを実行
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