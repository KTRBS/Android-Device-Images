[English](README.md) | 日本語

# Android Device Images

DroidTool（Android 端末コレクションアプリ）が使う、端末画像の共有リポジトリです。
画像本体をこのリポジトリに保存し、みんなで追加していけるようにしています。

## 構成

```
<メーカー>/
  original/
    <機種>.png        ← 画像本体（入手できる最大サイズ）
device_images.json    ← 索引: 機種名・型番 → 画像ファイルのパス
```

例:

```
Samsung/original/galaxy-s10.png
Sony/original/xperia-xz1.png
Sharp/original/aquos-wish2.png
```

`device_images.json` の形式:

```json
{
  "version": 2,
  "images": {
    "Galaxy S10": "Samsung/original/galaxy-s10.png",
    "SCV41": "Samsung/original/galaxy-s10.png",
    "SM-G973F": "Samsung/original/galaxy-s10.png"
  },
  "sources": {
    "Samsung/original/galaxy-s10.png": "https://lh3.googleusercontent.com/..."
  }
}
```

- `images`: キー（表示名と型番）→ 画像パス。アプリは端末が申告する型番で引くため、**型番キーが重要**です。
- `sources`: 画像の出典（Google Find Hub のレンダー画像 URL）。記録用で、アプリは使いません。

画像は Google の「デバイスを探す（Find Hub）」で使われている公式レンダーです。この URL は機種ごとに共通で、アカウントや端末個体には紐づいていません（同じ機種なら誰が取得しても同じ URL）。色違いでも同じ画像です。

## 追加のしかた

どなたでも追加できます。

### 方法 1: Issue で知らせる（かんたん）

「Add device image」テンプレートの Issue に、機種名・型番・画像 URL を書いてください。メンテナが画像本体と JSON を追加します。

### 方法 2: Pull Request

1. 画像本体を `<メーカー>/original/<機種名スラッグ>.png` に追加（入手できる最大サイズで）
2. `device_images.json` の `images` に、**表示名**（例: `Galaxy S10`）と **型番の全バリアント**（キャリア型番 `SCV41` / `SC-03L`、グローバル型番 `SM-G973F` など）をキーにして、全部に同じパスを登録
3. `sources` に出典 URL を記録

## 画像 URL の取り方

- Find Hub（デバイスを探す）に登録されている端末の画像 URL を調べる
- [GoogleFindMyTools](https://github.com/leonboe1/GoogleFindMyTools) で自分の端末一覧をダンプすると、各端末の `imageUrl` フィールドに入っています

最大サイズで取得するには、URL の末尾に `=s1600` を付けます（元画像が小さい場合はそのサイズが上限です）。

## アプリ側の動き

DroidTool は起動時（と設定画面の「画像テーブルを更新」）にこのリポジトリの `device_images.json` を取得して内蔵テーブルにマージし、画像はこのリポジトリからダウンロードします。新しい機種の画像は、アプリのアップデートなしで反映されます。
