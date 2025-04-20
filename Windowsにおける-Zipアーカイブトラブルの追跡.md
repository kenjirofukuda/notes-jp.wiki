## Linux
```
an Array('relativePath' File @ /)
...
an Array(a ZipDirectoryMember(PC.structure/) 'localFileName:' '/PC.structure')
an Array('addTree:' File @ /home/kenjiro/Pharo/images/Pharo 8.0 - 64bit/GdsFeel/.editlibs/BGHIER.DB/PC.structure 'removingFirstCharacters:' 72)
an Array('relativePath' File @ /PC.structure)
an Array(a ZipNewFileMember(/home/kenjiro/Pharo/images/Pharo 8.0 - 64bit/GdsFeel/.editlibs/BGHIER.DB/PC.structure/PC.1.gdsfeelbeta) 'localFileName:' '/PC.structure/PC.1.gdsfeelbeta')
...
```
localFileName: /PC.structure

## Windows
```
...
an Array('relativePath' File @ .)
an Array(a ZipDirectoryMember(PC.structure/) 'localFileName:' 'H:\Pharo\images\Pharo 8.0 - 64bit\PC.structure')
an Array('addTree:' File @ H:\Pharo\images\Pharo 8.0 - 64bit\GdsFeel\.editlibs\BGHIER.DB\PC.structure 'removingFirstCharacters:' 61)
an Array('relativePath' File @ \PC.structure)
an Array(a ZipNewFileMember(/H:/Pharo/images/Pharo 8.0 - 64bit/GdsFeel/.editlibs/BGHIER.DB/PC.structure/PC.1.gdsfeelbeta) 'localFileName:' '\PC.structure\PC.1.gdsfeelbeta')
...
```
localFileName: **H:\Pharo\images\Pharo 8.0 - 64bit**\PC.structure

相対パスに fullName を適用すると、Linux は相対パスのままで、Windows は ワーキングディレクトリを伴った絶対パスに変換されてしまう。
fullName を適用することに対してどちらが正しいかというよりも、アーカイブメンバーにフルパスを入れたくはないので、Linuxの方を正しい挙動であるとして対策する。


