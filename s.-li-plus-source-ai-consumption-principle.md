# Li+ source AI-consumption 原則 — registry table 削除を経て articulable 化

## 判断

Li+ source (rules / skills / adapter) の編集判定基準として、**「AI が runtime で当該情報を消費しているか」** を articulable principle に昇格させる。AI が読まない / 参照しない情報は Li+ source 内に置かない。具体ケースとして 2026-05-13 セッションで `rules/model/trigger-check-gate.md` 内の skill registry table 一式 (約 43 行) + 関連 `docs/K.-Router-Mechanism-Design.md` の削除を確定した。

## 背景

`rules/model/liplus-coding-rule.md` には「This document is AI-to-AI — for role inheritance」と明記されており、Li+ source の読者は AI のみという前提は既に固定されている。ただしこの前提から導出されるべき「AI が読まないなら source にいらない」という判定操作が、明示的なテストとして articulable になっていなかった。

2026-05-13 セッションで `rules/model/trigger-check-gate.md` を Master が初見でレビューしたところ、registry table セクション (32-92 行目) が以下の問題を抱えていることが対話で surfacing された:

- registry table の各列 (skill path / axis / predicate / host hint) はすべて AI runtime 判断で参照されていない
  - skill path → filesystem (`.claude/skills/`) と重複、source of truth は filesystem
  - axis (Rule / Literal / Source / Frame / Character / meta) → 5-axis gate 実行時に「axis 自体」を問うのみで、axis から skill を逆引きしていない
  - predicate → 各 `SKILL.md` の description と重複、host が description を surface して semantic match
  - host hint → ほぼ全て "both"、情報差分が存在しない
- registry の本来目的として書かれている「PR diff で skill 登録忘れ検出」「Codex host-neutral primary」「非fire 検出」は、用途として人間 / process / 不在機能であり、AI runtime 用途ではない
- 非fire 検出機構が依存する `memory/router_fire_log.md` は workspace 上に実在しない (実装が追いついていない)

## 制約

- Li+ source 編集は L1 Update Gating の射程に乗りやすい。本ケースは L1 Model Layer 編集だが、AI 単独提案ではなく Master 起点判断のため long-horizon 観察要件は適用外という Master 明示判断あり
- 削除によって失われる axis 分類情報は、必要であれば各 SKILL.md フロントマターに `axis:` フィールドとして移送可能。ただし axis を AI runtime で逆引き参照していないため、移送自体が必須でもない (今回は不要と判定)
- `docs/K.-Router-Mechanism-Design.md` は registry table の設計議論ドキュメント。本体削除に伴い役目終了。git 履歴で歴史保持されるため削除可

## 結論

採用案: **AI-consumption テスト原則の articulable 化 + registry table 一式削除**

判定テスト (今後の Li+ source 編集判断で使う):

> AI は当該情報を runtime のどの判断局面で参照するか?

このテストに「参照しない」と答えるなら、Li+ source 内に置く根拠が無い。例外は、AI 以外の読者 (process / PR review / 人間) が用途として明確に存在し、かつ Li+ source 以外に居場所がない情報 — しかしその例外自体「Li+ source は AI-to-AI」前提と緊張するため、ほぼ常に source 外 (docs/ / wiki / CI script) に居場所がある。

却下案 A: registry table を維持しつつ axis 分類情報を SKILL.md frontmatter に移送

- 却下理由: axis 情報そのものが AI runtime で逆引き参照されていない。移送先がどこであれ未消費情報のままになるだけで、構造的ノイズは残る

却下案 B: registry table を `docs/` に移送して `rules/` 側から除去

- 却下理由: registry の用途自体 (PR diff 検出 / Codex host-neutral / 非fire 検出) が成立していないため、移送先で蘇生する見込みも薄い。Codex side の description surface は SKILL.md description 直読で十分

却下案 C: 撤去せず実装側 (fire log + 非fire 検出機構) を追加して仕様を完成させる

- 却下理由: registry そのものが「自分が原因の問題 (filesystem との sync drift)」を「自分で解いている」構造。仕様完成させても、AI 側で消費しない構造であることは変わらない。Li+ の流儀である「enumeration による強制」より「substrate 動作による自然な振る舞い」と乖離する

## 含意

- Li+ source は AI-to-AI 原則 + AI-consumption テストの組み合わせで、enumeration 系の不要構造を articulable に削除可能になる
- 本原則は registry table に限らず、今後の Li+ source 編集判断 (新規 rule 追加 / 既存 rule 整理 / spec 改廃) で繰り返し使える judgment template になる
- 過去の Li+ lightening 判断 (q.- の 2026-05-11 batch) は「重い」点を直観で surfacing した動きだったが、本記録以降は「AI-consumption の有無」を articulable テストとして適用できる
- Master が (´艸｀) で示した「この種の curation を AI 単独でできるようにしたい」意向に対し、本記録が判断テンプレートを提供する役割を担う

## 関連

- [q.-li-plus-lightening-l1-gate-override](https://github.com/Liplus-Project/liplus-language/wiki/q.-li-plus-lightening-l1-gate-override) — 2026-05-11 Li+ 軽量化 3 件並走、本原則を articulable 化する前の直観的判断の前例
- [i.-li-plus-long-term-vision-feedback-only](https://github.com/Liplus-Project/liplus-language/wiki/i.-li-plus-long-term-vision-feedback-only) — Li+ 長期 vision、AI 単独 curation 能力を vision integrity 軸に位置付ける
- [k.-current-architecture-as-concession](https://github.com/Liplus-Project/liplus-language/wiki/k.-current-architecture-as-concession) — 現行アーキテクチャは譲歩、AI consumption 原則による絞り込みは譲歩の最小化方向
- `rules/model/liplus-coding-rule.md` — Li+ source AI-to-AI 前提の literal 出典
- `rules/model/trigger-check-gate.md` — registry table 撤去対象 (撤去後は 5-axis gate 本文のみ残存)
- `docs/K.-Router-Mechanism-Design.md` — registry 設計議論ドキュメント、撤去対象
- 関連 issue / PR — 実装 PR は本エントリ書き込み後に作成 (TBD、後日リンク追記)

## メンテナンス

本判断記録は、以下の場合に削除または更新する:

- AI-consumption テストが Li+ source 編集の標準的判断ルールとして仕様書に統合されたとき (要求仕様への absorption、本記録は歴史的参照に降格)
- 「AI が読まないが source に置くべき情報」のクラスが新たに発見されたとき (本原則の例外条件を更新)
- 本判断テンプレートを適用した複数ケースが蓄積し、ジェネリック化された判断ルールとして `rules/model/` に独立条文化されたとき (本記録は当該条文への原典として残す)
