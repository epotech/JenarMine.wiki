### 概要
ElectronはNode.js + Chromiumをランタイムとしたデスクトップアプリケーションプラットフォームです。
利用する技術はNode.jsやHTMLといった一般的なもののみで実現できるところが特徴です。

### 動作の仕組み
Electronによってパッケージングされたアプリ、もしくはElectronコマンドが実行されるとまず「package.json」が読み込まれます。
<pre>
{
  "name": "sample",
  "version": "1.0.0",
  "description": "",
  "icon": "images/icon.png",
  "main": "js/index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
</pre>
上記jsonファイルのうち「main」属性に指定されたファイルが最初に実行される仕組みとなっています。

```Javascript:index.js
'use strict';

// アプリケーションをコントロールするモジュール
var app = require('app');
// ウィンドウを作成するモジュール
var BrowserWindow = require('browser-window');

// メインウィンドウはGCされないようにグローバル宣言
var mainWindow = null;

// 全てのウィンドウが閉じたら終了
app.on('window-all-closed', function () {
    if (process.platform != 'darwin') {
        app.quit();
    }
});

// Electronの初期化完了後に実行
app.on('ready', function () {
    // メイン画面の表示。ウィンドウの幅、高さを指定できる
    mainWindow = new BrowserWindow({
        width: 1024,
        height: 768,
        'node-integration': false
    });
    mainWindow.loadURL('file://' + __dirname + '/../index.html');

    // ウィンドウが閉じられたらアプリも終了
    mainWindow.on('closed', function () {
        mainWindow = null;
    });
});
```

基本的にはElectronが提供しているテンプレート通りですが、この中で必要なライブラリを読み込みウィンドウを開くところまでを実現しております。（ウィンドウが開くもしくは閉じる際のイベントを定義する場合は、このファイルを編集します。）
このファイルの26行目で「index.html」を読み込む指定がされていますが、これによりアプリケーションで提供するHTMLファイルが読み込まれる事になります。