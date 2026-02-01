[Referential]

This document is for reference only.
It illustrates a possible Li+ workflow
and MUST NOT be treated as an execution rule.

---

このページは、  
**Li+ が現実とどのように向き合い、どう回り続けるか**を  
一つの仮想プロジェクトを通して示します。

ここに書かれている内容は：

- 正解ではありません
- 推奨構成でもありません
- 従う必要もありません

目的はただ一つです。

**Li+ の「流れ」を具体的に見ること。**

---

## Project Overview

### Hypothetical Project: ping-checker

目的：

- 定期的にサーバーへ ping を送る
- 応答がなければログに残す
- それ以上の機能は持たない

前提と制約：

- 単一バイナリ
- 外部サービスなし
- 高可用性は考えない（Far Future）

ここでは、  
**小さく・単純に始められる題材**だけを選びます。

---

## Step 1: Initial Hypothesis (Issue)

最初の Issue は完成像ではありません。  
**仮説**です。

Issue Title（英語 / ASCII）  
Hypothesis: detect unreachable host via ping

Issue Description（日本語・マルチランゲージ）

- 仮説：ping を送ることでホストが到達不能か判別できる
- 制約：シンプルな実装、リトライなし
- 非目標：通知、アラート、メトリクスは扱わない

この時点で大切なのは：

- 未来を設計しない
- 拡張を考えない
- やらないことを先に決める

---

## Step 2: AI Implementation

AI は Issue を読み、実装を生成します。

- シンプルな ping 実装
- 最低限のログ出力
- 実行用 CI

この段階では：

- コードの美しさは評価しません
- 網羅性も気にしません

**実行できるかどうか**、それだけが重要です。

---

## Commit / Pull Request（記録として）

ここで残されるのは、判断ではなく**記録**です。

### Commit

- タイトル：英語（ASCII）
- 本文：日本語（マルチランゲージ）＋ Issue 番号

### Pull Request

- タイトル：英語（ASCII）
- 本文：2〜3 行の要約のみ
- 関連する Issue 番号は必ず記載する

PR では：

- 実装の正当化はしません
- 思想や背景の説明は書きません
- 「何が変わったか」だけを残します

これは、  
後から人間が履歴を素早く理解するための選択肢です。

---

## Step 3: Execution

CI が実行されます。

結果の例：

- 正常なホスト → success
- 存在しないホスト → timeout / error

CI は判断しません。  
**ただ、現実を返します。**

---

## Step 4: Observation

人間が観察します。

- タイムアウトが長すぎる
- エラー理由が分からない
- 成功と失敗の違いが見えにくい

ここでは：

- 反省しません
- 正解探しをしません

**見えた事実だけ**を扱います。

---

## Step 5: Revision (New Issue)

観察をもとに、新しい Issue を作ります。

Issue Title（英語 / ASCII）  
Hypothesis: reduce timeout and improve log clarity

Issue Description（日本語・マルチランゲージ）

- 仮説：タイムアウトを短くすると使いやすくなる
- 追加制約：timeout は 2 秒以下
- 追加要件：失敗理由をログに出力する

ここで初めて：

- 具体的な制約
- 実行に基づく改善

が導入されます。

---

## Step 6: Repeat or Stop

AI が修正し、再び実行します。

人間が判断します。

- これで十分 → stop
- まだ違和感がある → 次の Issue

Li+ は完成を定義しません。

---

## Workflow Note: CD Snapshot Tagging

このワークフローでは、  
CI 成功時の状態を「スナップショット」として残すために  
CD による自動タグ付けを行う場合があります。

このタグは：

- リリースを意味しません
- 品質を保証しません
- ただ「その時点で実行可能だった」という事実を示します

### Snapshot Tag Format

build-YYYY-MM-DD.N

- 日付は日本時間（Asia/Tokyo）を基準とします
- 同一日の中で、作成順に連番を付与します
- CI（li-ci）が成功した push のみが対象です

この仕組みも、  
採用するかどうかは人間が決めます。

---

## About the Future

例えば、次のような構想が浮かぶかもしれません。

- 通知を送りたい
- 複数ホストを扱いたい
- メトリクスを集めたい

これらはすべて **Far Future** です。

- Issue に書いてもよい
- しかし設計してはいけません
- 現在の判断に影響させてはいけません

---

## What This Example Shows

この例が示しているのは：

- Li+ は小さく始まる
- 実行がすべての起点になる
- 失敗は正常な情報である
- 改善は証拠からしか生まれない
- 最後に止めるのは人間

---

## What This Example Is Not

- 完成したアーキテクチャ
- ベストプラクティス集
- 守るべき手順書

これは **一つの流れ** です。

---

## Summary

この Workflow Example は、  
Li+ が次の問いにどう答えるかを示しています。

**今、これは十分か？**

Li+ はその問いを、  
**実行結果だけを材料にして**人間に返します。

---
NOTE:
This page is intentionally written without internal code blocks.
When copying or editing this document,
DO NOT embed code fences inside the content,
as they may break copy/paste flows across tools.
(This is part of the workflow itself.)