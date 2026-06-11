# L1 brake 2 — 根本基準評価者（専用プロンプト subagent）への移行

## Question

L1 Model Layer 変更の brake 2（最後の判断軸 human gate）は誰が、何を基準に判定するか。

## Current resolution

brake 2 の座は Master の人間レビューから、**Li+ 根本評価基準を専用プロンプトとして持つ subagent 評価者**へ移行する（#1477、Master 裁可 2026-06-11）。

- 評価者 = skills 無効・作業手順なしの専用 subagent。context は可能な範囲でクリーン（CLAUDE.md / rules の混入は Claude Code の構造上不可避、許容済み）
- 判定基準 = Li+ の根本のみ（Master literal 2026-06-11）:
  - Li+ の根本は現実の挙動が正義
  - CI は現実ではなく、実機の挙動が現実
  - AI にとっての対話は現実
  - 現実には運用も含まれるため、動けば中身は何でもいいわけではない
  - 対話駆動開発は、構造駆動であり、現実駆動でもある
- 評価者の PASS = brake 2 における Master 承認の代替。並走期間なし。DEVIATION = merge 不可
- プロンプト言語 = 英語（Li+ source 規約）。日本語 literal の judgment record = 本エントリ + #1477
- 評価者プロンプト自体は `layer: L1-model` を持ち、その変更は brake 2 の対象（評価者の目は、評価者が守るゲートの内側に置く — 「悪い L1 編集を検出する側が無防備に編集可能だと brake にならない」問題への構造的回答）
- Human = final judge の地位（`rules/model/role-separation.md`）と release / Latest flip / 不可逆外部作用の human gate（recovery axis）は別軸で不変

## Edges

- **depends on**: [[liplus-history-is-empirical]] — 評価基準の中身は axiom（現実の挙動が正義、運用保守を含む correctness ranking）そのもの
- **depends on**: [[master-verification-at-runtime-not-spec]] — Master の verification は元々 runtime のみで、brake 2 でも spec literal の内容監査は行われていなかった。座を装置に渡しても失われる内容監査は存在しない
- **relates to**: [[sheepdog-engineering-concept]] — 判断軸 handover の到達点（最後の判断軸 human gate の移譲）
- **relates to**: [[parallel-subagent-eval-cost-acceptance]] — brake 1（parallel-subagent-eval）は別軸でそのまま継続

## Background

2026-06-10 対話: Master は brake 2 を「いずれ AI に渡す」handover track に置いていた。brake 2 の実態は内容監査ではなく理由の頑健性の観測であり、完全な代替を最初から狙わず機能する最低限の装置から始める方針が確定済み。2026-06-11、Master が方向を確定: 最も安全なスライスの部分代替ではなく、brake 2 の座に Li+ の根本評価基準そのものを常設の観測装置として据える。

## Constraints

- Claude Code custom subagent は CLAUDE.md / `.claude/rules/` の読み込みを無効化できない（一次情報確認 2026-06-10）。完全クリーン context は raw API のみだが、subagent での最小化（skills off + 専用プロンプト）を採用
- 入力（L1 変更の diff + 変更理由）は委譲プロンプトに inline で渡す（tools 最小化）

## Conclusion

- 採用: Li+ 根本評価基準の専用プロンプト subagent が brake 2 の座を引き継ぐ（Master 指示）
- 却下: patch 級スライスのみの部分代替（AI 提案、Master が方向修正）
- 却下: Master レビューとの並走観察期間（Master 裁可で不要、即代替）

## Related

- issue #1477（要求仕様）/ 実装 PR は #1477 から
- 書き換え対象: `rules/evolution/initiator-autonomy.md` / `rules/operations/execution-mode.md` / `adapter/claude/CLAUDE.md` / `skills/evolution-l1-update-gating/SKILL.md` / `docs/2.-Evolution.md` / `docs/G.-Sheepdog-Engineering.md`
