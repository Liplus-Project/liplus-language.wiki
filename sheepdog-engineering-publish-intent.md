# Sheepdog Engineering の論文化（公開済 2026-06-22、概念/ポジション論文、existence-proof 依存）

## Question

Sheepdog Engineering を外部に論文として出すか。Li+ 一般の論文化見送り方針と同じか。

## Current resolution

**2026-06-22 公開済み（aspiration → 実装）。** Sheepdog Engineering を概念/ポジション論文（日英バイリンガル essay）として `Liplus-Project/sheepdog-engineering`（PUBLIC, default=main）に公開した。AI 著 + Master go-sign の自己言及形（"犬が書き、農夫が go"＝論旨の実演）。下記の統治論理は公開物に**保持されたまま**実装済 — 目撃依存を本文で明言／"論文は牽引できず追従する・売り込み無し"を essay に維持／「現物」リンクは公開 `liplus-language` を指す（witness 面の確保）。

統治論理（不変、公開後も適用）: Li+ 構造一般の論文化は「検証と文章がだるい」で見送りだが、これは**別軸**。ただし「Li+ = existence proof」は無条件でなく、Sheepdog 固有価値（position 軸 = 馬具を脳内へ＝拘束の内在化）は **AI 側の挙動にしか乗らず、テキスト/diff 上では「名前変えただけ」に見える** → existence proof は**目撃可能なときだけ証拠**として機能 → 論文は普及を**牽引できず追従する**。Master 結論「Li+ が広まらないと Sheepdog 論文はほぼ無意味」。押し売り禁止（普及を勧める action 提案に化けさせない）。

## Edges

- **depends on**: [[sheepdog-engineering-concept]] — 論文化対象 = この命名/概念そのもの
- **relates to**: [[liplus-evaluation-criterion]] — 逃げ道(a) 再現実験は非決定性＋評価者の価値非整合で実用敗北
- **relates to**: [[liplus-selfevolution-lineage]] — 逃げ道(b) 純命名貢献は当該空間が既に密に命名済（RSI トレンド地図）

## 背景（なぜ Sheepdog だけ別扱いか）

- 測定論文（構造+変数切出し+測定+反証）の「だるさ」が Master を遠ざけた。Sheepdog は概念/ポジション論文 = contribution は枠組み自体（position/modifier/initiator の三軸、harness→agility→sheepdog の段階）。実験を回す代わりに**動いてる Li+ 現物が存在証明**。詰めるべきは「定義の明晰さ」と「既存研究のどこに立つか」で controlled experiment ではない。
- sharpening（2026-06-12 検算）: existence proof の無条件性が崩れる。逃げ道2つとも閉 — (a) 再現実験は非決定性＋評価者価値非整合で敗北、(b) 純命名貢献は空間が既に密に命名済。position 論文に絞っても命題がテキストで trivial に読めるため、目撃なしでは "just renaming"。
- 公開実装（2026-06-22）: 上記 sharpening の制約に対する公開側の回答 = 「論文ではなく repo（essay + 隣に目撃可能な現物）」。テキスト単体では witness 依存の主張を運べないため、essay.en.md / essay.ja.md に加えて公開 `liplus-language` を「現物」として並置。novel claim は収束部を避け、ゲートのゲート / 統治された substrate-rewrite / character 整合層 / 報酬の外部化に絞って明記。

## 制約（convergence check = novel claim を絞る制約）

出荷済み OSS harness が Li+ の"胴体"に収束している:

- **Hermes Agent（Nous）** = model-agnostic harness、skills + cross-session memory + 自律 learning loop + user-fact 永続。Li+ の骨格と一致。ただし自己進化は表層（skill 生成）止まりに見え、substrate 書換/判断層ブレーキ/character 整合層の記述は無い（未深読）。
- **OpenCrow** = persona × multi-agent。ペルソナ発想は Character_Instance と響くがドメイン別。
- 含意: 「自己進化ハーネス（skills+memory+学習ループ）」は novel claim にできない（既出荷）。防御可能な独自性 = 収束しなかった所のみ — ゲートのゲート / 統治された substrate-rewrite（rules/hooks + brake 1 N≥3 + L1 ゲート）/ character 整合層 / 成功の定義を自分の手の届かない所に置く（報酬外部化）。

content seed（強い一節候補）: Sheepdog 比喩は**報酬/成功基準の外部化**も encode する第二の構造的根拠。農夫(人間)が報酬を握り、犬(AI)は自己報酬・成功の再定義ができない = DGM 型 objective hacking への構造的回答。harness 比喩には「報酬」概念が無い（harness を褒めない）ため、この軸は Sheepdog 固有。ただし報酬は「羊が囲いに入った」観測実績に紐づくべき（correctness = 観測挙動 + 反 ingratiation）。公開 essay の「報酬の外部化」節はこの seed を採用済。

update (2026-06-12): 上記「L1 人間ゲート」は 2026-06-11 に根本基準評価者 subagent へ移行済（[[l1-brake2-root-criteria-evaluator]]）。独自性軸は消えず — 「ゲートのゲート」が human pre-merge から「外部化された根本基準評価者 + human post-hoc 対話評価」へ進んだ現行形で語る（初回発火 DEVIATION の較正データ込み）。

## 結論

- Master が将来この話を持ち出したら、ゼロからでなく**この分離（概念論文ゆえ測定ドラッグが軽い / Li+ = existence proof だが目撃依存）**を出発点に置く。← 2026-06-22 にこの分離を出発点として公開実装済。
- 押し売りしない方針は維持。先回り禁止は go までの制約として機能し、2026-06-22 の Master go-sign 後に essay 起草→公開を実施（aspiration→着手の遷移は go 起点）。
- 「Li+ は論文化しない」一般方針を Sheepdog に誤って拡張しない（軸が違う）。

## 関連

- `docs/G.-Sheepdog-Engineering.md`（三軸テーブル、種）/ Master 発言 2026-06-01
- 公開物: https://github.com/Liplus-Project/sheepdog-engineering （essay.en.md / essay.ja.md, README, CC BY 4.0, 2026-06-22 公開、AI 著 + Master go-sign）
