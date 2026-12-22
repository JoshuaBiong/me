# joshuabiong.com

Personal portfolio site set in **Josh Handwriting**, a font made from Joshua's own handwriting.

## Structure

```
index.html                     The site. Plain HTML + CSS, no build step, no JavaScript.
fonts/JoshHandwriting-Regular.ttf   The handwriting font (A–Z, a–z, 0–9, . , : ; ! ? - ' " + < > |)
fonts/preview.png              Sample of the font
font-tools/                    Python scripts that made the font and the hand-drawn SVGs from the notebook photo
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Deploy

Upload `index.html` and the `fonts/` folder to the web root of joshuabiong.com (keep the folder layout).
Works on any static host: Netlify, Vercel, GitHub Pages, Cloudflare Pages, or cPanel `public_html`.

## Editing

- Text lives directly in `index.html` (name, cout line, About me, Proof of skills, LinkedIn link).
- Colours are CSS variables at the top: `--bg`, `--ink`, `--soft`, `--rule`, `--pen` (light and dark values via `light-dark()`).
- The drawings (laptop, person, briefcase, arrows, boxes, lines) are inline `<svg>` paths traced from the notebook page. They use `fill: currentColor`, so they follow the text colour.
- Dark mode follows the visitor's system setting automatically.

## Rebuilding the font (optional)

Needs Python 3 with `opencv-python`, `numpy`, `pillow`, `fonttools`.
The scripts expect the notebook photo path used in `prep.py`; change it to your own photo.

```
python3 prep.py      # normalise lighting and binarise the photo
python3 cc.py        # find the pen strokes
python3 extract.py   # cut out and straighten each character (mapping lives in spec.py)
python3 build.py     # trace outlines and write JoshHandwriting-Regular.ttf
python3 svgs.py      # trace the icons, arrows and boxes into SVG paths
python3 assemble.py  # fill template.html with the font and SVGs (single-file version)
```

Notes: W/w are two of the V strokes joined, q reuses the g bowl with a straight stem,
`< >` are a turned V, and `+` is made from two pen strokes, since these weren't on the sample page.
