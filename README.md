# Kirana Product Photos

Product photo library for the Kirana Manager app.

When a product in the app has no photo of its own, the app looks here by the
product's name and shows the matching photo. A photo you take in the app always
wins and stays on your phone only. The app never writes to this repo.

## Files

- `manifest.json` - the list the app reads. One entry per photo.
- One `.jpg` per product, 512x512 pixels, kept small (usually under 60 KB).

## How to add or change a photo

1. Click **Add file > Upload files** on this page and upload the new `.jpg`.
   Use a simple file name: lowercase English product name with hyphens,
   for example `lux-soap.jpg`.
2. Open `manifest.json`, click the pencil icon, and add a block like this
   (or point an existing block at your new file):

```json
{ "file": "lux-soap.jpg", "names": ["lux soap", "lux", "लक्स", "लक्स साबुन"], "category": "Daily use" }
```

3. In `names`, write every name a shopkeeper might type for this product:
   English, romanized Nepali, and Devanagari. The app matches the product
   name against these names.
4. In `category`, write one of: Biscuits, Chocolates, Beverages, Tobacco,
   Noodles, Stationery, Daily use, Others.
5. Commit the change. The app picks it up on the next library refresh.

## Rules that keep the app working

- Photos must stay small JPGs (512x512).
- Every photo must have an entry in `manifest.json`, or the app cannot see it.
- Do not rename a file without updating `manifest.json` too.
- The app matches names in this order: exact match, then a name contained in
  the product name, then a near-spelling (one letter off, English only).
