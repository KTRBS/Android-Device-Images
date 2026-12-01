[English](README.md) | 日本語

# Android Device Images

Android 端末の画像（Google の Find Hub「デバイスを探す」で使われている公式レンダー）の共有コレクションです。
誰でも端末を追加できます。

画像は機種ごとに共通です。URL はアカウントや個体には紐づきません（同じ機種なら誰でも同じ URL になります）。カラーバリエーションでも画像は共通です。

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

## 画像 URL の取り方

1. https://myaccount.google.com/find-your-phone を開き、その端末が登録されている Google アカウントでログインします。
2. **端末のアイコンを長押し**します（パソコンでは右クリック）。
3. **「画像を新しいタブで開く」**を選びます。
4. 新しいタブのアドレスバーの URL をコピーします。`https://lh3.googleusercontent.com/` で始まるリンクです。

必要なのはこれだけです。この URL と端末の情報があれば、ここに追加できます。

## 端末の追加

### 方法 1: Issue を立てる（簡単）

「端末画像の追加」Issue テンプレートに、次を貼ってください。

- 画像 URL（上の手順でコピーしたもの）
- 機種名（例: Galaxy S10）
- 型番（例: SCV41、SC-03L、SM-G973F）

メンテナが画像をダウンロードして `original/` に保存し、config に追加します。

### 方法 2: Pull Request を送る

1. 画像を最大サイズでダウンロードし（URL の末尾に `=s1600` を付けます。原画が小さい場合はそのサイズが上限です）、`original/<Maker>/<次の番号>.png` に保存します。
2. `<Maker>/config.json` にエントリを追加します。キーは表示名、`image`（手順 1 のパス）、`url`（出典 URL）、`family`（型番の全バリエーション）を書きます。
3. 新しいメーカーの場合はフォルダと `config.json` を作り、`index.json` の `makers` にメーカー名を追加します。
