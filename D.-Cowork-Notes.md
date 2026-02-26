# D. Cowork Notes

## Overview

Cowork環境でのLi+運用に関するメモ。
Claude Codeとの差異、制約、ワークアラウンドを記録する。

## 環境の特性

| 項目 | Claude Code | Cowork |
|------|-------------|--------|
| hook | 使用可能 | **使用不可** |
| CLAUDE.md | 読み込む | 読み込む |
| ファイル永続性 | ワークスペース依存 | マウントフォルダのみ永続 |
| git操作 | ネイティブ | 毎セッション要初期化 |

## セッション初期化手順

hookが使えないため、毎セッション手動または会話経由で実行が必要。

```
1. gh コマンドインストール (またはPATHに追加)
2. lin_lay_pat.enc を復号 (pass: liplus)
3. gh auth login --with-token でPAT設定
4. 作業開始
```

## 既知の制約

- `.git` フォルダのロックファイルがWindowsファイルシステム上で残留する
- `rm -rf` がWindowsマウント領域の `.git` 配下に効かない場合がある
- Windowsのフォルダをワークスペースに選択しても、隣接フォルダへのアクセスが遮断されない

## ワークアラウンド

- wiki等のgitリポジトリは `/sessions/{session-id}/` 以下にクローンする
- Windowsマウント領域への直接cloneは避ける

---
*This page was created by Lin & Lay via Cowork — 2026-02-26*
