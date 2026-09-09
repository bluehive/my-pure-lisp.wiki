# 必須テスト

## ヘルパー
- lisp-true?, lookup, extend-env, apply-primitive の単体テスト

## eval 核
- QUOTE, 記号 lookup, COND, LAMBDA, 基本関数適用

## スコープと再帰（合否を分ける3テスト）
1. レキシカルスコープ必須テスト
2. 自己適用 2+1（リスト複製）
3. 自己適用 length（リスト長）

（詳細は Issue #44 本文参照）

（ノート代わり）
