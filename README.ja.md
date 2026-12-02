[English](README.md) | 日本語

# Android Device Images

Android 端末の画像（Google の Find Hub「デバイスを探す」で使われている公式レンダー）の共有コレクションです。
誰でも端末を追加できます。

**[対応機種を画像つきで一覧する](https://ktrbs.github.io/Android-Device-Images/supported.html)**

画像は機種ごとに共通です。URL はアカウントや個体には紐づきません（同じ機種なら誰でも同じ URL になります）。カラーバリエーションでも画像は共通です。

<details>
<summary>BlackBerry (1)</summary>

KEYone  

</details>

<details>
<summary>Fujitsu (3)</summary>

arrows Fit F-03H  
らくらくスマートフォン F-42A  
らくらくスマートフォン me F-03K  

</details>

<details>
<summary>Galaxy (14)</summary>

A07  
A70  
Note 8  
S8  
S10  
S10+  
S10+ Olympic Games Edition  
S20 FE  
S21  
S21 FE  
S22 Ultra  
S24 FE  
Tab S9+  
XCover 5  

</details>

<details>
<summary>Google (1)</summary>

Pixel 6 Pro  

</details>

<details>
<summary>Honor (3)</summary>

10  
9  
90  

</details>

<details>
<summary>Huawei (2)</summary>

Mate 10 Pro  
P20 Pro  

</details>

<details>
<summary>Kyocera (3)</summary>

Android One S2  
あんしんスマホ  
かんたんスマホ  

</details>

<details>
<summary>LG (1)</summary>

G8X ThinQ  

</details>

<details>
<summary>Nothing (1)</summary>

Phone (2a)  

</details>

<details>
<summary>OPPO (3)</summary>

Find X  
Reno 10x Zoom  
Reno3 Pro  

</details>

<details>
<summary>Rakuten (2)</summary>

BIG  
Hand  

</details>

<details>
<summary>Sharp (10)</summary>

AQUOS R3  
AQUOS R5G  
AQUOS R7  
AQUOS wish2  
AQUOS wish3  
AQUOS zero2  
BASIO2  
シンプルスマホ3  
シンプルスマホ4  
シンプルスマホ5  

</details>

<details>
<summary>Vivo (1)</summary>

X300 Pro  

</details>

<details>
<summary>Xiaomi (5)</summary>

Mi MIX 2S  
Redmi Note 14 5G  
Redmi Note 14 Pro+ 5G  
Redmi Pad Pro  
Pad 5  

</details>

<details>
<summary>Xperia (5)</summary>

Ace II  
X Compact  
X Performance  
XZ Premium  
XZ1  

</details>

<details>
<summary>ZTE (1)</summary>

Z-01K  

</details>

## 構成

```
index.json                 ← メーカーの一覧
<Maker>/
  config.json              ← そのメーカーの機種: 名前 → 画像・出典 URL・ファミリー
original/
  <Maker>/
    findx.png, kantan.png, ...  ← 画像本体（入手できる最大サイズ）。機種名のファイル名
```

`index.json`:

```json
{ "version": 1, "makers": ["BlackBerry", "Fujitsu", "Google", "Honor", "Kyocera", "LG", "Nothing", "OPPO", "Rakuten", "Samsung", "Sharp", "Sony", "Vivo", "Xiaomi", "ZTE"] }
```

`<Maker>/config.json` — 1 機種 1 エントリ。`family` は同じ画像を使う型番の全列挙（キャリア版・グローバル版）、`aliases` は別名の表示名です:

```json
{
  "Galaxy S10": {
    "image": "original/Samsung/s10.png",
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

端末の追加は Issue を立てるだけです。画像ファイルの保存や config への追加はメンテナが行います。

1. 上の「画像 URL の取り方」の手順で、画像 URL をコピーします。
2. Issue のフォームを開きます: [端末画像の追加](https://github.com/KTRBS/Android-Device-Images/issues/new?template=add-device-image-ja.md)
3. フォームの 3 項目を埋めて送信します:
   - **画像 URL** — コピーした `https://lh3.googleusercontent.com/...` のリンク
   - **機種名** — 例: Galaxy S10
   - **型番** — 分かるバリエーション全部。例: SCV41、SC-03L、SM-G973F

Issue を送れば完了です。メンテナが画像を最大サイズでダウンロードして `original/` に保存し、そのメーカーの `config.json` に追加します。

## Issue から

1. 上の「画像 URL の取り方」の手順で、画像 URL をコピーします。
2. Issue のフォームを開きます: [端末画像の追加](https://github.com/KTRBS/Android-Device-Images/issues/new?template=add-device-image-ja.md)
3. フォームの 3 項目を埋めて送信します:
   - **画像 URL** — コピーした `https://lh3.googleusercontent.com/...` のリンク
   - **機種名** — 例: Galaxy S10
   - **型番** — 分かるバリエーション全部。例: SCV41、SC-03L、SM-G973F

Issue を送れば完了です。メンテナが画像を最大サイズでダウンロードして `original/` に保存し、そのメーカーの `config.json` に追加します。

### Pull Request から

1. このリポジトリをフォークします。
2. 画像 URL を取得し（上の手順）、最大サイズでダウンロードします。`=s1600` のようなサイズ指定を試し、取得できる一番大きいものを採用します。
3. `original/<メーカー>/<スラッグ>.png` として保存します。スラッグは機種の短い名前を小文字の英数字とハイフンで書いたものです。例: `original/OPPO/findx.png`、`original/Samsung/xcover5.png`
4. `<メーカー>/config.json` に、アルファベット順を保ってエントリを追加します:

   ```json
   "Galaxy S10": {
     "image": "original/Samsung/s10.png",
     "url": "https://lh3.googleusercontent.com/...",
     "family": ["SCV41", "SC-03L", "SM-G973F"]
   }
   ```

   `family` には分かる型番を全部入れます。`aliases` は別名がある場合だけ追加します。
5. 新しいメーカーの場合は、フォルダと `config.json` を作り、`index.json` の `makers` にメーカー名を追加します。
6. Pull Request を開きます。1 PR に 1 機種だとレビューしやすくなります。
