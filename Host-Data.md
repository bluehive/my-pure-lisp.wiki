# ホスト側データ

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

（ノート代わり・重複可、出典: Issue #44）
