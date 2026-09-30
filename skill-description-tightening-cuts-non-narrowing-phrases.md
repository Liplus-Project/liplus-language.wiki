# skill `description` の詰めは、場面を狭めない句だけを切る

## Question

常時読み込まれる skill の `description` を、呼び出しの場面を変えずにさらに詰めるとき、どの句を切ってよく、どの句を残すか。

## Current resolution

**切るのは、場面を狭めない句だけである。次の 3 種に限る。**

1. **帰結の句。** `<場面> and <そこで必ず行うこと>` の後半。その場面に立てば必ずそうするので、条件を狭めていない。
   - `a memory write is about to happen and the pre-write persistence gate must run` → `a memory write is about to happen`
   - `a delegation runs in trigger execution mode and merge-gate context must be injected` → `a delegation runs in trigger execution mode`
   - `a release has just been published and docs must be mirrored to the GitHub Wiki` → `a release has just been published`
2. **言い直した対案。** `instead of ...` / `rather than ...` で、選ばれない側をもう一度言っているだけの句。選ばれない側が一つしか無い場合に限る。
   - `may stay local instead of being pushed to the linked branch` → `may stay local`
   - `kept or removed on impression rather than behavior` → `kept or removed on impression`
3. **Provides の重複。** 条件の列が既に名指しているものを、Provides がもう一度挙げている部分。
   - `Provides the wiki sync procedure and its integrity assertions.` → `Provides the wiki sync procedure.`（`integrity assertion` は 2 つ目の条件が名指している）

**残すのは次のものである。**

- **実行主体を運ぶ句。** `skills/task-subagent-delegation/SKILL.md` の `and must go to a subagent rather than the parent` と `and the parent must fall back to direct execution` は帰結の形をしているが、読み手が親であることを運んでいる。切ると `implementation work is about to start` だけが残り、実装を始める subagent の文脈でも合致する。
- **位置を運ぶ句。** `skills/evolution-rule-effect-measurement/SKILL.md` の `and whether to raise a measurement before brake 1 must be settled` は帰結の形をしているが、`before brake 1` が「CI green の後、brake 1 の評価者を起こす前」という位置を運んでいる（本文 Position on the self-evolution PR pipeline）。切ると、brake 1 の往復のあとの CI green にも合致する。
- **対案が複数ありうる中で一つを名指す句。** `skills/operations-on-branch/SKILL.md` の `in place of the branch`。完了条件の代わりになりうるものは一つではなく、この句はローカル検証が何の代わりに扱われるかを特定している（本文 `it does not replace the branch as continuity surface`）。切ると、ブランチと関係の無いローカル検証の場面にも合致する。
- **場面を狭める修飾。** `and the merge gate is next`（CI green のうち、次がマージ判定であるものに限る）、`and per-commit CI visibility is wanted`、`must be settled by measurement`、`after its human go-sign` など。狭めているかどうかが読み切れない句は残す側に倒す。
- **二つの半分がどちらも狭めている句。** `subagent capability is unavailable and the parent is executing operations directly`（operations skill 6 本に同文）。前半だけにすると subagent の無い環境で常に成り立つ状態になり、後半だけにすると親が通常行う操作（マージなど）にも合致する。
- **条件の列に場面が無く、照合の手掛かりだけを担っている語。** PR #2116 の brake 1 で戻した `model-source-check` の guard 名と `model-ambiguity-handling` の `hedge or softener phrasing as the surface tell` と同じ扱い。
- **他の面がそのまま引いている条件。** `skills/task-sub-issue/SKILL.md` の 4 条件は `rules/operations/main-agent-procedures.md` Sub-issue rules が同じ語句で開く場面として挙げている。description だけを変えると写しがずれる。
- **skill 本文が場面の正本を description に預けているもの**は、帰結の句 1 つだけを切り、他は動かさない（`skills/evolution-parallel-agent-eval/SKILL.md` の `The moments are the description's`）。

語形だけの圧縮（`has just been verified` → `was just verified` の類）は 3 種のどれでもないので行わない。利得が 30 B に届かない skill は触らない。

