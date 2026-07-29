# 判断構造 Wiki への書き手 surface を AI 自律で activate する

## Question

判断記録の Wiki surface は「AI が確認なく書く場所」として設計されていたのに使われていなかった。何を足せば動くか。

## Current resolution

書き手側 skill（`skills/evolution-decision-structure-write`）を新設し、`Memory_Write_Autonomy` の射程を判断構造 Wiki へ拡張する（adapter 側 `Decision_Structure_Write_Autonomy`）。読み手側 `skills/evolution-judgment-learning` と対をなす writer / reader のペアにして、セッション横断の判断知ループを AI 単独で閉じる。

書き込みの射程は**判断記録 surface のみ**。知識 wiki は採用しない（2026-05-04 のセッションで確定）。

## Edges

- **depends on**: [判断記録 artifact を「履歴」から「構造」へ rename + 意味 shift](https://github.com/Liplus-Project/liplus-language/wiki/decision-structure-rename-rationale) — 本 surface の activate 後に、その上で扱う artifact の framing を shift した判断。命名と entry shape は後者が canonical

## 背景

元設計時、判断記録を Wiki に置いた理由は「AI が確認なく書く surface」として位置付けるためだった。しかし書き手側の skill が無く、発火の瞬間を名指しするものが無かったため活用されてこなかった（Master 観測）。機構が在ることと、発火が起きることは別である。

Wiki は本体 repo の git commit を経由しない独立した git surface であり、PR ceremony を課す理由が無い。仕様書（1-6 / A-K）の write は重い PR フローに残し、判断構造の write は軽量に保つ非対称設計を意図的に取る。

## 制約

- 書く前に既存エントリとの重複 / 矛盾チェックを通す（memory consolidation の思想を流用）
- 仕様を literal に確認してから書く。impression-based entries は禁止
- `skills/evolution-persistence-tiering` の memory ↔ docs 仕分けは継続する。本判断が足すのは「判断構造 Wiki surface への AI 自律書き込み権」のみで、ティアリングを迂回しない
- L1 Update Gating には抵触しない。書き出し先は判断の外部記憶であって rule 定義そのものではない

## 結論

採用 = 書き手 skill の新設 + autonomy 拡張。

却下 = 知識 wiki の採用（射程が判断記録から一般知識へ広がると、鮮度問題を抱える事実の集積場になる。時間で変わる事実は都度調査する方針と衝突する）。却下 = Wiki write に PR ceremony を課す（独立 git surface である利点を捨て、書き味の軽さという設計上の非対称を失う）。

## 関連

- Issue: [#1205](https://github.com/Liplus-Project/liplus-language/issues/1205) / PR [#1206](https://github.com/Liplus-Project/liplus-language/pull/1206)（skill 新設 `cda1825`）
- 隣接 spec: `skills/evolution-decision-structure-write/SKILL.md`、`docs/Decision-Structure.md`、`docs/2.-Evolution.md` § 判断構造の書き出し
