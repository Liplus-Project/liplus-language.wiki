# parallel-subagent-eval model floor

## Question

brake 1 (parallel-subagent-eval) の評価品質の床（評価者のモデル能力）をどう保証するか。専用 custom agent を用意すべきか。

## Current resolution

床は per-call で固定する。eval subagent の spawn ごとに Agent ツールの `model` パラメータを明示指定する（暗黙の親モデル継承は禁止）。**床かつ既定 = `sonnet`。上位クラス（`opus` / `fable`）の明示指定は許容するが既定ではない。`haiku` は床未満として禁止。** custom-agent frontmatter `model:` ピン留めは不採用。

床の値は #1532 で opus 級から sonnet 級へ引き下げられ、#1482 の opus 級床を supersede した。per-call 明示指定・暗黙継承禁止・frontmatter 非使用の三点は、床の値とは独立した設計判断として維持されている。

## Edges

- supersedes: #1482 の opus 級床決定。同一エントリ内で値のみ更新し、方式（per-call 明示指定）は不変。
- depends on [parallel-subagent-eval three-axis decomposition](parallel-subagent-eval-three-axis-decomposition) — N/M/P の spawn 設計を前提に、per-spawn のモデル品質制約を直交軸として追加する判断。
- 同時に確立: Agent ツールで spawn される全区分（一般委譲 / brake 1 評価者 / brake 2 L1 root-criteria evaluator / dialogue-evaluator）が同一の sonnet 床を共有する。区分ごとの例外を置かない。

## Background

**第一段階（#1482、2026-06-12）**: spawn 手順にモデル指定が無い構造では親セッションのモデルを暗黙継承するため、親が sub-opus (sonnet / haiku) で動く session では評価床が静かに下がる穴があった。per-call 明示指定 + opus 級床で塞いだ。

**第二段階（#1532、2026-07-25）**: サブスクリプションプラン変更によりトークン予算が縮小。判断層（親）を Opus に保ったまま、サブエージェントを全て Sonnet に落とす方針を Master が決定。根拠は実運用観測 — Li+ 全体を Sonnet で運用した期間に regression が観測されておらず、かつ当該期間は親モデルも Sonnet であったため brake 1 の実効床は既に Sonnet に下がっていた。すなわち「床を下げた状態」の実地データが判断に先行して存在していた。

## Constraints

- 本スキルの subagent には judge 型（軸質問に答える評価者）と probe 型（素の subagent の現在挙動そのものが観測対象）が混在する。
- custom-agent file の body は subagent の system prompt = identity を置換するため、probe 型の観測対象を変質させる。per-call `model` パラメータは context / identity 面を一切変えない。この非対称が方式選択の根拠であり、床の値が変わっても不変。
- Claude Code の Agent ツールに per-call `model` パラメータが存在する（省略 = 親継承）。非対応ホストでは床未満 session で brake 1 を満たせない（床を満たす session から実行）。
- N=3 の評価者数下限は本判断と直交する。#1296 の実証根拠は sample count の軸であってモデル階層の軸ではない。床を下げても数は下げない。

## Conclusion

- 採用 = per-call 明示指定 + **sonnet 級床** + 上位クラス許容（既定ではない）。
- 不採用 = custom-agent frontmatter `model:` ピン留め。judge / probe 混在が理由であり、judge 型専用エージェントとしての将来採用までは否定しない。
- 床引き下げの検証は、引き下げ後の床（sonnet 評価者 N=3）を先取り適用して実施した。3ラウンドを要し、軸2（陳腐化参照）で 3/3 一致、軸4（幅上限の recall 依存）で 3/3 一致の指摘が出ている。sonnet 評価者が Li+ 自身のルール（`rules/model/subtractive-structural-beauty.md` の procedure-vs-structure 条項）を引いて構造的弱点を指摘した点が、床引き下げ判断に対する実地の裏付けとなっている。
- 残余: 最終ラウンドの修正後に brake 1 を再実行していない（Master 判断による deviation）。post-merge 2週間観測に回している。

## Related

- issue #1482 / PR #1483（第一段階）
- issue #1532 / PR #1533（第二段階、本エントリの現行値）
- issue #1534（#1533 で追加した並列幅上限が recall 依存である件。構造的強制への置き換えを追跡）
- [l1 brake2 root criteria evaluator](l1-brake2-root-criteria-evaluator) — brake 2 も #1532 で同じ sonnet 床に揃えられた。custom agent 成立の根拠（judge 専用 surface）は不変。
- [parallel-subagent-eval cost acceptance](parallel-subagent-eval-cost-acceptance)
