# requirements — Claude Code Plugin

構造化された反復対話でプロジェクトの要件定義書を生成する Claude Code スキル。

## 機能

- Why → What の順序で要件を段階的に深掘りする6フェーズの対話
- 曖昧な表現を許容せず、具体的な要件に変換する
- 矛盾・漏れをギャップ分析フェーズで検出
- 要件定義書にライフサイクル管理用のfrontmatterを付与
  - `status`: `draft` → `available` → `in-progress` → `closed`
  - `reviewed`: レビュアーと日付の記録
  - `related`: 関連する要件定義書へのリンク

## 出力ファイル

| 状況 | 出力先 |
| --- | --- |
| 新規プロジェクト | `{project-name}/docs/requirements/index.md` |
| 既存プロジェクト | `docs/requirements/index.md` |
| 追加要件 | `docs/requirements/{feature-name}.md` |

## インストール

### GitHub経由（推奨）

```
/plugin marketplace add 555takakusaki/requirements-plugin
```

### ローカルインストール

```bash
ln -s /c/Users/555cr/requirements-plugin ~/.claude/plugins/marketplaces/requirements-plugin
```

その後、Claude Code で：
```
/plugin list
/plugin enable requirements
```

## 使い方

```
/requirements
```

対話形式で要件定義を進め、最終承認後に `docs/requirements/index.md` を生成する。

## ライセンス

MIT