issue #2149 の結果: L1 以外の 31 本で `description:` 行の合計 11,659 B → 11,102 B（−557 B）。変更は 10 本、場面数（先頭文を ` / ` で割った数）は 31 本合計で 111 のまま、skill ごとにも一致。初めの版は −646 B だったが、上の「位置を運ぶ句」と「対案が複数ありうる中で一つを名指す句」の 2 句は PR #2150 の brake 1 第 1 ラウンド（A-1 / A-2）で場面を広げると指摘され、戻した。

## Edges

- **depends on** [`skill-trigger-declaration-in-description`](https://github.com/Liplus-Project/liplus-language/wiki/skill-trigger-declaration-in-description) — 場面が `description` の内側にあり、先頭文を ` / ` で割って数えるという固定形が、場面数の前後比較を成り立たせている
- **relates to** [`description-body-coverage-resolution-priority`](https://github.com/Liplus-Project/liplus-language/wiki/description-body-coverage-resolution-priority) — description を正確にすると伸びるという実測。本 entry はその逆向き（場面を変えずに縮める）の線引き
- **relates to** [`li-plus-always-on-footprint-load-bearing`](https://github.com/Liplus-Project/liplus-language/wiki/li-plus-always-on-footprint-load-bearing) — skill 一覧を常時ロード面として数える前提

## Background

description の短縮はこれで 2 周目にあたる。1 周目（issue #2113 / PR #2116）は Provides の列挙、理由の括弧、正本の所在を示すだけの案内を削った。2 周目に残っていたのは条件の内側の語で、どこまでが「同じ場面の言い直し」で、どこからが「場面を変える変更」かを句ごとに決める必要があった。

`<場面> and <必要>` の形は #1600（skill を発火条件で分割）で入ったものが多い。後半は「その場面でこの skill が何を与えるか」を条件ごとに書いたもので、Provides を条件の側へ分けて置いた形になっている。

## Constraints

- 場面を 1 つも落とさない。場面数は変更前後で同じ（issue #2149 制約 1）
- 変えるのは frontmatter の `description:` 行だけ。skill 本文、rules、adapter は変えない（制約 4）。このため、他の面が引いている条件は、引用側を直す代わりに description 側を動かさない
- `layer: L1-model` の skill（`model-*`）には触れない（制約 3）
- 利得の目安 30 B 未満の skill は触らない（制約 5）

## Conclusion

採用 = 場面を狭めない句（帰結の句、言い直した対案、Provides の重複）だけを切る。

却下 = `and ...` の句を一律に切る。実行主体や位置を運ぶ句と、場面を狭める句が同じ形をしているため、一律に切ると subagent 側での誤発火と場面の拡大が起きる。

却下 = `instead of ...` / `in place of ...` の句を一律に切る。選ばれない側が一つしか無いときは言い直しだが、複数ありうるときは場面の対象を特定している。

却下 = 語形の圧縮で利得を積む。場面は変わらないが、切る対象の 3 種のどれでもなく、`evolution-decision-structure-write` のように adapter が description を発火場面の単一ソースとして名指している行では、言い換えそのものが差分の読み手に確認を強いる。

触らなかった 21 本の内訳: 切れる句が無いもの、切れる句はあるが 30 B に届かないもの（`evolution-observation-entry` 26 B、`operations-on-release-state` 28 B、`task-pr-review-judgment` 25 B、`task-subagent-spawn` 21 B、`task-subagent-delegation` 15 B、`evolution-full-run` 11 B）、`Do not invoke` の stub（`operations-foreground-webhook-intake`）。

## Related

- [#2149](https://github.com/Liplus-Project/liplus-language/issues/2149) / [PR #2150](https://github.com/Liplus-Project/liplus-language/pull/2150) — 本判断の issue と PR
- [#2113](https://github.com/Liplus-Project/liplus-language/issues/2113) / [PR #2116](https://github.com/Liplus-Project/liplus-language/pull/2116) — 1 周目。brake 1 の B-1 / B-2 が「照合の手掛かりは理由の句ではない」を確定させた
- [#1600](https://github.com/Liplus-Project/liplus-language/pull/1600) — `<場面> and <必要>` の形が入った分割
