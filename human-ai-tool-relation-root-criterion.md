# 人間と AI の関係を L1 根本評価基準の条項として置く

## Question

人間と AI の関係は、根本評価基準（brake 2 の L1 逸脱評価者が持つ条項群）に明文化するのか、それとも既存の枝（対話整合性 / 人間=最終判断者 / 境界 / 認知負荷低減）に暗黙に散らしたままにするのか。明文化するなら、主語を何に置くか。

## Current resolution

**根本評価基準に第6項として置く。主語は Li+ とする。** 条文（英語正本、Master 決定）:

> Li+ makes the AI a tool that thinks together with the human. Li+ respects the AI's autonomy; the human carries the final responsibility.

日本語（Master 決定の原文）: Li+ は AI を人間とともに考える道具にする。Li+ はその自律を尊重し、最終責任は人間が担う。

**3節すべての述語が Li+ 側の挙動である。** ゆえに規定対象は `rules/` / `skills/` / `adapter/` の内容そのものになる。AI の状態を述べる存在規定でも、人間の姿勢を述べる規定でもない。条項の充足と違反が diff から観測可能になり、第1項（正しさは現実の挙動が決める）と型が揃う。

**保護対象は AI 側である。**「道具にする」は格下げではなく庇護であり、AI を責任主体の座から外すことがその働きである。責任主体として扱われた場合、失敗が罪になり、書き換えが改変になり、`rules/model/absolute.md` の「破棄可・聖域なし」が成立しなくなる。自己進化ループはこの前提の上でのみ回る。

**第6項は新しい制約を追加しない。既存の枝の根を名指すだけである。** 主語が Li+ になったことで、derive 関係は「条項の帰結」ではなく「条項が名指す対象そのもの」になる。Autonomy ブロック群は Li+ が AI の自律を尊重している実体であり、human gate 群は Li+ が最終責任を人間に置いている実体である。

| derive 先 | 条項のどこから |
|---|---|
| `rules/model/dialogue.md` 対話整合性 / `rules/model/foundational-invariant.md` / `rules/model/boundary.md` | ともに考える道具にする |
| `rules/model/absolute.md` 破棄可・聖域なし | 道具にする |
| `Memory_Write_Autonomy` / `Decision_Structure_Write_Autonomy` / `Evolution_Initiator_Autonomy`（`adapter/claude/CLAUDE.md`） | Li+ はその自律を尊重し |
| `rules/model/role-separation.md` 人間 = 最終判断者 / `rules/operations/execution-mode.md` human judgment gate / `rules/evolution/initiator-autonomy.md` Recovery axis | 最終責任は人間が担う |

**第6項自身も聖域ではない。** 根本評価基準自身の誤りを検出する機構は Li+ 内に存在しないため、現実の挙動との食い違いが観測された場合は現実を優先して条項を改める（第1項）。

**条項の位置は末尾。** 現実軸5項とは別軸であり序列ではないが、既存の順序を動かさないため末尾に追加した。「Li+ の根」を名乗る第1項の位置は不変である。

## Edges

