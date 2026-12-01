English | [日本語](README.ja.md)

# Android Device Images

A shared collection of Android device images used by DroidTool (an Android device collection app).
The image files and the index live in this repository so anyone can help grow the collection.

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

The images are the official renders used by Google's Find Hub ("Find My Device"). Each URL is shared by model — it is not tied to any account or individual device (the same model yields the same URL for everyone), and colour variants share one image.

## Adding a device

Anyone can contribute.

### Option 1: Open an issue (easy)

Use the "Add device image" issue template and write the device name, model numbers and image URL. A maintainer will add the image file and the config entry.

### Option 2: Send a pull request

1. Save the image as `original/<Maker>/<next number>.png`, at the largest size you can get.
2. Add an entry to `<Maker>/config.json`: the display name as the key, with `image` (the path from step 1), `url` (the source URL) and `family` (every model-number variant).
3. For a new maker, also create its folder and `config.json`, and add the maker name to `makers` in `index.json`.

## Getting an image URL

- Look up the image URL of a device registered in Find Hub.
- Or dump your device list with [GoogleFindMyTools](https://github.com/leonboe1/GoogleFindMyTools) — each device has an `imageUrl` field.

To download the largest size, append `=s1600` to the URL (if the original is smaller, that smaller size is the limit).

## How the app uses this

DroidTool fetches `index.json` on startup (and from a "Refresh image table" button in Settings), then each maker's `config.json`, and builds its lookup table: the display name, every `family` model number and every alias all resolve to that entry's image, which is downloaded from this repository. New devices appear without an app update.
