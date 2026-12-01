English | [日本語](README.ja.md)

# Android Device Images

A shared collection of Android device images used by DroidTool (an Android device collection app).
The image files live in this repository so anyone can help grow the collection.

## Layout

```
<Maker>/
  original/
    <model>.png       ← the image itself (largest size available)
device_images.json    ← index: device name / model number → image path
```

Examples:

```
Samsung/original/galaxy-s10.png
Sony/original/xperia-xz1.png
Sharp/original/aquos-wish2.png
```

`device_images.json` format:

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

- `images`: key (display name or model number) → image path. Apps look devices up by the model number the device itself reports, so **model-number keys matter**.
- `sources`: where each image came from (the Google Find Hub render URL). For the record only; apps don't use it.

The images are the official renders used by Google's Find Hub ("Find My Device"). Each URL is shared by model — it is not tied to any account or individual device (the same model yields the same URL for everyone), and colour variants share one image.

## Adding a device

Anyone can contribute.

### Option 1: Open an issue (easy)

Use the "Add device image" issue template and write the device name, model numbers and image URL. A maintainer will add the image file and the JSON entries.

### Option 2: Send a pull request

1. Add the image at `<Maker>/original/<model-slug>.png`, at the largest size you can get.
2. In `device_images.json`, add the **display name** (e.g. `Galaxy S10`) and **every model-number variant** (carrier models like `SCV41` / `SC-03L`, global models like `SM-G973F`, …) as keys in `images`, all pointing to the same path.
3. Record the source URL in `sources`.

## Getting an image URL

- Look up the image URL of a device registered in Find Hub.
- Or dump your device list with [GoogleFindMyTools](https://github.com/leonboe1/GoogleFindMyTools) — each device has an `imageUrl` field.

To download the largest size, append `=s1600` to the URL (if the original is smaller, that smaller size is the limit).

## How the app uses this

DroidTool fetches `device_images.json` from this repository on startup (and from a "Refresh image table" button in Settings), merges it into its built-in table, and downloads images from this repository. New devices appear without an app update.
