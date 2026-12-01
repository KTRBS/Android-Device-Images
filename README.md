English | [日本語](README.ja.md)

# Android Device Images

A shared collection of Android device images — the official renders used by Google's Find Hub ("Find My Device").
Anyone can add devices.

The images are shared by model: the URL is not tied to any account or individual device (the same model yields the same URL for everyone), and colour variants share one image.

<details>
<summary>Covered devices (45)</summary>

BlackBerry:  
KEYone  

Fujitsu:  
arrows Fit F-03H  
らくらくスマートフォン F-42A  
らくらくスマートフォン me F-03K  

Galaxy:  
A70  
Note 8  
S8  
S10  
S10+  
S10+ Olympic Games Edition  
S20 FE  
S21  
S21 FE  

Google:  
Pixel 6 Pro  

Honor:  
10  
90  

Kyocera:  
Android One S2  
あんしんスマホ  
かんたんスマホ  

LG:  
G8X ThinQ  

Nothing:  
Phone (2a)  

OPPO:  
Find X  
Reno 10x Zoom  
Reno3 Pro  

Rakuten:  
BIG  
Hand  

Sharp:  
AQUOS R5G  
AQUOS R7  
AQUOS wish2  
AQUOS wish3  
AQUOS zero2  
シンプルスマホ3  
シンプルスマホ4  
シンプルスマホ5  

Vivo:  
X300 Pro  

Xiaomi:  
Mi MIX 2S  
Redmi Note 14 5G  
Redmi Note 14 Pro+ 5G  
Redmi Pad Pro  
Pad 5  

Xperia:  
Ace II  
X Compact  
XZ Premium  
XZ1  

ZTE:  
Z-01K  

</details>

## Layout

```
index.json                 ← list of makers
<Maker>/
  config.json              ← that maker's models: name → image, source URL, family
original/
  <Maker>/
    findx.png, kantan.png, ...  ← the images themselves (largest size available), named after the device
```

`index.json`:

```json
{ "version": 1, "makers": ["BlackBerry", "Fujitsu", "Google", "Honor", "Kyocera", "LG", "Nothing", "OPPO", "Rakuten", "Samsung", "Sharp", "Sony", "Vivo", "Xiaomi", "ZTE"] }
```

`<Maker>/config.json` — one entry per model. `family` lists every model number that shares the same image (carrier and global variants); `aliases` holds alternate display names:

```json
{
  "Galaxy S10": {
    "image": "original/Samsung/s10.png",
    "url": "https://lh3.googleusercontent.com/...",
    "family": ["SCV41", "SC-03L", "SM-G973F"]
  }
}
```

## How to get an image URL

1. Open https://myaccount.google.com/find-your-phone and sign in with the Google account the device is registered to.
2. **Long-press the device's icon** (on a computer, right-click it).
3. Choose **"Open image in new tab"**.
4. Copy the URL from the new tab's address bar. It starts with `https://lh3.googleusercontent.com/`.

That's all you need — with that URL and the device's info, the image can be added here.

## Adding a device

Anyone can add a device by opening an Issue. That is all you need to do — a maintainer adds the image file and the config entry for you.

1. Get the image URL, following "How to get an image URL" above.
2. Open the issue form:
   - [Add device image (English)](https://github.com/KTRBS/Android-Device-Images/issues/new?template=add-device-image.md)
   - [Add device image (Japanese)](https://github.com/KTRBS/Android-Device-Images/issues/new?template=add-device-image-ja.md)
3. Fill in the three things the form asks for and submit:
   - **Image URL** — the `https://lh3.googleusercontent.com/...` link you copied
   - **Device name** — e.g. Galaxy S10
   - **Model numbers** — every variant you know, e.g. SCV41, SC-03L, SM-G973F

Once the issue is in, you are done. The maintainer downloads the image at the largest size, saves it under `original/`, and adds the entry to the maker's `config.json`.
