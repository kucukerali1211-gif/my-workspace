# Post-Processing Pipeline Reference

## Required Tools

Check availability in order:
1. **ImageMagick 7**: `magick` command
2. **ImageMagick 6**: `convert` command (fallback)
3. **FFmpeg**: video/animation work

---

## Platform Optimization

```bash
# Instagram square
magick input.png -resize 1080x1080^ -gravity center -extent 1080x1080 instagram.png

# Twitter header
magick input.png -resize 1500x500^ -gravity center -extent 1500x500 twitter-header.png

# YouTube thumbnail
magick input.png -resize 1280x720^ -gravity center -extent 1280x720 youtube-thumb.png

# LinkedIn banner
magick input.png -resize 1584x396^ -gravity center -extent 1584x396 linkedin-banner.png

# Favicon
magick input.png -resize 32x32 favicon.ico
```

---

## Background Handling

```bash
# Remove solid white background (adjust fuzz % as needed)
magick input.png -fuzz 10% -transparent white -antialias output.png

# Green screen removal (prompt for #00FF00 background, then remove)
magick input.png -fuzz 15% -transparent "#00FF00" output.png
```

Note: AI generators can't create transparency directly. Prompt for bright green backgrounds, then remove with ImageMagick.

---

## Format Conversions

```bash
# PNG to WebP (web optimization)
magick input.png -quality 85 output.webp

# PNG to JPEG (smaller file size)
magick input.png -quality 90 output.jpg

# PNG to AVIF (modern format)
magick input.png -quality 80 output.avif
```

---

## Color Adjustments

```bash
# Enhance contrast
magick input.png -contrast-stretch 1%x1% output.png

# Warm tone
magick input.png -modulate 100,100,95 output.png

# Cool tone  
magick input.png -modulate 100,100,105 output.png

# Grayscale
magick input.png -colorspace Gray output.png

# Sepia
magick input.png -colorspace Gray -sepia-tone 80% output.png
```

---

## Compositing

```bash
# Watermark overlay
magick input.png watermark.png -gravity SouthEast -composite output.png

# Side-by-side comparison
magick +append before.png after.png comparison.png

# Vertical stack
magick -append before.png after.png stacked.png

# Add border
magick input.png -border 20x20 -bordercolor white output.png

# Rounded corners
magick input.png \( +clone -alpha extract -draw "fill black polygon 0,0 0,20 20,0 fill white circle 20,20 20,0" \( +clone -flip \) -compose Multiply -composite \( +clone -flop \) -compose Multiply -composite \) -alpha off -compose CopyOpacity -composite output.png
```

---

## Batch Processing

```bash
# Bulk resize
for f in *.png; do magick "$f" -resize 1080x1080^ -gravity center -extent 1080x1080 "resized_$f"; done

# Bulk format convert
for f in *.png; do magick "$f" -quality 85 "${f%.png}.webp"; done
```

---

## 4K Notes

Generating at native 4K (up to 4096×4096) with `imageSize: "4K"` eliminates most upscaling needs. Use Nano Banana 2 model for 4K support.