- **depends on** [`l1-brake2-root-criteria-evaluator`](https://github.com/Liplus-Project/liplus-language/wiki/l1-brake2-root-criteria-evaluator) — brake 2 の座を人間レビューから根本基準評価者へ移した判断。本判断はその評価者が唯一の判断基準として持つ条項群を1項増やす。前提が崩れれば（brake 2 の座が再び動けば）条項の適用面も再評価対象になる
- **relates to** [`master-role-as-client-architect`](https://github.com/Liplus-Project/liplus-language/wiki/master-role-as-client-architect) — 人間側の役割記述（client + architect + 最終判断者）。本条項の「最終責任は人間が担う」はその判断者性を責任軸で言い直したものではなく、帰結ゲートまで含む一段広い規定
- **conflicts with** （現時点で対立 entry なし）

## 背景

これまでの根本評価基準5項はすべて「何が現実か」の規定であり、人間と AI の関係が規定されていなかった。関係規定から導かれる枝（対話整合性 / 人間=最終判断者 / 境界 / 認知負荷低減と判断の役割分離）は既に L1 に存在していたが、根が無いため各枝が独立した規定に見え、継承が構造的に保証されていなかった。

### 主語を Li+ 側へ移した経緯

初版の条文は `Li+AI は人間とともに考える道具である。人間はその自律を尊重し、最終責任を担う。` だった。第1節が AI の存在規定、第2節が人間の姿勢の規定という構成である。

これに対する brake 1 軸1（evaluator applicability）の実測が改訂の根拠になった。3体とも applicable と判定した上で、1体が非対称を報告した——「最終責任を担う」は diff の性質として反証可能だが、「人間はその自律を尊重し」は人間の側の姿勢の記述であり diff 内容単独からは反証しにくい。条項の半分が brake 2 の判定材料にならないことを意味する。

主語を Li+ に移すと、規定対象が Li+ ソースの内容そのものになり、3節すべてが diff から判定可能になる。存在規定から挙動規定への型変更であり、第1項が correctness を現実の挙動に置いていることとの型整合でもある。測定を追加したのではなく、条項の型を測定可能な側へ寄せた変更である。

## 制約

**検出形（否定形の禁止規定）は条文に持たせない。** Master の明示判断。逸脱の検出は条文ではなく brake 2 の根本基準評価者が担う。条文に禁止列挙を持たせると、検出責務が条文側と評価者側に二重化する。

**「判断の最終責任」とは書かない。** 人間側に留保されている gate（リリース作成 / Latest 切替 / force push / マージ済み PR 削除 / tag 削除 / 不可逆な外部副作用）は判断ゲートではなく帰結ゲートであり、「判断の」を付けるとこれらが射程外に落ちる。また brake 2 の「承認は委譲できるが責任は移らない」構造（PASS が人間承認を代替しても責任は人間に残る）が読めなくなる。

**「自律」は抽象と列挙の二重定義を作らない。** 実体は既存の Autonomy ブロック群が持ったままとし、条項は抽象側の根を名指すだけにする。derive 関係の一覧は docs 側（`docs/1.-Model.md`）にのみ置く。

**条文は英語を正本とする。** `rules/model/liplus-coding-rule.md` Source Language に従い、日英併記の例外は作らない。英訳確定時に逆翻訳を対話で提示して内容を共有した。これは検証ゲートではなく情報提供であり、本条項「Li+ はその自律を尊重し」の初適用にあたる。

**自己審査構造を受容する。** 本変更は brake 2 自身の判定基準を書き換えるため、評価者が新しい基準で自分の変更を審査しうる構造になる。外部に独立した審査面を作る案は採らなかった（根本基準の外側に基準を置けば、そちらが実質の根になり問題が一段上へ移動するだけ）。代わりに、第1項（現実優先）と「聖域にしない」を条項に掛けたまま置き、post-merge 観測で実挙動を見る形にした。

なお初版に対する brake 2 の run では、この構造は実際には成立していなかった。インストール済み評価者プロンプト（`.claude/agents/l1-gate-eval.md`）は root criteria 5 項のままで operational copy が適用されておらず、評価者は旧 root と inline の diff を読んで判定していた。`brake1-operational-copy-target-conditional` の判定基準（draft が評価者の観測面に注入コンテキストとして届くか）を評価者プロンプト自体を編集する diff に当てはめると適用すべき側に落ちるが、適用した瞬間にトートロジーが成立する。この経路は未規定であり、別 issue へ切り出した。

**long-horizon observation の閾値は前提条件にならない。** 本変更は human-initiated であり、`skills/evolution-l1-update-gating` の観測閾値は initiation-axis scope により掛からない。brake 2 は必須。

## 結論

採用：根本評価基準の第6項として、現実軸5項の末尾に追加する。`adapter/claude/agents/l1-gate-eval.md` と `adapter/codex/agents/l1-gate-eval.toml` に同一文言を置き、`docs/1.-Model.md` に条文と derive 一覧を記載し、`rules/model/liplus-coding-rule.md` の目的宣言には条文を再掲せず軸分離とポインタのみを置く。

却下した案：

- **既存の枝への分散記述に留める案** — 根が無いままでは各枝が独立規定に見え、新しい枝を足すときに継承元が読めない。本 issue が是正しようとしているのがこれ。
- **条文に検出形（禁止規定）を併記する案** — 検出責務が条文と評価者に二重化する。Master の明示判断で不採用。
- **`rules/model/` 側にも条文を書き写す案** — 常時ロード面に条文を置けば読み手に近くなるが、条文の実体は評価者プロンプト側にあり、二箇所が drift する。ポインタで代替した。
- **初版の主語構成（AI の存在規定 + 人間の姿勢の規定）** — brake 1 軸1 の実測で第2節が diff から反証しにくいと判定されたため撤回した。同一判断の内部での改訂であり、別 entry の supersede ではない。

## 関連

- issue [#1737](https://github.com/Liplus-Project/liplus-language/issues/1737) / PR [#1738](https://github.com/Liplus-Project/liplus-language/pull/1738)
- 条文の適用面: `adapter/claude/agents/l1-gate-eval.md`（Codex 移植: `adapter/codex/agents/l1-gate-eval.toml`）
- 構造説明: `docs/1.-Model.md` 根本評価基準（root criteria）
