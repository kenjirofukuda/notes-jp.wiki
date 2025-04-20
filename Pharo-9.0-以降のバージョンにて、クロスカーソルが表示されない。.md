# Pharo 9.0 以降のバージョンにて、クロスカーソルが表示されない。
ストラクチャ表示画面に、マウスポインターを移動すると通常は十字カーソルを表示するようにしている。
実際Pharo 8.0 以前では出現していた。
同じコードベースでなぜこのような違いが生じるのか調査中。

## 原因
`self activeHand cursorPoint` が、正確な値を返さないため、`InputSensor default cursorPoint` に置き換える修正を行った。([e0ee48aa9b1152f0d78a1de4a0fc07eb3c0e3606](https://github.com/kenjirofukuda/small-stock/commit/e0ee48aa9b1152f0d78a1de4a0fc07eb3c0e3606#diff-f5fc6630438c1f83af07ee1b38e38cda526f660409843a3cdd0a45c91da6e521L542))
ところが、Pharo 9.0 では `Sensor cursorPoint` が常に、`0 @ 0` を返すため、正しいカーソル値を取得できていなかった。

## 考察
`self activeHand cursorPoint`に戻せばよいのだが、事はそう簡単ではない。そうすれば、カーソルが何もしないのに右下に流れていくバグを再出現させることになる。
`self activeHnad showTempolaryCursor: self crossHandCursor` だけでは不充分である。
`hotSpotOffset` が (-8 @ -8) のときだけ流れないので
`self activeHnad showTempolaryCursor: self crossHandCursor hotSpotOffset: (-8 @ -8)`
を対策案の一つとして試してみる。

いずれにせよ、InputSensor クラス及びそのシングルトンである、Sensor グローバル変数は SDL2 バックエンドが主流の上位バージョンを覗いてみると廃止される定めにある。
この件に関する告知を リリースノートや、issue で探すことができなかった。見落としているだけかもしれないが
 
