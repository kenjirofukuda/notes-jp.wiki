Pharoにて
OSネイティブのファイラーを起動する。

* Ubuntu - Nautilus
* Windows - Exploler
* macOS - Finder

Pharo 6.1 にて WebBrowser を使用して ネイティブOSのフォルダを開くことにしました。

最初の実装が macOS でした。
Terminal にて open コマンドが file:/// 形式の URI を扱えることを利用しました。
Ubuntu も同様に xdg-open が機能するためこの試みでOKと思いました。
ところが Windows にて
WebBrowser openUrl: にてエラーが発生します。
UNIXファミリーである二つはコマンドラインにバイパスするだけで開くことができるのですが
Winowsだけは shell32 API にバイパスするためこの試みは失敗します。

WebBrowserが悪いわけではありません。
UNIXファミリーがたまたま URL形式のローカルフォルダを扱えることに依存したバッドノウハウでした。
