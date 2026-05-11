# Li+ 軽量化 3 件並走 — L1 update gate override の判断記録

## 判断

2026-05-11 セッション内で Li+ 軽量化提案 3 件 (adapter trigger table 削除 / rules-skills 分割 / cold-start hook diff-only 化) を同一セッション内で実装着手する判断を確定。うち (2) `rules/` ↔ `skills/` 分割 は L1 Model Layer の構造変更にあたり、`skills/evolution-l1-update-gating/SKILL.md` の long-horizon 観察要件を Master 明示判断で override する。

## 経緯

同一セッション内で以下の流れが発生した:

1. AI が Li+ 全体に対する正直所感のうち「重い」点 (cold-start での context 消費、rule load = application moment 発火じゃない構造、自己評価ループの echo chamber 経路) を surfacing
2. AI が軽量化 3 案を提案
   - (1) `adapter/claude/CLAUDE.md` の trigger table 削除 (L6 adapter のルーティング重複)
   - (2) `rules/` を「常時必要な不変則」と「発火タイミングで読めば十分な作法」に分け、後者を `skills/` 化 (L1 Model Layer)
   - (3) cold-start hook 出力を session 跨ぎ diff-only 化 (L4 hook)
3. Master が「一旦全部やってみるか 😊」と go-sign
4. AI が echo chamber 懸念 (AI 観測 → AI 蒸留 → AI implement の自己強化経路) を明示 surfacing し、選択肢 A (1 のみ先行 + 2,3 は observation 期間) / B (3 件並走 + (2) gate override 明示) を Master に open question
5. Master が B を選択

## 理由

- 完璧な観察積み上げを待つより、3 並走で挙動観測したほうが学習速度が速い という Master 判断
- echo chamber 防波堤は「観察積み上げを待つ」だけでなく「判断を外部記憶に残す」でも成立する。本エントリがその役割を担う (override の根拠と検証経路を後日再構成できる形で固定)
- 3 案は性質が異なる
  - (1) L6 adapter のルーティング重複削除、可逆・低リスク
  - (3) L4 hook の state-持たせ実装、中規模実装変更
  - (2) のみ L1 spec の構造そのものを動かす — 性質差を認識した上で同時並走を選んだことを明示記録する

## 含意

- 本判断は単発の override であり、`evolution-l1-update-gating` 自体のルール緩和ではない。次回以降の L1 変更提案には gate を通常通り適用する
- 3 件の実装結果は、最低 1 セッション後 (理想は 1〜2 週間) の挙動観測に基づき検証する。観測対象 = 軽量化が「発火確度の低下」とどこでトレードオフしたか
- 観察期間中に regression (実際の rule 発火失敗、subagent の skill 不発火、cold-start orientation 欠落) が観測されれば、対象変更の revert 判断材料となる
- Master の go-sign 即承認に AI が応答する場面 (本ケース) は、application-moment judgment-vs-execution axis (`rules/model/master-interaction.md`) において echo chamber 経路と判別困難なので、override 時は本記録のような外部化を必ず併発させる

## 関連

- `skills/evolution-l1-update-gating/SKILL.md` (override 対象 gate)
- `rules/model/master-interaction.md` (Application-moment judgment-vs-execution axis)
- `c.-semi-auto-release-rule-dogfood.md` (実行 → 観察 dogfood pattern の前例)
- `rules/evolution/promotion-judgment.md` (本来は本ケースの cluster tally tracking 対象だが、同一セッション内 1 回観測のため tally 経路には乗らない)

## メンテナンス

本判断記録は、以下の場合に削除または更新する:

- 観察期間 (2026-05-11 起点、2 週間目安) を経て 3 件の軽量化の実効性が確定したとき (検証結果を関連エントリとして追記、本エントリは「観察済」状態に移行)
- 軽量化変更のいずれかが revert された場合、その記録を本エントリに追記
- 同種の「AI 提案 → 即 Master override → 実装」が複数回観測されるパターンと判明したら、`evolution-l1-update-gating` 側に「自セッション内提案の gate 取扱い」節を追加する材料とする (本記録は当該節への原典として残す)
