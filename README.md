# Manali Maske — Portfolio

Personal portfolio of Manali Maske, IT student, app developer and UI/UX enthusiast from Mumbai.

The page opens on a meadow with a door in the sky. Scrolling walks up the path and through the door, and the site begins on the other side with About Me, on a frosted glass sheet over a house on a cloud.

## What's inside

| Path | What it is |
| --- | --- |
| `index.html` | The whole site: markup, styles and scripts in one file |
| `assets/frames/001.jpg` … `238.jpg` | The 238 frames (1920×1080) of the scroll animation |
| `assets/manali-about.jpg` | About Me photo |
| `assets/sos.jpg` | Women Security App screenshot |
| `assets/finscope.svg` | FinScope concept view (replace with a real screenshot later) |
| `assets/eco-pickup.webp` | Eco-PickUP screenshot |
| `assets/favicon.svg` | Browser tab icon |

There is no build step and no dependencies. Fonts (Bagel Fat One, Cinzel, Cormorant Garamond) and icons (Material Symbols) load from Google Fonts.

## Run it locally

The frames are loaded by script, so open the site through a local server rather than double-clicking the file:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

It is a plain static site, so any static host works.

- **GitHub Pages:** repository **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`. The site appears at `https://manalimaske.github.io/manali-maske-portfolio/`.
- **Vercel / Netlify:** import the repository, choose no framework, leave the build command empty and use the repository root as the output directory.

## Editing

- **Scroll animation speed:** change `height: 520vh` on `.intro` in `index.html`. Bigger means a slower walk to the door.
- **Where the site starts:** `DOOR` in the script is the frame where the camera has passed through the door (currently 159).
- **Smoothness:** `SMOOTHING` in the script. Lower is silkier, higher is snappier.
