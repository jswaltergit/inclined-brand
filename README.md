# Inclined Brand Guide

The Inclined digital brand guide, as a static website. It needs no build step.

## Hosting on Cloudflare Pages

- Framework preset: None
- Build command: (leave empty)
- Build output directory: `/`

Every push to `main` redeploys the site automatically.

## Files

- `index.html`: the whole guide (styles and scripts are inside it).
- `assets/`: logos, capability icons, architecture photos and the Alcyone webfonts.
- `downloads/`: the brand templates (Word, Excel, PDF) linked from the Templates section.
  `Inclined_Powerpoint_Template.pptx` (31.6 MB) is left out because Cloudflare Pages
  rejects files over 25 MiB; it ships only in the client .zip.

## Font licensing

Only Alcyone Regular and Bold are web-licensed, and those are the only two
font files in this repository. The rest of the Alcyone family carries a
desktop license: do not add other weights here without checking its terms.
