# Kawan 2.0 — Cartoon SVG Asset Pack

Original vector artwork inspired by a frontal Sri Lankan tusker reference. All 61 poses share the same anatomy and rig.

## Contents

- `kawan-master.svg`: `512×512` viewBox, transparent, editable rig with stable group IDs and classes.
- `kawan-master.png`: `1024×1024` transparent master image.
- `svg/`: 61 static key poses.
- `png/`: Corresponding `768×768` RGBA exports.
- `animations/`: 11 animated WebP state previews (`320×320`, 18 frames each; demonstration loops).
- `contact-sheets/`: Categorized and complete labelled pose catalogs.
- `gallery.html`: Interactive local browser gallery for browsing poses and animations.
- `manifest.json`: Pose names, categories, file paths, pose parameters, core-state aliases, and trunk centerlines.
- `generate_assets.py`: Editable generator script for the master and 61 key poses.

## Usage

### Browse the Gallery
Open `gallery.html` in any modern web browser to preview the static poses and animated states.

### Regenerate Static Assets
To regenerate `kawan-master.svg`, `kawan-master.png`, `svg/`, and `png/` from `generate_assets.py`:

```bash
pip install cairosvg Pillow
python generate_assets.py
```

> **Note:** `generate_assets.py` does not regenerate the `animations/` previews or `gallery.html`.

