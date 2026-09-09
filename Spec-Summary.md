# 極限純LISP 仕様書（要約）

ホスト: BSL+（式位置の lambda / map / apply / let / local / set! 禁止）  
オブジェクト: 数値なし・DEFINE なし・真リストのみ  
実装コードは置かない。受け入れは §5 の必須テスト。

---

## 1. オブジェクト言語

**値** 記号または真リスト。空リスト `()` はアトムかつリストかつ偽。真は `()` 以外（慣習的に `T`）。自然数 n は記号 `A` を n 個。

**BNF**

```
<expr> ::= () | <symbol>
         | (QUOTE <s-exp>)
         | (COND (<expr> <expr>)*)
         | (LAMBDA (<symbol>*) <expr>)
         | (<expr> <expr>*)
```

LAMBDA 本体は1式。COND に else は無い（キャッチオールは `(QUOTE T)`）。

**特殊形式**（先頭記号を評価する前に判定。初期環境には入れない）

| 形式 | 規則 |
|---|---|
| `(QUOTE s)` | `s` をそのまま返す |
| `(COND (q a)…)` | 最初に空でない `q` の `a` を評価 |
| `(LAMBDA (x…) body)` | クロージャ〈仮引数, body, **生成時環境**〉 |

**基本関数**（引数は評価済み。真偽は `T` / `()` を返す。ホスト Boolean 禁止）

| 名前 | 個数 | 意味 | エラー |
|---|---|---|---|
| CAR / CDR | 1 | 先頭 / 残り | 空・非リスト |
| CONS | 2 | 先頭に付ける | 第2が非リスト |
| ATOM | 1 | 非コンスなら T | なし。**空は T** |
| NULL | 1 | 空なら T | なし |
| EQUAL | 2 | 構造的同一なら T | なし |

**eval(e, env)**  
空 → 空。記号 → lookup。QUOTE / COND / LAMBDA → 上表。その他のリスト → apply(eval(先頭), evlis(残り))。数値など → エラー。

クロージャ適用は生成時環境を拡張する（レキシカル）。呼び出し元環境を使ってはならない。

---

## 2. ホスト側データ

| 名前 | 定義 |
|---|---|
| Atom | 記号 または 空 |
| S-Exp | Atom または （S-Exp . 真リスト） |
| Binding | 〈記号, S-Exp〉 |
| Env | Binding のリスト（先頭が新しい） |
| Primitive | 〈`primitive`, 名前〉 名前 ∈ {CAR,CDR,CONS,ATOM,NULL,EQUAL} |
| Closure | 〈`closure`, 仮引数リスト, 本体, 生成時 Env〉 |
| Proc | Primitive または Closure |
| Clause | 〈質問 S-Exp, 答え S-Exp〉 |

**定数 INITIAL-ENV**  
上記6プリミティブだけ。QUOTE/COND/LAMBDA は無い。

---

## 3. 関数シグネチャ

独立: `lisp-true?` `lookup` `extend-env` `apply-primitive`  
相互再帰: `apply-lisp` `evlis` `evcon` `eval`

（詳細は [Function-Signatures](Function-Signatures) 参照）

---

## 4. 必須テスト（ε = 空）

（詳細は [Required-Tests](Required-Tests) 参照）

---

## 5. 受け入れ

1. ホストが BSL+ で、§3 の8関数がシグネチャどおり存在する  
2. 真偽は T または ε。ATOM(()) = T  
3. §4 がすべて通る。特にレキシカルと自己適用の3件  
4. DEFINE をオブジェクトに持たない

---

出典: https://github.com/bluehive/my-hermes-task-2026/issues/44  
（重複可・ユーザーのノート代わり）
