# オブジェクト言語

（Spec-Summary からの抜粋・詳細版）

## 値
記号または真リスト。空リスト `()` はアトムかつリストかつ偽。真は `()` 以外（慣習的に `T`）。

## BNF
```
<expr> ::= () | <symbol>
         | (QUOTE <s-exp>)
         | (COND (<expr> <expr>)*)
         | (LAMBDA (<symbol>*) <expr>)
         | (<expr> <expr>*)
```

## 特殊形式
- QUOTE, COND, LAMBDA

## 基本関数
CAR, CDR, CONS, ATOM, NULL, EQUAL（詳細は Spec-Summary 参照）

（ノート代わり・重複可）
