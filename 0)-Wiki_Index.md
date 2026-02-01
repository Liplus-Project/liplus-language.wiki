# Li+ Wiki インデックス

このページは、Li+ Wiki 全体の構造と役割分担を示すインデックスです。

各 Wiki ページは、
その内容が **どのように扱われるべきか** によって
以下のいずれか一つに分類されます。

この分類は方針ではなく **構造上の制約** です。

Page番号：0–7 は Li+ operational reference / A–D は human context

---

## Executable（実行可）

これらのページは、
AI が **実行・検証・再現性確認** に使用してよい文書です。

Li+.md 本体の外にありますが、
Li+ の実行空間の一部として扱われます。

- Semantics – The Li Execution Loop  
- Time Semantics  
- Roles in Li  
- Practical Log of Reality-Driven AI Development (Li)  
- Li Inheritance Post-AI Reproducibility Test（minimum 8 cases）

---

## Referential（参照専用）

これらのページは、
**読んで理解することはできるが、
実行・判断・制約には使用してはならない** 文書です。

主に、人間が環境を整えたり、
全体像を把握するための補助資料です。

- Repository Requirements  
- Quick Start with CI（5 Minutes）  
- Example – A Hypothetical Li Project  

---

## Human-only（人間専用）

これらのページは、
**人間向けの説明・思想・案内**を目的としたものです。

AI はこれらを
実行ルール・判断材料・制約として
使用してはなりません。

- Design Philosophy  
- Policy & Conventions  
- FAQ  
- Home  

---

## 分類ルール

- すべての Wiki ページは、
  必ずいずれか一つの分類に属します。
- 複数の分類に同時に属することはできません。
- 分類を変更する場合は、
  構造変更として Issue やコミットメッセージに残すことを推奨します。

このインデックスは、
以下を明確に分離するために存在します。

- 実行されるもの  
- 参照されるだけのもの  
- 人間の理解のためのもの