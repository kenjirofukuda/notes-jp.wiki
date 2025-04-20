ローカルパスの先頭に、ワーキングディレクトリが含まれている場合はそれを削除するコードを挿入することで対策とする。

あまりきれいな対策ではないが以下のコードを適用することで妥協する。

```
fixLocalPath: aPathString
	| workingDirPath |
	workingDirPath := FileSystem workingDirectory fullName.
	^ (aPathString beginsWith: workingDirPath)
			ifTrue: [
				aPathString allButFirst: workingDirPath size ]
			ifFalse: [
				aPathString ].
```


```
addTree: aFileNameOrDirectory removingFirstCharacters: n match: aBlock
	| dir relativePath matches localName logging |
	logging := false.
	logging
		ifTrue: [ {'addTree:' . aFileNameOrDirectory . 'removingFirstCharacters:' . n} traceCr ].
	dir := aFileNameOrDirectory asFileReference.
	relativePath := (dir fullName allButFirst: n) asFileReference.
	logging
		ifTrue: [ {'relativePath' . relativePath} traceCr ].
	matches := dir entries select: [ :entry | aBlock value: entry ].
	matches
		do: [ :e | 
			| newMember |
			newMember := e isDirectory
				ifTrue: [ self memberClass newFromDirectory: e asFileReference ]
				ifFalse: [ self memberClass newFromFile: e asFileReference ].
			localName := self fixLocalPath: (relativePath / e name) fullName.
			logging
				ifTrue: [ {newMember . 'localFileName:' . localName} traceCr ].
			newMember localFileName: localName.
			self addMember: newMember.
			e isDirectory
				ifTrue: [ 
					self
						addTree: e asFileReference
						removingFirstCharacters: n
						match: aBlock ] ]
```