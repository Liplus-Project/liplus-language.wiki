# Li+ structure の目的 = 説明用情報の retrieval surface 配置

## Question

Li+ の structure（rules / skills / GitHub 各面）は何のために在るか。named axis（L1-L6 / brake / mode）が目的か。

## Current resolution

Li+ structure の目的は **AI が説明するために必要な情報を、後から検索で引き出せる surface 配置**。説明は pre-stored vocabulary から出すのでなく **retrievable source** から組み立てる。named axis は retrieval 後の説明組み立てを楽にする**補助**であって、目的そのものではない（順序を取り違えない）。

この surface は特定 model や専用 multi-agent framework の内部表現ではなく、**異なる LLM と人間が同じ自然言語で読み書きできる durable artifact** に置く。multi-AI 協働の成立条件を事前設計された graph / message schema / orchestration protocol に置かない。最小共通層は自然言語 + shared durable surface であり、専用構造は観測された必要性に対する後段の補助である。

## Edges

- **relates to**: [[decision-structure-industry-positioning]] — wiki Decision Structure はこの retrieval surface 群の一面
- **relates to**: [[liplus-selfevolution-lineage]] / [[sheepdog-engineering-concept]] — ポジショニング軸

## 背景

Master 発言（2026-05-28、要旨）: 別 session の AI は「前 version の変更どう変えた?」「昔の(今は無い)ファイルの説明して」に普通は答えられない。memory/会話履歴が残っても情報過多で追えない。GitHub に named tag で changelog / commit body / wiki / issue が残れば、後から retrieval で引ける。普通の AI が答えられない本質は **context 持続限界でなく retrieval surface 不在**。

retrieval surface 一覧:

| surface | retrieval 用途 |
|---|---|
| changelog / release notes | 「前 version で何が変わったか」 |
| commit body（append-only） | 「この行の判断理由」 |
| issue body（current spec snapshot） | 「この task の今の仕様」 |
| wiki Decision Structure（state + edges） | 「この判断は何を supersede しているか」 |
| GitHub history full text | 「ずっと昔のファイル内容と削除理由」 |
| github-rag-mcp index | 上記すべての semantic search |
| grep | RAG ヒット後の文字列レベル深掘り |
| memory（transient） | cluster / observation tracking |

## 制約（ポジショニング = 学習コストの横移動）

Li+ の差別化 = 学習コストを"消す"のでなく **AI 側へ"横移動"**（rules/skills の自己保守、`Evolution_Initiator_Autonomy`）。業界の loop engineering（prompt→context→harness→loop）はコストを**人間側へ"上移動"**（登るために登れ＝既存の強者を優遇）。Li+ も paradox の外には立てない（`.claude` の物量自体が高コスト）— 主張は cost-*elimination* でなく **cost-*placement***、賭けは「AI が難所を担えること」のみ。Master 自身が体現（英語不可・CLI 嫌いで巨大 agentic stack を運用）。

### 共通面と構造化の順序

- shared surface は heterogeneous な LLM と人間が、その model 固有 adapter なしで意味を読めることを優先する。
- graph / protocol 自体は否定しない。identity、authority、provenance、audit、typed guarantee が実際に必要になった箇所だけを後から固定する。
- 協働が自然発生することと、安全・再現可能・統治可能であることを同一視しない。専用構造の役割は協働の創発ではなく、観測後に必要となった保証を担う側に置く。
- surface から自然に生じた参照、依存、handoff を graph として後から読めても、その graph を先に作って AI の判断経路を閉じない。

## 結論

- Li+ value を語るとき「AI が説明できる」では不十分、「AI が説明のための **情報を retrieve できる**」と表現する。
- 別 session 問題を「context 持続限界」と説明しない（本質は retrieval surface 不在側）。
- 業界対比: AHE は machine-machine の change manifest verification、Li+ は **AI-human の retrieval-driven explanation**。github-rag-mcp + wiki + commit history + issue + RAG index を「AI-facing external memory」として一体で扱う。
- multi-AI の共通基盤は自然言語 + shared durable surface とし、専用 graph / protocol を協働の前提へ昇格させない。構造化は観測済みの保証要求に対して行う。

## 関連

- Luca 返信ドラフト「agentic search が本体、RAG-MCP は index/librarian piece」と同一思想線
