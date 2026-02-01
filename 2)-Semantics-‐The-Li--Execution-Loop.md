[Executable]

This document is classified as an Executable Reference.
Its contents MAY be used to guide execution,
validation, and reproducibility within Li+.

---
# Semantics: ループの意味論（How it works）

このページでは、Li+ がどのように機能するか、  
**意味論（Semantics）として定義されている実行ループ**を説明します。

Li+ は構文を持たない言語です。  
その代わり、**思考と実行の進み方そのもの**を定義します。

---

## The Core Loop

Li+ は次の 5 つのステップからなるループを定義します。

1. **SPEC**
2. **IMPLEMENT**
3. **EXECUTE**
4. **OBSERVE**
5. **ADJUST**

このループは、正解に到達するまで回すものではありません。  
**現実とのズレを観測し、修正するためのループ**です。

---

## 1. SPEC — Assumptions and Intent

SPEC は、Issue に書かれた自然言語の仕様です。

- 要件
- 仮説
- 意図
- 制約

SPEC は「正しさ」を表しません。  
**仮説を外に出すための場所**です。

曖昧であることは許容されますが、  
**実行に結びつかない SPEC は意味を持ちません**。

---

## 2. IMPLEMENT — Generated Changes

IMPLEMENT は、AI によって生成される変更です。

- コード
- テスト
- 設定
- ドキュメント（必要な場合）

ここで重要なのは、  
IMPLEMENT は **最終成果物ではない** ということです。

IMPLEMENT はあくまで、

> **実行されるための入力**

に過ぎません。

---

## 3. EXECUTE — Reality Happens Here

EXECUTE は、CI や実行環境での実行を指します。

このステップで初めて、  
AI の仮説が **現実と接触**します。

- 成功する
- 失敗する
- 部分的に動く
- 想定外の挙動を示す

どの結果も価値があります。  
**実行されたという事実そのものが重要**です。

---

## 4. OBSERVE — Evidence Collection

OBSERVE では、実行結果を **証拠として収集**します。

観測対象は次のものです。

- exit codes
- logs
- diffs
- artifacts

ここで行うのは「解釈」ではありません。  
**記録と確認**だけです。

説明や正当化は不要です。

---

## 5. ADJUST — Revision Based on Evidence

ADJUST は、観測された証拠に基づいて行われます。

- 仮説を修正する
- SPEC を更新する
- 実装を変更する
- 制約を追加する

重要なのは、

> **証拠を読まずに修正してはいけない**

という点です。

推論ではなく、  
**実行結果に反応する**ことが求められます。

---

## Loop Characteristics

### Failure Is Normal

Li+ において失敗は異常ではありません。

- 失敗 = 仮説と現実のズレ
- ズレ = 次の修正点

失敗は **デバッグ信号**です。

---

### Termination Is External

このループに「完了条件」は定義されていません。

- 十分に使える
- これ以上回す意味がない
- 人間が受け入れた

いずれも **人間の判断**です。

AI は「完成」を宣言しません。

---

### No Step Is Optional

5 つのステップはすべて必須です。

- SPEC のない IMPLEMENT は行ってはいけません
- EXECUTE のない IMPLEMENT は事実を生みません
- OBSERVE を飛ばした ADJUST は無効です

ステップを省略すると、  
Li+ は成立しません。

---

## Why This Loop Matters

このループによって、Li+ は次を可能にします。

- AI が現実を誤解しても壊れない
- 推論と事実を混同しない
- 人間の判断位置を明確にする

Li+ の意味論は、  
**コードではなく、ループに宿ります**。
