# 制作ワークフロー

## 全体フロー

```
① コンセプト確定
      ↓
② Suno AI で楽曲生成
      ↓
③ HeyGen でアバター・MV生成
      ↓
④ 編集・仕上げ（任意）
      ↓
⑤ メタデータ作成（AI開示情報を含む）
      ↓
⑥ YouTube アップロード
      ↓
⑦ DistroKid で各プラットフォームに配信
```

---

## STEP 1 — Suno AI で楽曲生成

### 基本手順

1. [suno.com](https://suno.com) にログイン
2. 「Create」→ Custom mode をオンにする
3. 以下を入力：
   - **Lyrics（歌詞）** — 日本語 or 英語 or ミックス
   - **Style of Music** — ジャンル・テンポ・楽器
   - **Title** — 楽曲タイトル
4. 生成（2バリエーション同時生成される）
5. 気に入ったものをダウンロード（MP3 / MP4）

### プロンプトのポイント

```
Style例：
"electronic pop, synth-heavy, 120bpm, ethereal female vocals, 
dreamy atmosphere, Billboard-ready production"

Lyrics例：
[Verse 1]
（歌詞を入力）
[Chorus]
（サビを入力）
```

### 音源ダウンロード

- `.mp3` — 配信・アップロード用
- 曲ごとに `YYYY-MM-DD_曲名.mp3` で保管

---

## STEP 2 — HeyGen でアバター生成（初回のみ）

### AIキャラクター作成

1. [heygen.com](https://www.heygen.com) にログイン
2. `Avatars` → `Create Avatar` → `Generate AI Avatar`
3. 外見プロンプトを入力（[concept.md](concept.md) 参照）
4. 複数生成してアーティストのビジュアルを確定
5. **アバターを保存**（以降の動画で使い回し可能）

### 注意

- 生成されたアバターは実在の人物と一致しないことを確認
- 商用利用プランであることを確認

---

## STEP 3 — HeyGen でMV生成

### ミュージックビデオ制作

1. `Create` → `Music Video` を選択
2. SunoのMP3をアップロード
3. アバター・スタイル・シーンを設定
4. 歌詞テキスト（オプション）を入力
5. 生成（5〜10分）
6. MP4でエクスポート

### MV仕様

| 用途 | 解像度 | アスペクト比 | 尺 |
|---|---|---|---|
| YouTube MV | 1080p以上 | 16:9 | 2〜4分 |
| YouTube Shorts / TikTok | 1080p | 9:16 | 15〜60秒 |
| Instagram Reels | 1080p | 9:16 | 30〜90秒 |

---

## STEP 4 — メタデータ作成

配信・アップロード前に必ず以下を準備する。

### 共通メタデータ

```
アーティスト名：[アーティスト名]
楽曲タイトル：[タイトル]
ジャンル：[ジャンル]
リリース日：[YYYY-MM-DD]
著作権：[アーティスト名] © [年]
```

### AI開示メタデータ（必須）

```
AI Disclosure:
- Vocals: AI-generated (Suno AI)
- Music composition: AI-generated (Suno AI)
- Visual/Avatar: AI-generated (HeyGen)
- Lyrics: [Human-written / AI-assisted]
- Human creative direction: [あなたの名前 or プロジェクト名]
```

---

## STEP 5 — YouTube アップロード

1. サムネイル作成（1280×720px）
2. 概要欄にAI使用を明記
3. タイトル・タグを英語+日本語で設定
4. 公開設定・収益化設定

### 概要欄テンプレート

```
🎵 [楽曲タイトル] - [アーティスト名]

[アーティストの世界観を1〜2文で説明]

⚠️ AI Disclosure: This music and visual content was created with the assistance of AI tools (Suno AI for music, HeyGen for visuals). Creative direction by [名前].

Stream on: [Spotifyリンク] | [Apple Musicリンク]

#AIMusic #[ジャンル] #[アーティスト名]
```

---

## STEP 6 — DistroKid で配信

詳細は [distribution.md](distribution.md) 参照。

---

## 制作サイクル（推奨）

| 頻度 | コンテンツ |
|---|---|
| 週1〜2本 | YouTube Shorts / TikTok（15〜30秒切り抜き） |
| 月2〜4本 | フル楽曲リリース（YouTube MV + 配信） |
| 月1本 | 新曲をDistroKidで全プラットフォームに配信 |
