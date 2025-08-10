# Print Yu-Gi-Oh cards on paper

Yu-Gi-Oh card size is 59 × 86 mm when printed on paper.
This guide precisely lays out 3x3 cards on A4 paper,
or 2x2 cards on A5 paper, using GIMP application.

My [card editor](https://daominah.github.io/) outputs card images at
a resolution of 1180×1720 px, which means 20 pixels/mm.

---

## Print on A4 paper

An A4 sheet measures 210 × 297 mm (actual size may vary slightly depending on the paper brand)
and can easily fit a 3×3 layout with spacing.
The following is a step by step guide to create a combined image and print it using the GIMP application.

### 1. New image resolution 3620 × 5240 px

Let’s choose 40 px as the space between cards. The combined image resolution becomes:

- Width = 1180 * 3 + 40 * 2 = 3620 px
- Height = 1720 * 3 + 40 * 2 = 5240 px

In GIMP: `File > New...`

- Image Size: enter width and height as above.
- Advanced Options: set X resolution and Y resolution to 20 pixels/mm.

---

### 2. Add Guides to create 9 snap regions

GIMP supports guides, which help snap selections and layers into specific regions.  
They appear as dashed vertical or horizontal lines.

To add them: `Image > Guides > New Guide...`

To divide the canvas into 9 card regions with spacing:

- Vertical Guides at: 1180, 1220, 2400, 2440 px
- Horizontal Guides at: 1720, 1760, 3480, 3520 px

---

### 3. Open card images as Layers then move into snap regions

Use `File > Open as Layers...` to import your 9 card images.

Then drag each card into a region defined by the guides.  
They will snap into place automatically (`View > Snap to Guides` should be enabled by default).

Once complete, export the combined image so it can be reused for future printing.

### 4. Print

Check the print size:

- `Image → Print Size...`
- Ensure the following values:
  ```text
  - Width:  181 mm
  - Height: 262 mm
  - X resolution: 20 pixels/mm
  - Y resolution: 20 pixels/mm
  ```

Then print:

- `File → Print...` or press **Ctrl P** on the keyboard.
- Ensure the option `Let the app change my printing preferences` is checked.
- Click **Print**. Done!

---

## Print on A5 paper

A5 paper measures about 140 × 200 mm,
so if we use resolution 20 px/mm, the full image size becomes 2800 × 4000 px,
we can fit a 2×2 layout with spacing and margins.

---

### 1. New image resolution 2460 × 3540 px

This layout has 100 px spacing between cards.

### 2. Add Guides to create 4 snap regions

- Vertical Guides at: 1180, 1280 px
- Horizontal Guides at: 1720, 1820 px

### 3. Snap card images into regions

### 4. Print

The print size should be: 123 x 177 mm.

Probably need to adjust File → Page Setup... to set:

* Paper size to A5.
* Margins Left and Right: 8.5 mm
* Margins Top and Bottom: 11 mm
