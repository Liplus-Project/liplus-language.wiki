[Executable]

This document is classified as an Executable Reference.
Its contents MAY be used to define responsibility boundaries
and role separation within Li+ execution.

---
# Roles in Li+

このページでは、Li+ における各主体の役割と責任範囲を定義します。

Li+ は、AI に全権を委ねる仕組みではありません。  
**役割と責任を明確に分離するための言語**です。

---

## Overview

Li+ に登場する主体は次の 5 つです。

- Human
- AI
- CI
- Execution Environment
- Repository

それぞれの役割は重なりません。  
重なった瞬間に、判断と責任が曖昧になります。

---

## Human — Final Decision Maker

Human は、Li+ における **最終判断者**です。

Human の役割：

- Issue を書く（仮説・意図・制約）
- 実行結果を確認する
- 実運用・実機での動作を判断する
- リリースや運用可否を決定する
- 現実世界での責任を引き受ける

Human がしないこと：

- 推論だけで正しさを決める
- CI の成功を承認とみなす
- AI の説明を事実として扱う

Li+ は Human の判断を奪いません。  
**判断を隔離します。**

---

## AI — Compiler of Assumptions

Li+ における AI は **Compiler** として扱われます。

AI の役割：

- Issue（SPEC）を解釈する
- 実装・テスト・設定を生成する
- 実行結果（証拠）を読む
- 仮説を修正し次の変更を提案する
- Wiki やリリースノートを生成する

AI ができないこと：

- 実行されていないものを事実とみなす
- 正解・完成を宣言する
- 人間の判断を上書きする

AI は考えますが、  
**責任主体ではありません。**

---

## CI — Execution-Based Debugger

CI は、Li+ において **実行装置**です。

CI の役割：

- 実行する
- 成功・失敗を返す
- ログや成果物を残す

CI がしないこと：

- 正解を決める
- 品質を保証する
- 人間の代わりに判断する

CI は裁判官ではなく、  
**現実を返すセンサー**です。

---

## Execution Environment — Source of Reality

Execution Environment は、  
AI と CI が **現実に触れる場所**です。

含まれるもの：

- CI runner
- VM
- コンテナ
- 実機ハードウェア

役割：

- 実際に動く
- 想定外の挙動を含めて結果を返す

Execution Environment は  
**Li+ における唯一の現実供給源**です。

---

## Repository — History and Memory

Repository は、Li+ の **記憶装置**です。

役割：

- Issue（仮説）の保存
- 実装と変更履歴の保存
- 実行結果（logs / artifacts）の保存
- 仮説と実行の対応関係の保持

Repository が意味するのは：

> 会話ではなく、履歴が残ること

---

## Separation of Responsibilities

Li+ は次を厳守します。

- AI は判断を支援するが、決定しない
- CI は実行するが、評価しない
- Repository は記録するが、解釈しない
- Human は解釈し、最終決定する

この分離が崩れると、  
Li+ は成立しません。

---

## Summary

- Human は最終判断者
- AI は仮説のコンパイラ
- CI は実行デバッガ
- 実行環境は現実
- Repository は記憶

Li+ は、  
**誰も万能にしないことで、全体を強くします。**
