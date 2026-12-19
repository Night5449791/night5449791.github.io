# night5449791.github.io

Static GitHub Pages site for the Night5449791 projects. There is **no build step**: the pages are plain HTML, CSS and images, so pushing to the configured Pages branch publishes them directly.

## Structure

```
.
├── index.html            # landing page linking to both projects
├── shared.css            # compiled Tailwind CSS (prepared; do not edit here)
├── fonts/                # local Inter / Fira Code fonts referenced by shared.css
├── assets/               # images used by the landing page
├── inhalerv4/
│   ├── index.html        # InhalerV4 project page
│   └── img/              # InhalerV4 logos (light + dark variants)
└── nightstrap/           # Nightstrap project site (v3.3.1)
```

`shared.css` contains the compiled Tailwind utilities and design tokens (`:root` / `.dark`). Subpages reference it as `../shared.css`; font URLs inside it are resolved relative to the CSS file, so the same stylesheet works from the root and from subdirectories.

Theme state uses `localStorage` key `mode-watcher-mode` with a `.dark` class on `<html>`. An inline script in each page applies the stored theme before first paint.

All internal links and image paths are relative so the site works at the GitHub Pages project root (`https://night5449791.github.io/<repo>/`).
