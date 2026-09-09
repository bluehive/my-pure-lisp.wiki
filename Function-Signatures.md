# 関数シグネチャ

## 独立関数
- `lisp-true?` : S-Exp → Boolean（空だけ #false、記号 NIL は真）
- `lookup` : Symbol × Env → S-Exp（先頭から検索、未束縛はエラー）
- `extend-env` : [List-of Symbol] × [List-of S-Exp] × Env → Env（左から対にして先頭へ、個数不一致はエラー、0引数合法）
- `apply-primitive` : PrimitiveName × [List-of S-Exp] → S-Exp（§1 の基本関数）

## 相互再帰関数
- `apply-lisp` : Proc × [List-of S-Exp] → S-Exp
  - primitive → apply-primitive
  - closure → eval(本体, extend(仮引数, 引数, **生成時env**))
- `evlis` : [List-of S-Exp] × Env → [List-of S-Exp]（左から eval）
- `evcon` : [List-of Clause] × Env → S-Exp（最初の真の答え、節が尽きればエラー）
- `eval` : S-Exp × Env → S-Exp（§1 の評価規則）

ホストの cond/if には lisp-true? を通した Boolean だけを渡す。

（ノート代わり・重複可、出典: Issue #44）
