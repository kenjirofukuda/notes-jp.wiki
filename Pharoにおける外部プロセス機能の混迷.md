
どのアプローチをとっても、*NIX ファイミリーでないWindowsだけは異質であることに変わりがない。

* OSProcess
* OSSubprocess
* OS (OS-OSX, OS-Linux-Ubuntu, OS-Windows)
* LibC

# OSProcess

* Pharo 2.0 ~ Pharo 6.0
* 64bitで問題がある（らしい）
* 大きなパッケージコスト
* カタログ上のサポート (Pharo 6.0)

# OSSubprocess

* 私は未使用
* *NIXファミリー中心 WindowsはProcessWrapperを使用したほうが良い
* Pharo 6.0 ~ Pharo *.0

# ProcessWrapper
* Windowsに特化
* https://github.com/hernanmd/ProcessWrapper

# OS

* APIに互換を持たせるためのアプローチというよりは、OSネイティブの機能を引き出すためのツール群。
* イメージをプラットフォーム間で共有させたいような用途には向かない。

# LibC

* Pharo 5.0 ~ 
* 簡単に使いたい resultOfCommand: は Pharo 7.0 以降
## 参考
* https://fuhrmanator.github.io/2019/03/16/LibC-Pharo-experiments.html