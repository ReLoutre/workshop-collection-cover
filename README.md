# Workshop Collection Cover

A small web tool to build the artwork of a **Steam Workshop collection** from the preview images of the mods it contains:

- **Preview image**: a circle cut into equal slices, one slice per mod (transparent PNG outside the circle).
- **Banner**: a rectangle cut into equal vertical strips, one strip per mod, with an optional slant (-15° to 15°).
  Default size 1896 × 940 px, the ratio of a collection page frame (948 × 470) at double density: nothing gets cropped.
  Steam draws the collection title in a dark bar over the top ~16 % of the banner: the preview shows it, and the
  "Below the title bar" layout starts the images under it (over a plain band) instead of letting the bar cover them.

Both files target **2 MB or less** by default: if a PNG is heavier, it is automatically scaled down until it fits.

Everything runs in the browser: no image is ever uploaded to a server.

## Usage

1. Open the page (online through GitHub Pages, or `index.html` locally).
2. Drop the mod images, paste them (Ctrl+V) or choose them.
3. Reorder them by dragging the rows (preview image: clockwise from the top; banner: left to right).
4. Adjust separators, sizes, slant and max file size, then click **Download PNG**.

> Tip: on a mod's Workshop page, right-click its preview image → "Copy image", then press Ctrl+V in the tool.

---

Made by [Re:Loutre](https://github.com/reloutre). Independent tool, not affiliated with Valve or Steam.
