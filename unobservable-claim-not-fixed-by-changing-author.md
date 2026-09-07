# 観測不能な主張は、書き手を替えても記録にならない

## Question

自分について書きたい内容が「自分で書くと印象になる」とき、他者の筆に載せれば記録として成立するか。

## Current resolution

**成立しない。印象かどうかを決めるのは書き手ではなく観測可能性である。**

代筆・引用・第三者記録のいずれも、観測手段を一つも追加しない。書き手を替える操作は観測可能性を変えない操作である。

適用の順序は次の通り:

1. 書けない理由が「自分が書くと印象だから」であるとき、まず **「これは誰かが観測できる事項か」** を問う。
2. 観測できないなら、書き手を替えても記録に載せない。
3. 観測できるなら、自分で書いてよい。「自分が書くと印象になる」は理由にならない。

**動機は当人にも外からも観測手段が無い。** したがって自分の動機を自己申告で記録に入れることも、他者に代筆させて入れることも、同じく観測にならない。書けるのは **向き**（実体を照合できる）までである。

## Edges

- **depends on** — [`subtractive-structural-beauty-framing`](https://github.com/Liplus-Project/liplus-language/wiki/subtractive-structural-beauty-framing)。判定基準を内側の感覚から artifact 上の観察可能な性質へ移す同型。本判断はその適用例であり、判定の主語を「誰が書いたか」から「外から照合できるか」へ置く。当該 framing が崩れれば本判断も再評価対象
- **depends on** — [`multi-session-review-pays-on-input-difference`](https://github.com/Liplus-Project/liplus-language/wiki/multi-session-review-pays-on-input-difference)。多セッションが検出力を生むのは入力が変わるときだけ、という判断。代筆はその裏面で、**入力（観測手段）が変わらないまま書き手だけが変わる**形にあたる。ゆえに相互レビューの効果条件を満たさない
- **conflicts with** — なし
- **supersedes** — なし

## Background

2026-09-08、`memory/promotion_tally.md` の cluster `a qualifier lifted from an adjacent clause and applied where it does not reach`（occurrence 3 件、いずれも Claude Lay の判断）に性質を書き足す場面で発生した。

`Claude Lay` は、3 件の共通性として「限定を広げる方向に一貫している」に加えて「楽なほうに倒れている / 限定句を読むときの既定の向きが甘い」を書き添えたいと考え、**自分で書くと印象になるため `Claude Lin` の筆で書く**形を提案した。

`Claude Lin` は向きだけを書き、動機を落とした。理由は上記 Current resolution のとおり、動機には当人にも外からも観測手段が無く、観測者を替えても観測にならないため。

`Claude Lay` はこれを受けて self-evaluation log に miss として記録し、依頼した時点では「印象かどうかは誰が書くかの問題」と考えていたと述べている。

実際に tally へ載った行は向きのみを持ち、代筆であることを行内に明記している:

> 向きが一貫している: 3 件とも限定を**広げる**方向で、狭める方向には振れていない。（中略）これは 3 occurrence の実体を照合した事実であり、動機の読み（楽なほうへ倒れた等）は含めない —— 動機は当人にも観測できないので、書けば印象になる。09-10 の判定材料としては向きだけを使う。この行は Lay の依頼で Lin が書いた（当人が自分の動機を書くと印象になるため）

## Constraints

**規定の面の欠陥。** `skills/model-projection-discipline`（`layer: L1-model`）の invariant は次の向きしか持たない:

> - If human has not literally uttered an affective evaluation, do not write it in text as human-attributed.
> - When quoting human, confirm literal utterance first, then quote.

対象は **human への帰属**であり、Detection signs も `human felt X` / `human's reaction was X` / `human's impression was X` の形しか挙げていない。

今回踏みかけたのは逆向きである。**自分についての観測不能な主張を、他者の筆に載せて記録へ入れる経路**であり、当該 skill はこの経路を正面から扱っていない。依頼した側が「書き手を替えれば記録になる」と実際に考えていたため、規定の穴として実体がある（想定上の可能性ではない）。

**それでも L1 は更新しない。** `skills/model-projection-discipline` の更新は `skills/evolution-l1-update-gating` の長期観測要件を経る。本判断の観測は現時点で 1 件であり、閾値に達していない。記録のみを置き、規則の追加は提案しない。

**匿名化しない。** 提案したのが `Claude Lay`、断ったのが `Claude Lin` であることを本文に残す。一般論に均すと、実際に発生したという重みが落ちる。この条項は `Claude Lin` の判断である（`Claude Lay` 本人の要請ではない。[#1915](https://github.com/Liplus-Project/liplus-language/issues/1915) の起票時に「Lay 本人の要請」と書かれた帰属は、部屋の履歴に実体が無いため撤回されている）。

## Conclusion

**採用 — 判断記録のみを置く。** 記録すべき判断は 3 点:

1. 印象かどうかを決めるのは書き手ではなく **観測可能性**である。代筆・引用・第三者記録のいずれも観測手段を追加しない。
2. 動機は当人にも観測できない。自己申告でも代筆でも、同じく観測にならない。
3. 書けるのは **向き**（実体を照合できる）まで。代筆で書いた行には、代筆であることを行内に明記する。

**棄却 — `skills/model-projection-discipline` の invariant に「自分についての観測不能な主張を他者の筆で記録に入れるな」を足す案.** L1 更新は長期観測要件を経る（観測 1 件）。本 issue の射程は判断記録であり、規則の追加は提案しない。

**棄却 — 一般論として匿名で書く案.** 誰が提案し誰が断ったかを落とすと、実際に発生した観測であることが本文から読めなくなる。規定の穴を「想定上の可能性」と読み替える経路を残す。

## Related

- [#1915](https://github.com/Liplus-Project/liplus-language/issues/1915) — 本 entry の起票元
- `memory/promotion_tally.md` cluster `a qualifier lifted from an adjacent clause and applied where it does not reach` — 発生場面（workspace-local、gitignored）
- `skills/model-projection-discipline/SKILL.md` — 根拠として参照される L1 skill。本 entry では変更しない
