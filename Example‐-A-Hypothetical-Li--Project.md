[Referential]

This document is for reference only.
It illustrates an example workflow
and MUST NOT be treated as an execution rule.

---
# 仮想プロジェクト導入例

このページでは、  
**架空のプロジェクトを使って Li+ がどのように回るか**を示します。

ここに書かれている内容は、  
「正解」でも「推奨構成」でもありません。

目的はただ一つです。

> **Li+ が、現実とどう向き合うかを具体的に見ること**

---

## Project Overview

### Hypothetical Project: `ping-checker`

目的：

- 定期的にサーバーへ ping を送る
- 応答がなければログに残す
- それ以上の機能は持たない

制約：

- 単一バイナリ
- 外部サービスなし
- 高可用性は考えない（Far Future）

---

## Step 1: Initial Hypothesis (Issue)

最初の Issue は、次のように書かれます。

Title: 英語(ascii)
```
Hypothesis: detect unreachable host via ping
```

Description:日本語（マルチランゲージ）
```
Hypothesis: the program can detect if a host is unreachable by sending ping

Constraint: simple implementation, no retries

Non-goal: alerting, notification, or metrics
```

ここで重要なのは：

- 完成像を書かない
- 将来の拡張を設計しない
- 「やらないこと」を明示する

---

## Step 2: AI Implementation

AI は Issue を読み、次を生成します。

- シンプルな ping 実装
- 最低限のログ出力
- 実行用 CI

この時点で：

- 実装の美しさは評価しない
- 網羅性も気にしない

**実行できること**だけが重要です。

---
コミットメッセージ
タイトル：
```
英語（ascii）
```
本文：
```
日本語（マルチランゲージ）issue番号を追加
```

---
PR タイトル：
```
英語（ascii）
```
本文：
```
要約のみ。日本語（マルチランゲージ）issue番号を追加
```
---

マージリクエスト githubの自動生成のまま

実装：
全文・段落差し替え版：できればセクション単位でコピペが楽なコード形式（よって中身にはできればコード形式は使わない）、必要な場合は全文

Li+.md：pal語で、
コーディングルールは他のAIも読みやすいように。また重複排除・役割の分離化を基本方針とする
コアには基本方針、汎用可能な物だけ。
環境依存系（github.ChatGPT）に関してはWIKIに置いて、読ませる方針で。
その為のWIKIが必要な場合は人間に聞くこと。

WIKIは日本語で。コード形式は内部で使わない（マルチランゲージ・コード形式）

---

## Step 3: Execution

CI が実行されます。

結果：

- 正常なホスト → success
- 存在しないホスト → timeout / error

CI は判断しません。  
ただ結果を返します。

---

## Step 4: Observation

人間は次を観察します。

- タイムアウトが長すぎる
- エラー理由がログに出ていない
- 成功と失敗の区別が分かりにくい

ここでは、  
「こうすべきだった」という反省は不要です。

**見えた事実だけ**を扱います。

---

## Step 5: Revision (New Issue)

観察をもとに、新しい Issue を作ります。

Title:英語（ascii）
```
Hypothesis: reduce timeout and improve log clarity
```
Description:日本語（マルチランゲージ）
```
Hypothesis: shorter timeout improves usability

Add constraint: timeout <= 2 seconds

Add requirement: log reason on failure
```

ここで初めて：

- 具体的な制約
- 実行に基づく改善

が導入されます。

---

## Step 6: Repeat or Stop

再び AI が修正し、実行します。

人間は判断します。

- これで十分 → stop
- まだ不満がある → 次の Issue

Li+ は「完成」を定義しません。

---

## About the Future

例えば次のような構想が出るかもしれません。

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
- 失敗は正常な情報
- 改善は証拠からしか生まれない
- 人間が止める

---

## What This Example Is Not

- 完成したアーキテクチャ
- 推奨実装
- ベストプラクティス集

これは **一つの流れ** です。

---

## Summary

この仮想プロジェクトは、  
Li+ が次の問いにどう答えるかを示しています。

> 「今、これは十分か？」

Li+ はその問いを、  
**実行結果だけを材料にして**投げ返します。