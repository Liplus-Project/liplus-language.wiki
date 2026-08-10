# ルールは基準を持ち、来歴は git に置く

## Question

`rules/` と `skills/` の本文に、その規則を生んだ issue / PR 番号や commit SHA を書き残すか。

## Current resolution

**書かない。番号は例外なく落ちる。**

適用の瞬間に消費されるのは基準と現在の状態であり、それがどう書かれるに至ったか（どの issue が提起し、どの PR が確定させ、どの commit が動かしたか）は、その瞬間に立っている誰にも消費されない。したがって来歴を運ぶ番号は常駐すべき state ではない。対象は issue 番号・PR 番号・commit SHA、およびそれらの形をしたサンプル値。

到達可能性は手放していない。`skills/model-trigger-check-gate-actions/SKILL.md` の Retrieval tools が、attribution と timeline を `git log` / `git blame` へ、過去判断を issue / PR への RAG へすでに振り分けている。rule 本文はもともとその宛先ではない。`docs/` と wiki は来歴を意図して保持する retrieval 面であり、本判断の対象外。

二つの但し書きが規則の内側に置かれている。

- **基準の根拠を落とす許可ではない。** 番号を剥がすのは、それが裏付けていた基準文が残る箇所に限る。基準を述べていない文から番号だけ抜けば、背後に何も無い主張が残る。直し方は基準を述べることであって、番号を残すことではない。
- **format サンプル中の番号は削除ではなくプレースホルダ化。** サンプルの番号と生きた参照は読んだ時点で区別が付かない。

正本 = `rules/model/subtractive-structural-beauty.md` の `Criterion resident, provenance in git` 節、および同ファイル Detection signs の provenance-in-text 系 3 項目。

## Edges

- **conflicts with**: [[li-plus-always-on-footprint-load-bearing]] — 同 entry の Current resolution は「always-on に乗っている内容は load-bearing」「これ以上の文脈圧縮は cargo-cult」と一般命題の形で述べている。本判断は always-on / skill 面に載る特定クラス（来歴番号、実測 65 件 / 17 ファイル）が load-bearing でないと確定させたため、literal では衝突する。ただし同 entry が実際に論じたのは3つの**構造的移設案**（operations 層の skill 化 / hook 注入 / adapter dedup）であり、いずれの却下理由も本判断は動かさない。未解決点 = 一般命題の側に scope 限定（「構造的移設に安全な余地は無い」であって「内容の非 load-bearing 残渣は無い」ではない）を入れるか否か
- **depends on**: [[liplus-structure-as-retrieval-surface]] — 「説明に要る情報は retrieval 可能な surface に配置され、pre-stored vocabulary から出さない」という設計が前提。番号を落として到達可能性が保たれるのは、この surface 群が実在するからである。前提が崩れれば本判断は再評価対象
- **relates to**: [[always-on-duplication-removal-direction]] — 同じ always-on の分量を扱うが軸が違う。あちらは「同一内容のコピーが2つあるときどちらを残すか」、本 entry は「そもそも常駐すべき内容か」

## 背景

Master が 2026-08-10 の対話で確定させた。AI 側の初期主張は逆で、`rules/evolution/initiator-autonomy.md` Scope の実測記録（「経路は実測で載る、見込みでは載らない」を裏付ける番号群）を load-bearing として保持すべきとしていた。

AI の誤りは、**基準の load-bearing 性と引用の load-bearing 性を混同した**ことにある。次の編集を実際に縛るのは基準文であり、過去の測定そのものではない。同じ区別を Li+ は一箇所ですでに書いていた——`initiator-autonomy.md` Governed surface の「What closes condition 2 is that criterion, not the entries below; the entries are the cases that have come up」。自分で述べた区別を、自分の記法が守っていなかった。

構造的な穴として言えば、`rules/task/task.md` は「Issue body = latest requirements snapshot, not history log」を、Decision Structure は「state-form entries であって time-ordered log ではない」を受け取っている。`rules/` と `skills/` だけが同じ規律を受け取っていなかった。

## 制約

- 規律の確定と、65 件の一括除去は別の作業単位。本判断は前者のみ。
- `adapter/` への適用は未決。prose 23 件は `rules/` / `skills/` と同型だが、hook script（`.sh` / `.ps1`）のコメント 52 件は適用の瞬間に文脈へ載る本文ではなく、規律の根拠が届くかが自明でない。除外する場合も `docs/` / wiki と同じく理由を明文化し、沈黙による除外を残さないこと。
- `adapter/claude/agents/l1-gate-eval.md` は frontmatter で `layer: L1-model` を宣言しており、同ファイルの description 自身が番号を抱えている。L1 層の内側に本規律が禁じたパターンが現存する状態が残っている。

## 結論

採用 = 番号は例外なく落とし、基準文と現在の状態のみを常駐させる。来歴は commit diff / issue / RAG が引き受ける。

却下 = 実測記録としての番号を例外として残す案（AI の初期主張）。閉じ手は基準文であって事例ではなく、事例に付いた番号は基準の外側にあるため、例外を置くと適用の瞬間に「これは実測記録か物語か」の判断が要求される。

却下 = format サンプル中の番号を単に削除する案。サンプルは形式を示すために存在するので、削除ではなくプレースホルダ形にする。

## 関連

- issue [#1721](https://github.com/Liplus-Project/liplus-language/issues/1721)（規律の確定）、PR [#1722](https://github.com/Liplus-Project/liplus-language/pull/1722)
- issue [#1723](https://github.com/Liplus-Project/liplus-language/issues/1723)（`adapter/` の帰属、prose 23 / script 52 の内訳つき）
- issue [#1724](https://github.com/Liplus-Project/liplus-language/issues/1724)（本 PR の brake 運用で表面化した別件 = brake 2 の verdict と merge SHA の対応）
