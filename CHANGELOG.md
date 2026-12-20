# Changelog

Versions are date-based (`vYYYY.MM[.N]`) and tagged in git. Each entry records the
gst-website commit the design system was snapshotted from (see `design-system/SOURCE.json`).

## Unreleased

`guidelines/` and the palette tab icons re-mirrored from gst-website `7892df4d`
(gst-website#636), ahead of the drift check:

- **Palettes**: palette 4 Blaze is now **Ember** (copper `#cf6c0a`, petrol, oxblood) and
  palette 5 Ultraviolet is now **Mulberry** (mauve `#b97ab9`, anchored on `#854585`, with
  antique gold). Same ids and weekdays. `assets/favicon/palettes/palette-{4,5}.svg` take the
  new light-theme primaries, and `index.html` names the new palettes.
- **VARIABLES_REFERENCE**: the palette-4 chip fill is now `#4fc3dc`, and the TechPar zone
  backgrounds are tints of their status tokens, no longer fixed rgba.
- `design-system/` is unchanged and still snapshots `ce8d58f5`, from before this rename.

`guidelines/STYLES_GUIDE.md` re-mirrored from gst-website `c31d7ca6` (fixes the drift check,
failing since the scheduled run of 2026-11-09):

- **PWA**: the web manifest's `theme_color` is now the dark theme's surface, `#0a0a0a`, not
  brand teal. An installed Android app paints its bottom navigation bar from it, and teal
  clashed with six of the seven palettes.

`guidelines/STYLES_GUIDE.md` re-mirrored from gst-website `24cbf9fe` (fixes the drift check,
failing since the scheduled run of 2026-11-02):

- **Print**: printing from a dark theme now prints the light theme, so a print rule may use
  theme tokens as well as hardcoded colors.
- The `{' '}` whitespace example points at `HubDiligenceMachinePage.astro`, where the markup
  moved.

`guidelines/` re-mirrored from gst-website `cd244697` (fixes the drift check, failing
since 2026-10-05):

- **VARIABLES_REFERENCE / TYPOGRAPHY_REFERENCE**: type scale extended (`--text-3xs`,
  `--text-4xl…6xl`, role-named `--text-size-*` between-step and one-off tokens) and the new
  § Type-scale ruling (ADR-0043): every font size is a token, enforced as a lint error.
- **STYLES_GUIDE**: font-size rule updated to match; localization rules now cap nav labels
  at 9 characters, forbid truncating headings, and add 360px to the verification widths.

Brand assets and guidelines synced to gst-website `df882402`
(Global-Strategic-Technologies/gst-website#544). The design system (`design-system/`) is
unchanged and still snapshots `ce8d58f5`.

- **Install icons re-rendered** from `icon.svg`: `web-app-manifest-{192,512}.png` (`any`)
  now carry the GST Mono outline wordmark instead of a fallback sans.
- **New maskable icons** `web-app-maskable-{192,512}.png`: unframed, all ink inside the
  40% safe zone. The website previously reused the `any` icons, which Android's mask clipped.
- **`apple-touch-icon.png`** now uses the maskable composition (white, unframed) so iOS's
  rounded corners don't cut the frame.
- **New per-palette tab icons** in `assets/favicon/palettes/` (`palette-1…6.svg`):
  `favicon.svg` with only the stroke recoloured to each palette's light-theme primary.
- `assets/logo/gst-icon.svg` picks up the note that the PWA icons are rendered from it.
- `guidelines/` re-mirrored from `src/docs/styles/`, including STYLES_GUIDE § Browser
  chrome (tab icon and install icons).
- Asset page shows the maskable and per-palette tab icons; the sync script and drift check
  cover them, plus `favicon.ico`, `apple-touch-icon` and the manifest PNGs.
- `sync-from-website.sh` rewrote guideline links to `blob/main`; now `blob/master`,
  matching the drift check.

## v2026.09 — 2026-09-19

Rebuilt from the gst-website design system (website commit `ce8d58f5`).

- **Brand teal corrected to `#05cd99`** in every delta-icon SVG, favicon/ICO, app icons,
  OG image, LinkedIn assets and the CSS mask data-URIs. The previous assets used the
  stale `#00D9B5`. (Website fix: Global-Strategic-Technologies/gst-website#502.)
- New `index.html` brand-asset page (GitHub Pages) showing every asset in light and dark
  with when/how-to-use guidance.
- New `guidelines/LOGO_USAGE.md`: wordmark spec, minimum size, clear space, backgrounds.
- New vector wordmark (`assets/wordmark/`) generated from the site's `HeaderLogo.astro`
  spec, plus @2x PNGs.
- OG image regenerated in GST Mono from the OG template (the old one was a fallback sans-serif); editable SVG source kept alongside.
- New social templates (`assets/social/templates/`): 1080×1080, 1200×675, 1200×630.
- `guidelines/` now mirrors `src/docs/styles/` from the website; `design-system/` is the
  website's exported bundle (styles, fonts, rendered component cards, screenshots).
- `scripts/sync-from-website.sh` and a CI drift check against `gst-website@master`.
- Removed the 2026-02 logo package (full/stacked/"GS Tech" lockups, legacy brand board).
