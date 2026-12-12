# AGENTS

## リリースノート・CHANGELOG の言語規約（2026-11-15 確定）

- `### English` 節は**全て英語で書く** — 日本語の UI ラベルや
  機能名を残さない（例: 「禁則処理」→ "Line-break rules"、
  「置換 / 全置換」→ "Replace" / "All"）。
- `### 日本語` 節は従来どおり日本語。
- **第三者の製品名を書かない** — 類似機能の説明に他社
  ソフトの名前を引き合いに出さない（例: ✕「Inkscape /
  Illustrator のガイド相当」→ ○「レイアウトアプリで
  おなじみのガイド」）。
- GitHub Release のノート本文も同様（英語→日本語の順併記。
  詳細は `../howto-release-silim-murlun.md`）。

## 検証手順

- `kimetron/` は git サブモジュール（`@kimetron/core` 等の
  workspace 依存の実体）。worktree・新規 clone では**先に
  kimetron を配置してから `npm ci`** すること。先に `npm ci`
  すると `@kimetron/*` がリンクされず tsc が `TS2307` で落ちる。
- `npm run typecheck` — 型チェック
- `npm run build` — 本番ビルド（typecheck 内包）
