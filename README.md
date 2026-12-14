# Fulcrum Intelligence — BayFirst Board deck (Dec 15, 2026)

A self-contained HTML slide deck. There's no build step. Just push it and turn on GitHub Pages.

## Files
```
index.html                 the deck (all styles and scripts are inside it)
assets/demo-timeline.png   timeline image from the original PDF (no longer used)
assets/sba-workflow-map.jpg  the radial workflow map, original colors (source copy)
assets/sba-workflow-map-bayfirst.jpg  the map recolored to BayFirst colors (embedded in the deck on slide 4)
assets/bayfirst-logo.svg   official BayFirst logo from bayfirst.com (the deck uses an embedded copy)
assets/fulcrum-demo.mp4    the demonstration video (slide 2; its title card at 1.5s is the cover)
.nojekyll                  tells GitHub Pages to serve the files as-is
```

## Co-branding
The colors come from BayFirst's logo: orange #F6851F and green #00461C.
- Slides 1, 2, 5 and 9 are on BayFirst green. Their secondary data color is a lighter green (#5FCB8C) so it stands out against the green, and "FIRST" in the logo is white.
- Slides 3, 4, 6, 7 and 8 are on white. They use the logo's original colors.

## Add the video
1. Download "Powered by Franklin Street - final 1.18x.mp4" from SharePoint.
2. Rename it to `fulcrum-demo.mp4` and put it in `assets/`.
3. GitHub rejects files over 100 MB. If the video is bigger, compress it first (for example, HandBrake's "Fast 1080p30" preset).

## Publish
Push to GitHub, then go to **Settings → Pages → Deploy from a branch → `main` / root**.

## Presenting
| Key | Action |
|---|---|
| → / Space / PgDn | Next slide |
| ← / PgUp | Previous slide |
| Home / End | First / last slide |
| F | Fullscreen |
| K | Play/pause the video (slide 2) |

You can also click the left or right edge of the screen, or swipe on a touch screen. To link straight to a slide, add `#5` (or any slide number) to the end of the URL.
