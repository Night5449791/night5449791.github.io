# Nightstrap site section

## Provenance of the layout

`index.html` and `download.html` are a **1:1 structural clone** of the fishstrap.app
homepage and `/download` page as captured on 2026-11-29 in
`/tmp/opencode/fishstrap-site-ref/` (`live.html`, `live-pretty.html`,
`live-download.html`, `download-pretty.html`). Section wrappers, breakpoint
behaviour, Tailwind class strings, navbar, hero grid, alternating feature rows,
FAQ accordion styling, and the 800 ms auto-download flow follow that capture so
the rendered layout stays identical. The shared compiled stylesheet is the
captured `live.css` (font paths fixed) linked as `../shared.css`; it is not owned
by this section.

Only the content was adapted: all copy, branding, metadata, the version chip,
feature descriptions, FAQ items and links now describe Nightstrap. AdSense
blocks, winget instructions, mirrors and all Fishstrap-owned links were removed.
The hero's "install with winget" block was replaced, with the same DOM shape, by
a copyable GitHub releases URL. The fifth feature's invite pill is illustrative
text (`Nightstrap invite · placeId=1818`), not a working endpoint. Canonical and
Open Graph URLs assume the section is served at
`https://night5449791.github.io/nightstrap/`; change them if it is hosted elsewhere.

## Artwork

**No screenshots were supplied for this project, so no screenshots are bundled.**
Earlier locally generated app-window images (`Showcase-*`, `Showcase-UI-*`,
`Theme-Showcase-*`, `Server-Info-Showcase-*`, `RPC-*`, `Crossroad.jpg`) were
fabricated mockups, not real captures. They have been deleted from `img/`, and
every reference to them — including the `og:image` tags — has been removed or
repointed. Nothing on either page is labelled as a screenshot or a showcase.

Only genuine assets remain in use:

- `img/Nightstrap-Light.png` / `img/Nightstrap-Dark.png` — the Nightstrap wordmark
  (navbar and hero heading).
- `img/favicon.png` — the site favicon.
- `../assets/nightstrap-lunar-selected.png` — the real 1024×1024 lunar emblem at
  the repository root. It is the hero graphic, the brand mark in each feature
  row, and the `og:image` target on both pages.

The feature-row graphics are plain branded accent blocks: a CSS gradient plus a
small copy of the real lunar emblem and a short label drawn from the existing
feature text. They are brand decoration, not captures of the application.

## Licence and attribution constraints

- Nightstrap desktop: MIT. Nightstrap Android module (`android/`): GPL-3.0,
  Voidstrap lineage.
- Upstream Fishstrap / Bloxstrap: MIT. RoValra: GPL-3.0. See the repository's
  `THIRD-PARTY-NOTICES.txt` for the full notices.
- The word "Fishstrap" appears in this section only where it is required for
  factual lineage or upstream attribution (FAQ answers and the meta description).
- No Android download is advertised; the only official download is the GitHub
  release at `https://github.com/Night5449791/Nightstrap`.

## Verification performed

After the mockups were removed, every `src` and `href` in `nightstrap/` was
re-checked: all remaining local paths resolve, no `<img alt>` mentions a
screenshot or showcase, and no `Showcase*`, `RPC*`, `Server-Info*` or `Crossroad*`
file is referenced. No browser rendering, JavaScript execution or live download
was performed, so the visual result has not been checked in a real browser.
