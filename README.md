# One Stop Pest Control

## Image conversion tool

`tools/convert_images.py` converts JPG/JPEG/PNG images to WebP and/or AVIF and moves
the results into `img/new/`. Originals are never modified. A temporary file is written
first and only moved into place after a successful save, so a failed conversion never
leaves a broken file behind.

Install dependencies (Pillow 11.3+ has native AVIF; older versions fall back to the
optional `pillow-avif-plugin`):

```bash
pip install -r requirements.txt
```

Usage examples:

```bash
# 1. Preview what would happen without changing anything
python tools/convert_images.py img/ --dry-run

# 2. Convert a single image to both WebP and AVIF (defaults: quality 80/55, max 1600px)
python tools/convert_images.py img/hero-mobile.jpg

# 3. Convert a whole folder tree to WebP only, overwriting existing outputs
python tools/convert_images.py img/ --formats webp --recursive --overwrite
```