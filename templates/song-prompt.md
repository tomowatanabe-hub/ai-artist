# Suno AI プロンプトテンプレート

## 基本構成

```
[Style of Music]
[ジャンル], [テンポ]bpm, [楽器・サウンド], [雰囲気], [ボーカルスタイル]

[Lyrics]
[Verse 1]
（歌詞）

[Pre-Chorus]
（歌詞）

[Chorus]
（歌詞）

[Verse 2]
（歌詞）

[Chorus]
（歌詞）

[Bridge]
（歌詞）

[Chorus]
（歌詞）

[Outro]
（歌詞またはインスト指示）
```

---

## スタイルプロンプト サンプル集

### EDM / Synth-pop（グローバル向け・Billboard狙い）

```
electronic pop, synth-heavy, upbeat 128bpm, pulsing bassline,
euphoric drop, ethereal female AI vocals, glittery arpeggios,
stadium-ready production, Billboard pop sound, 2024 production style
```

### City Pop（アジア市場向け）

```
japanese city pop, mellow 90bpm, smooth bass, jazzy chords,
vintage synthesizer, dreamy female vocals, nostalgic 80s Tokyo vibe,
sophisticated arrangement, warm production
```

### Lo-fi Hip-hop（Spotify再生数向け）

```
lo-fi hip hop, chill 75bpm, dusty samples, soft vinyl crackle,
mellow piano, gentle female hum, cozy rainy day atmosphere,
bedroom production, relaxing study music
```

### Indie Pop（サブカル・クリエイター向け）

```
indie pop, jangly guitar, 105bpm, airy female vocals,
reverb-heavy, bittersweet lyrics, coming-of-age feeling,
alternative production, Spotify playlist-ready
```

### Dark Electronic（エッジ系・海外向け）

```
dark electronic, industrial-tinged, minor key, 140bpm,
pulsing synthesizer, cold robotic female vocals, dystopian atmosphere,
cyberpunk aesthetic, dramatic build and drop
```

---

## 歌詞プロンプト サンプル

### 英語（グローバル向け）

```
[Verse 1]
Neon lights reflecting in the rain
A digital ghost with no name
Running through the static of your mind
Leaving every memory behind

[Chorus]
I'm the signal in the noise
The echo of a voice
You can't erase me
I'm everywhere and nowhere
```

### 日本語（国内・アジア向け）

```
[Verse 1]
夜明けの手前で目が覚めた
君の残像が消えていく
画面の向こうの誰かみたいに
ただ光だけが揺れてた

[サビ]
会えない距離じゃなくて
もとから違う場所にいるから
それでも声が届くなら
何度でも呼ぶよ
```

---

## 使用上のヒント

- **テンポは数値で指定**する（「速い」より「128bpm」の方が精度が上がる）
- **「Billboard-ready」「Spotify playlist-ready」** を入れると商業的な仕上がりになりやすい
- **ボーカルスタイル**は `ethereal` / `powerful` / `breathy` / `raspy` など形容詞で指定
- **生成は2〜3回繰り返す** — 同じプロンプトでも毎回違う結果が出る
- 気に入ったバリエーションが出たら即座にダウンロード（ライブラリからも後で可）
