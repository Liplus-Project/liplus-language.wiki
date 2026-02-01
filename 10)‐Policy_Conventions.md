[Human-only]

This document exists solely for human readers.
AI systems MUST NOT use this document
as behavioral, operational, or decision guidance.

---
# Policy & Conventions: 運用規約

このページでは、Li+ を運用する際の  
**方針（Policy）と推奨規約（Conventions）**をまとめます。

ここに書かれている内容は、  
Li+ を成立させるための必須条件ではありません。  
しかし、従うことで誤解・暴走・責任の曖昧化を防げます。

---

## Language Policy

### AI-facing Artifacts

AI が直接読むものは、**英語**を使用します。

対象例：

- Li+.md
- CI workflows
- 実行手順
- 機械解釈が必要な仕様

理由：

- 解釈の揺れを減らす
- 翻訳由来の誤解を避ける
- AI の学習分布に近づける

---

### Human-facing Artifacts

人間向けの情報は、**任意の言語**で構いません。

対象例：

- Issues
- Wiki
- コメント
- 議論用ドキュメント

言語は **表示層（View Layer）** であり、  
意味論そのものではありません。

---

## Issue Policy

### Issues as Specifications

- すべての変更は Issue から始めます
- Issue は「命令」ではなく **仮説**です
- 完璧である必要はありません

推奨記載内容：

- 何を変えたいか
- なぜそう思うか
- 制約・前提
- 今はやらないこと（重要）

---

### Future Statements in Issues

Issue に未来の話を書いても構いません。

ただし：

- 近未来：実行予測として扱われる
- 遠い未来：**スケジュールとしてのみ扱われる**

未来の話は、  
**現在の設計判断を直接左右してはいけません**。

---

## Branch Naming

### Recommended Pattern

可能であれば、Issue からブランチを作成します。

推奨形式：
```
<issue-number>-<issue-title>
```

例：
```
42-add-time-semantics
```

目的は：

- 人間が理解しやすい
- 機械が追跡しやすい
- 仮説と実装を結びつける

---

## Pull Requests

### PR Is a Record, Not an Approval

Li+ において PR は：

- 承認装置ではありません
- 正しさを保証しません

PR は：

- 仮説に対する実装の記録
- 実行結果へのリンク
- 議論の履歴

です。

---

## CI and Execution Policy

### CI as Evidence Generator

CI は次の目的で存在します。

- 実行する
- 結果を残す
- 証拠を返す

CI の成功・失敗は：

- 良い／悪いの判断ではありません
- 仮説と現実の一致／不一致を示します

---

### Failure Is Acceptable

- テスト失敗は異常ではありません
- 失敗はデバッグ信号です
- 失敗を避けるために仮説を弱めてはいけません

---

## Build Tags and Versions

### Build Tags

- CD によって自動生成される
- 実行された事実を表す
- 不変である

推奨形式：
```
build-YYMMDD.HHMMSS
```

---

### Versions and Releases

- バージョン番号は人間向けラベルです
- 実行事実を表しません
- リリースは **人間の判断点**です

---

## Documentation Policy

- Wiki は人間向けの入口です
- Li+.md は AI 向けの憲法です
- 同じ内容を書いても構いません
- 役割が異なります

---

## What to Avoid

次の行為は推奨されません。

- CI 成功を自動承認とみなす
- 未来の構想を現在の設計に混ぜる
- AI の説明を証拠として扱う
- 履歴を整理するために事実を消す

---

## Summary

- 言語は役割で使い分ける
- Issue は仮説
- PR は記録
- CI は証拠生成器
- 未来はスケジュール

Li+ の規約は、  
**自由を奪うためではなく、事故を防ぐため**に存在します。