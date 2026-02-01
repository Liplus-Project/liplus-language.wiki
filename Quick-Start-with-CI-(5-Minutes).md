[Referential]

This document is for reference only.
It MUST NOT influence execution behavior,
decision-making, or constraints in Li+.

---
This page demonstrates a minimal Li+ execution loop using CI.

このページでは、  
**最小構成で Li+ を体験する方法**を紹介します。

ここでの目的は理解ではありません。  
**「あ、こうやって回るのか」を体感すること**です。

---

## What You Will Get

この Quick Start を終えると、次が分かります。

- Li+ の基本ループがどう回るか
- CI が「承認」ではなく「証拠生成器」であること
- AI がどこで止まり、どこで修正するか

---

## Step 0: 前提条件

- GitHub リポジトリ（新規でも既存でも可）
- GitHub Actions が使えること
- AI（ChatGPT 等）を使用できること

使用する言語やフレームワークは問いません。

---

## Step 1: Add Li+.md

リポジトリのルートに `Li+.md` を追加します。

中身はこのプロジェクトの `Li+.md` をそのままコピーしてください。

> このファイルは **AI 向けの憲法**です。  
> 人間が毎回読む必要はありません。

---

## Step 2: Write an Issue (SPEC)

Issue を 1 つ作成します。

例：

Title: Hypothesis: output "hello" from the program

Description:

Hypothesis: the program should print "hello"

Constraint: no external dependencies

Non-goal: no error handling for now


重要なのは：

- 完璧である必要はない
- 命令ではなく仮説である
- 「今はやらないこと」を書いてよい

---

## Step 3: Let AI Implement

AI に次のように依頼します。

> Implement the Issue following Li+.md.  
> Generate code and a minimal CI workflow.

AI は以下を生成します：

- プログラムコード
- テスト（任意）
- GitHub Actions workflow

---

## Step 4: Execute with CI

生成された workflow を push します。

CI が実行され、結果が残ります。

ここで見るべきもの：

- 成功 / 失敗
- ログ
- 生成物（あれば）

この時点では、  
**成功かどうかは重要ではありません。**

---

## Step 5: Observe the Evidence

CI の結果を観察します。

- 実行されたか？
- 何が起きたか？
- 想定と違う点はあるか？

ここでは「説明」を信じません。  
**ログと結果だけを見ます。**

---

## Step 6: Adjust or Stop

ここで人間が判断します。

- もう十分 → 止める
- 何かズレている → Issue を更新する
- 試したい仮説がある → 新しい Issue を作る

AI は **完成を宣言しません**。  
止めるのは人間です。

---

## Minimal CI Example

以下は最小の GitHub Actions 例です。

```yaml
name: li-plus-ci

on:
  push:
    branches: [ main ]

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run program
        run: |
          echo "hello"
```
この CI は：
品質を保証しません
正しさを判断しません
実行してログを残すだけです
それで十分です。

What Just Happened
あなたは今：仮説を書き（Issue）
AI に実装させ
実行し
証拠を観測し
人間として止まりました

これが Li+ の最小ループです。

Next Steps
- 実際のプロジェクトに適用する
- テストを追加する
- 実行環境を変える
- Far Future を Issue に書いてみる（設計しない）

詳しい思想は次を参照してください。

- Design Philosophy
- Semantics
- Time Semantics

---