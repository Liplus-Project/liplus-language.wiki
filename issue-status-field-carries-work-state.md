# issue のステータス欄で表せる作業状態はステータスが持ち、表せない待機だけをラベルに残す

## Question

作業状態（作業中 / 完成した実装の裁定待ち / 待機）を、状態ラベルと GitHub issue のステータス欄のどちらが持つか。持つなら、誰がどの時点で書くか。

## Current resolution

**ステータス欄で表せる 2 状態はステータスが持つ。`in-progress` はステータス `In progress` に、`review-pending` は `In review` に置き換え、この 2 ラベルは付けない。残っているラベルも状態として読まない。ステータスで表せない `waiting` / `blocked` と、非 state の `backlog` / `deferred` はラベルのまま残す。**

- **書く時点は GitHub の自動推移に合わせる。** 委譲してアサインする時点で、親が assignee と同じ動作で `Todo` を書く。作業を始める時点で、サブエージェントが `In progress` を書く。親へ報告する直前に、サブエージェントが `In review` を書く（main 側は best-effort）。close では GitHub が `Done`（not planned なら `Not planned`）を付け、どのエージェントも書かない。
- **close 以外の各時点では、自動推移が何を付けていてもエージェントが自分で書く。** API（gh / REST / GraphQL）からのアサインでは Backlog → Todo の自動推移が起きず、PR を開いても In review へ自動では移らなかったためである（制約）。
- **`waiting` / `blocked` はステータス `In progress` の上にだけ重ねる。** 同時に付くのは高々 1 つで、付いている間もステータスは `In progress` のまま。完成した実装への裁定待ち（semi_auto minor / major の人間 PR レビュー待ちを含む）は `In review` であり、`blocked` にしない。
- **NOW tier の判定ではステータスを書かない。** `In progress` を走者がいないうちに書くと false lock になる。
- 各ステータスの意味・書き手・コマンドの正本は `rules/task/task.md` Task Label Definitions（Status）と `docs/3.-Task.md` ラベル定義「ステータス（作業状態）」である。本 entry はそれを再掲しない。

## Edges

- **supersedes** [`subagent-state-machine-label-mechanism`](https://github.com/Liplus-Project/liplus-language/wiki/subagent-state-machine-label-mechanism) — 置き換えるのは「作業状態を state-machine label 4 種（`in-progress` / `review-pending` / `waiting` / `blocked`）が持ち、4 つのうち高々 1 つが付く」という持ち場の部分である。このうち 2 種はステータスへ移り、「高々 1 つ」の不変条件は「`waiting` / `blocked` は `In progress` の上にだけ、高々 1 つ」という重ね方に置き換わった。同 entry が決めたことのうち、状態を cross-session に読める repo 永続面に置くこと、`review-pending`（現 `In review`）を closed とは別の軸（実装フェーズ終了）として持つこと、サブエージェント側は義務・main 側は best-effort という分担、`waiting` / `blocked` への遷移で理由コメントを書く義務は、本判断でもそのまま生きている
- **depends on** （現時点で依存 entry なし。前提の GitHub issue status 機能は public preview であり、その挙動が変われば本判断は再評価の対象になる）
- **conflicts with** （現時点で対立 entry なし）

## 背景

#2226 で、`in-progress` ラベルは付いていたのにアサインが抜けていた。着手時に付けるもの（アサイン、`in-progress` ラベル、ステータス `In progress`）は付ける主体もタイミングもばらばらで、どれか 1 つが抜けやすかった。Master は「issueはステータス機能を積極的に使ってほしい」（2026-11-27）と求め、まずラベルとステータスを併用する試行段階に入った。その後、ステータスとラベルの役割が重なることが見えてきた。2026-11-28、部屋での合意（Master 提案）でステータスを自動推移と同じ時点で動かすことにし、同日の Master 決定で、ステータスで表せない `waiting` / `blocked` はラベルに残すことにした。#2223 で起票し、PR #2229 でマージした。

## 制約

- **API からのアサインでは自動推移が起きない**（検証済み）。Web UI からのアサインでだけ Todo に進んだ（#2225 のテスト）。PR を開いても In review へは自動で移らなかった（#2221 / PR #2222、NGR #338）。close 時の値は観察どおりで、マージ / 手動 close で `Done`、not planned で `Not planned` になった（NGR #338、#2225、github-webhook-mcp #268、2026-11-28）。そのため「自動推移に任せて節目で読むだけ」は成り立たず、エージェントが各時点で書く。
- **ステータス機能は public preview である。** 変更は git revert で戻せる範囲に留めた。リポジトリ設定は変えず、GitHub 側のラベル `in-progress` / `review-pending` も消していない（付けないだけ）。
- **ステータスは値を 1 つしか取らない。** そのため `waiting` / `blocked` のような「作業中のまま待っている」状態は表せず、ラベルの重ね合わせで持つ。

## 結論

採用案: **ステータスで表せる 2 状態はステータスへ移し、ラベルは廃止する。表せない待機はラベルとして `In progress` の上に重ねる。各時点はエージェントが自分で書く。**

却下案 1（ラベルとステータスの併用を続ける）: 試行段階の形。付けるものが増え、主体とタイミングが分かれて抜けやすいという、もとの問題を残す。

却下案 2（自動推移に任せ、節目では値を読むだけにする）: API からのアサインでも PR を開いても値が進まないことが観察されたため、値が実態とずれたまま残る。

却下案 3（すべての作業状態をステータスへ寄せる）: `waiting` / `blocked` に対応するステータスがない（Lin の指摘）。

却下案 4（NOW tier の判定時点で `In progress` を書く）: 走者がいないうちに running-claim を立てることになり、false lock を生む（#2229 brake 1 round 1 の指摘 B2）。

## 関連

- 起票 issue: [Liplus-Project/liplus-language#2223](https://github.com/Liplus-Project/liplus-language/issues/2223)
- 実装 PR: [Liplus-Project/liplus-language#2229](https://github.com/Liplus-Project/liplus-language/pull/2229)
- 自動推移のテスト: [#2225](https://github.com/Liplus-Project/liplus-language/issues/2225) / アサイン抜けの観察: [#2226](https://github.com/Liplus-Project/liplus-language/issues/2226)
- 正本: `rules/task/task.md` Task Label Definitions、`skills/task-subagent-state-labels/SKILL.md`、`skills/task-subagent-delegation/SKILL.md`、`docs/3.-Task.md` ラベル定義
- GitHub 公式ドキュメント: https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issue-statuses （public preview）
