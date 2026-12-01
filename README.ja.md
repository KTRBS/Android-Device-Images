[English](README.md) | 日本語

# Android Device Images

DroidTool（Android 端末コレクションアプリ）が使う端末画像の共有コレクションです。
画像本体と索引をこのリポジトリに置き、誰でも追加に参加できるようにしています。

## 構成

```
index.json                 ← メーカーの一覧
<Maker>/
  config.json              ← そのメーカーの機種: 名前 → 画像・出典 URL・ファミリー
original/
  <Maker>/
    1.png, 2.png, ...      ← 画像本体（入手できる最大サイズ）。メーカーごとに連番
```

`index.json`:

```json
{ "version": 1, "makers": ["Fujitsu", "Nothing", "Samsung", "Sharp", "Sony"] }
```

`<Maker>/config.json` — 1 機種 1 エントリ。`family` は同じ画像を使う型番の全列挙（キャリア版・グローバル版）、`aliases` は別名の表示名です:

```json
{
  "Galaxy S10": {
    "image": "original/Samsung/1.png",
    "url": "https://lh3.googleusercontent.com/...",
    "family": ["SCV41", "SC-03L", "SM-G973F"]
  }
}
```

画像は Google の Find Hub（デバイスを探す）で使われている公式レンダーです。URL は機種ごとに固定で、アカウントや個体には紐づきません（同じ機種なら誰でも同じ URL になります）。カラーバリエーションでも画像は共通です。

## 端末の追加

誰でも参加できます。

### 方法 1: Issue を立てる（簡単）

「端末画像の追加」Issue テンプレートで、機種名・型番・画像 URL を書いてください。メンテナが画像ファイルと config への追加を行います。

### 方法 2: Pull Request を送る

1. 画像を `original/<Maker>/<次の番号>.png` に、入手できる最大サイズで保存します。
2. `<Maker>/config.json` にエントリを追加します。キーは表示名、`image`（手順 1 のパス）、`url`（出典 URL）、`family`（型番の全バリエーション）を書きます。
3. 新しいメーカーの場合はフォルダと `config.json` を作り、`index.json` の `makers` にメーカー名を追加します。

## 画像 URL の入手方法

- Find Hub に登録されている端末の画像 URL を調べる。
- [GoogleFindMyTools](https://github.com/leonboe1/GoogleFindMyTools) で自分の端末リストをダンプする（各端末に `imageUrl` フィールドがあります）。

最大サイズでダウンロードするには、URL の末尾に `=s1600` を付けます（原画が小さい場合はそのサイズが上限です）。

## アプリ側の使い方

DroidTool は起動時（と設定の「画像テーブルを更新」ボタン）で `index.json` を取得し、各メーカーの `config.json` を読んで対応表を作ります。表示名・`family` の型番・`aliases` のすべてが、その機種の画像に解決されます。新しい機種はアプリの更新なしで反映されます。
