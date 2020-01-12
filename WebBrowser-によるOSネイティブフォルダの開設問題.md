
Pharo 6.1 にてOSネイティブのフォルダを開く必要が生じました。

プラットフォームにより
* Ubuntu - Nautilus
* Windows - Exploler
* macOS - Finder

などです。

# 経緯

まず
古いPharo 6.1 を選択したのは、Pharo 6.0未満の mcz形式のプロジェクト群を Iceberg主流の比較的新しいのPharo（Pharo 7.0以降）に移行する際に
バージョン間の差異による修正の量を最小限に抑えるためでした。

Pharoはポリシーによりバージョン間の互換性よりも革新を目指しているため、常用していたパッケージ, クラス, メソッドがばっさり切り捨てられるのは日常茶飯事です。（告知にて了承事項ではありますが）

# 選択肢

1. [OSシリーズ](https://github.com/astares/Pharo-OS-Windows) (OS-Linux-Ubuntu, OS-OSX, OS-Windows,...) 
1. pharo-launcherの'Show in folder' 機能の抽出
1. [WebBrowser](http://smalltalkhub.com/#!/~TorstenBergmann/WebBrowser)
1. [Native-Browser](https://github.com/pharo-project/pharo/tree/Pharo8.0/src/Native-Browser) (Pharo 8.0)

所感は
1. 出来なくはないが、`Image`がプラットフォームに固定される。また Baseline切り分けが面倒
1. 機能が保証されているため確実だが、面倒
1. 簡単そう
1. Pharo 8.0 以降 (ファイルだった場合、親フォルダを開く。ファイル選択までには至らないのが残念)

OSPlatformのディスパッチによるextensionとして実装しようとしました。
ですが既知の解決方法があるはずだと安易な考えで WebBrowserを選択しました。

# WebBrowser で実装してみる

`WebBrowser openOn: self document appConfigDirectory resolve asUrl`

最初の実装が macOS でした。
Terminal にて open コマンドが file:/// 形式の URI を扱えることを利用しました。
Ubuntu も同様に xdg-open が機能するためこの試みでOKと思いました。
ところが Windows にて
WebBrowser openUrl: にてエラーが発生します。
UNIXファミリーである二つはコマンドラインにバイパスするだけで開くことができるのですが
Winowsだけは shell32 API にバイパスするためこの試みは失敗します。



WBWindowsWebBrowser class>>#openOn:

```
openOn: anURLString
	"
	self openOn: 'http://www.pharo.org'
	"
	^self shellExecute: 'open' file: anURLString parameters: '' directory: '' show: 5 "SW_SHOW"
```

WBWindowsWebBrowser class>>#shellExecute:file:parameters:directory:show:

```
shellExecute: lpOperation file: lpFile parameters: lpParameters directory: lpDirectory show: nShowCmd	
	
	^self ffiCall: #( 
			FFIConstantHandle ShellExecuteA(
     				0,
     				String* lpOperation,
         			String* lpFile,
     				String* lpParameters,
     				String* lpDirectory,
        			int nShowCmd)) module: #shell32
```




WebBrowserが悪いわけではありません。
UNIXファミリーがたまたま URL形式のローカルフォルダを扱えることに依存したバッドノウハウでした。

# 結論

遠回りしても、pharo-launcherの'Show in folder' 機能の抽出が必要


またWebBrowserはモダンな Pharo 7.0以降をサポートしていません
