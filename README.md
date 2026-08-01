# スキル習得ロードマップ・マイルストーン設計

**App ID**: 06  
**Slug**: skill-roadmap-milestone-builder  
**Build Date**: 2026-08-02

## 概要

習得したいスキルとゴールを設定し、マイルストーンを段階的に入力して達成チェックと残期間を可視化するSPAアプリ。

## 機能

- スキル名・目標レベル（入門〜エキスパート）・期限設定
- マイルストーン追加（ステップ名・達成条件・期限）
- 各マイルストーンの完了チェック（丸ボタントグル）
- 進捗バーと残日数・超過日数の色分け表示
- 複数スキルロードマップを localStorage で管理
- スキル・マイルストーンの削除

## 技術スタック

- 静的SPA（index.html 単一ファイル）
- Tailwind CSS CDN
- localStorage 永続化
- XSS対策: escapeHtml 関数によるサニタイズ

## ファイル構成

```
06-skill-roadmap-milestone-builder/
├── index.html
└── README.md
```
