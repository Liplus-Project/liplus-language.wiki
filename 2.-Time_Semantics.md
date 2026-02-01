[Executable]

This document is classified as an Executable Reference.
Its contents MAY be used to guide execution timing,
scope boundaries, and future-related constraints within Li+.

---
# Time Semantics: 未来の扱い

このページでは、Li+ が **時間と未来をどのように扱うか**を定義します。

これは v0.3 で導入された最も重要な意味論であり、  
AI が「未来を設計しすぎて暴走する」ことを防ぐための中核ルールです。

---

## Why Time Semantics Exists

人間と AI は、未来の扱い方が根本的に異なります。

- 人間にとって未来は  
  - 発想
  - メモ
  - 雑談
  - 可能性の置き場
- AI にとって未来は  
  - 未完了タスク
  - 解くべき問題
  - 達成すべき目標

この差を明示的に定義しないと、  
AI は未来の話を **現在の設計目標** と誤解します。

Time Semantics は、その誤解を防ぐために存在します。

---

## Three Time Domains in Li+

Li+ は、時間を次の 3 つの領域に分けて扱います。

- **Present**
- **Near Future**
- **Far Future**

この分類は「時間の長さ」ではなく、  
**実行可能性**によって決まります。

---

## Present — Executable Reality

Present は、現在の実行可能な状態です。

含まれるもの：

- 現在の仕様（SPEC）
- 実装（コード・設定）
- 実行環境
- 観測済みの証拠（logs / diffs / artifacts）

Present に属するものだけが、  
**直接実行でき、事実を生みます。**

---

## Near Future — Predictable Execution

Near Future は、Present から **実行結果を予測できる未来**です。

例：

- 次の CI 実行結果
- この変更を入れた場合の挙動
- 既存テスト下での振る舞い

Near Future について、AI は次のことができます。

- 実行結果を予測する
- 失敗や影響を推測する
- リスクを言語化する

ただし、Near Future は：

> **設計目標ではありません。**

Near Future はあくまで  
**実行の予測**であり、最適化対象ではありません。

---

## Far Future — Schedule Only

Far Future は、実行条件が未定義な未来です。

例：

- 将来やりたい構想
- 次のフェーズの目標
- 抽象的な完成像
- まだ Issue 化されていないアイデア

Far Future に属するものは：

- 実行できない
- 予測できない
- 検証できない

したがって、Far Future は：

- **設計してはいけない**
- **最適化してはいけない**
- **現在の判断に影響させてはいけない**

Far Future は **スケジュールとしてのみ保持**されます。

---

## Forbidden Behavior

次の行為は、Li+ において明確に禁止されます。

- Far Future を前提に現在の構造を設計する
- Far Future のために最適化を行う
- Far Future を「達成すべき目標」として扱う

これらが発生した場合、

> **推論は停止され、人間の明示的な確認が必要**です。

---

## Activation of the Future

Far Future は、次の条件を満たしたときにのみ  
Near Future へ昇格できます。

- 人間によって明示的に指定される
- Issue として具体化される
- 実行条件が定義される

このとき初めて、  
未来は **設計対象**になります。

---

## Why This Matters

Time Semantics により、Li+ は次を可能にします。

- 人間が自由に未来を語れる
- AI が未来に引きずられない
- 設計と妄想を混同しない
- 「今やらない」を安全に宣言できる

Li+ において、

> **未来は危険な情報である**

だからこそ、  
未来の扱い方は意味論として定義されます。

---

## Summary

- Present は実行される
- Near Future は予測される
- Far Future は予定として保管される

> **予測できない未来は、設計してはならない**

これが Li+ v0.3 の時間意味論です。
