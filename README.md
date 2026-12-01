English | [日本語](README.ja.md)

# Android Device Images

A shared collection of Android device images — the official renders used by Google's Find Hub ("Find My Device").
Anyone can add devices.

The images are shared by model: the URL is not tied to any account or individual device (the same model yields the same URL for everyone), and colour variants share one image.

## Layout

```
index.json                 ← list of makers
<Maker>/
  config.json              ← that maker's models: name → image, source URL, family
original/
  <Maker>/
    1.png, 2.png, ...      ← the images themselves (largest size available), numbered per maker
```

`index.json`:

```json
{ "version": 1, "makers": ["Fujitsu", "Nothing", "Samsung", "Sharp", "Sony"] }
```

`<Maker>/config.json` — one entry per model. `family` lists every model number that shares the same image (carrier and global variants); `aliases` holds alternate display names:

```json
{
  "Galaxy S10": {
    "image": "original/Samsung/1.png",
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

### Option 1: Open an issue (easy)

Use the "Add device image" issue template and paste in:

- the image URL (from the steps above)
- the device name (e.g. Galaxy S10)
- the model numbers (e.g. SCV41, SC-03L, SM-G973F)

A maintainer will download the image, save it under `original/`, and add the config entry.

### Option 2: Send a pull request

1. Download the image at the largest size (append `=s1600` to the URL; if the original is smaller, that smaller size is the limit) and save it as `original/<Maker>/<next number>.png`.
2. Add an entry to `<Maker>/config.json`: the display name as the key, with `image` (the path from step 1), `url` (the source URL) and `family` (every model-number variant).
3. For a new maker, also create its folder and `config.json`, and add the maker name to `makers` in `index.json`.
