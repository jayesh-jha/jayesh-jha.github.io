# jayesh-jha.github.io

Personal website of Jayesh Nath Jha. Plain HTML and CSS: no framework, no build step.
GitHub Pages serves the files exactly as they are.

## Structure

```text
index.html            Homepage (Giant Type design)
404.html              Shown for any page that doesn't exist yet
assets/css/base.css   Shared by every page: colours, type, header, footer
assets/css/home.css   Homepage only
assets/img/           Favicon and photos
robots.txt, sitemap.xml
```

Planned sections, each a folder with its own `index.html`:
`professional/`, `projects/`, `personal/`, `curiosity-lab/`, `writing/`.
Until a folder exists, its homepage link lands on the friendly 404 page.

## Common edits

- **Add your photo:** save it as `assets/img/me.jpg` (square, about 600×600).
  In `index.html`, replace the `<div class="sticker-photo" …>` line with the
  `<img>` line in the comment just above it.
- **Change a colour:** edit the variables at the top of `assets/css/base.css`.
- **Give a section its own colours:** add a `[data-theme="name"]` rule at the
  bottom of `base.css` and put `data-theme="name"` on that page's `<body>`.
- **Add a section page:** create e.g. `projects/index.html`, link the
  stylesheets as `/assets/css/base.css`, and add its URL to `sitemap.xml`.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish

1. On GitHub, create a public repo named exactly `jayesh-jha.github.io`.
2. Push this folder to it (`main` branch).
3. Repo → Settings → Pages → Source: "Deploy from a branch", `main`, `/ (root)`.
4. The site appears at https://jayesh-jha.github.io/ within a few minutes.

The old site in the `about-me` repo keeps working at `/about-me/` until you
change it.
