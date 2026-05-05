# AI Artist Project

AIアバター × AI楽曲生成を組み合わせた、完全AI生成アーティストの制作・配信プロジェクト。

## ツール構成

| ツール | 用途 | プラン |
|---|---|---|
| [Suno AI](https://suno.com) | 楽曲・ボーカル生成 | Pro（$10/月）以上 ※商用利用必須 |
| [HeyGen](https://www.heygen.com) | アバター・MV生成 | Creator（$29/月）以上 |
| [DistroKid](https://distrokid.com) | 音楽配信（推奨） | Musician Plus（$35.99/年）以上 |

## ドキュメント構成

```
docs/
├── concept.md          アーティストコンセプト・キャラクター設定
├── workflow.md         制作ワークフロー（楽曲 → MV → 配信）
├── distribution.md     配信プラットフォーム別ガイド
├── tools-setup.md      各ツールのアカウント設定手順
└── legal.md            著作権・AI開示・商用利用の注意事項

checklists/
├── release-checklist.md    リリース前チェックリスト
└── compliance-checklist.md AI開示・法的コンプライアンス確認

templates/
├── song-prompt.md      Sunoプロンプトテンプレート
└── mv-prompt.md        HeyGenプロンプトテンプレート
```

## クイックスタート

1. [ツールセットアップ](docs/tools-setup.md) を完了する
2. [アーティストコンセプト](docs/concept.md) を決める
3. [ワークフロー](docs/workflow.md) に従って制作
4. [リリースチェックリスト](checklists/release-checklist.md) を確認して配信

## 配信先

- YouTube（MV・Shorts）
- Spotify
- Apple Music
- Amazon Music
- Billboard対象ストア（DistroKid経由で自動配信）
- その他100以上のプラットフォーム

## 重要：AI開示義務（2026年現在）

Spotify・Apple Music・Billboardは **AIコンテンツの開示を義務化**。
配信時にメタデータへのAI使用表記が必須。詳細は [legal.md](docs/legal.md) 参照。
