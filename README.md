# Amanda Setareh & Adam

Wedding website by Maison de la Fork. A walk into an oil painting, then a watercolour letter with the bridal shower film.

Everything is static: `index.html` plus the pictures and the film next to it. No build step.

## Put it online with GitHub Pages

Settings > Pages > Deploy from a branch > `main`, folder `/ (root)`.

## Run it locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly from disk does not work, because the browser will not load the pictures that way.

## Good to know

- Files ending in `-m.webp` are the lighter versions for phones. `-p.webp` are the middle parts that an upright phone sees, in full sharpness.
- `tea-invite-2.mp4` is the bridal shower film.
- The page asks search engines not to list it (`robots` tag in `index.html`). Remove that tag to be listed.
