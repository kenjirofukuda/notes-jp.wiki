Roassal2は巨大なうえに不安定。

Pharo 8.0 に素の Roassal3 をインストールしたら瞬時に完了した。

# 移行の要点

* RT, TR -> RS
* RTView -> RSCanvas
* element -> yourself
* removeAllEdges -> edges copy do: #remove
* trachelsシェイプに手を出さなくても色、幅変更可能

## Annimation

### Roassal2

```
| v a |
v := RTView new.
...
a := RTAnimation new.
a intervalInMilliseconds: n.
a blockToExecute: [ ... ].
a inView: v.
^ v 
```

### Roassal3

```
| c a |
c := RSCanvas new.
...
c newAnimation 
  repeat;
  delay: ... ;
  onStepDo: [ :t | ... ].
^ c
```
