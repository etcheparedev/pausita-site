# Pausita website

The public home of **Pausita**, an Android app that shows a calm pause screen when you open an
app you chose to limit. The site hosts the landing page and the privacy policy that Google Play
links to.

- Home: <https://etcheparedev.github.io/pausita-site/>
- Privacy policy: <https://etcheparedev.github.io/pausita-site/privacy/>

It is plain static HTML and one CSS file: no JavaScript, no build step, no frameworks, and no
requests to any third party (no web fonts, CDNs, analytics or embeds).

## Files

| Path | What it is |
|---|---|
| `index.html` | Landing page |
| `privacy/index.html` | Privacy policy (served at `/pausita-site/privacy/`) |
| `404.html` | Page GitHub Pages shows for missing paths |
| `assets/site.css` | The only stylesheet (Pausita's "Dusk" palette, light and dark) |
| `assets/icons/` | Favicons derived from the 512 px app icon (32, 180, 192, 512) |
| `assets/screenshots/` | App screenshots, 540 x 1080 WebP |
| `assets/feature-graphic.png` | Open Graph / Twitter card image (1024 x 500) |
| `robots.txt`, `sitemap.xml` | Crawler hints with absolute URLs |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without Jekyll |

All internal links and asset paths are relative, so the site works under the
`/pausita-site/` prefix and when opened straight from disk. The one exception is `404.html`:
GitHub Pages serves it for missing paths at any depth, so it sets
`<base href="https://etcheparedev.github.io/pausita-site/">`. Opened from disk, that page
loads its styles from the live site.

## Preview locally

Open `index.html` in a browser, or serve the folder:

```sh
python -m http.server 8000
```

Then visit <http://localhost:8000/>.

## Contact email

The public contact address is `etchepare.dev@gmail.com`. It appears in the footer of every page
and in the privacy policy (also inside `mailto:` links). To change it, replace it in all HTML
files at once and check the result:

```sh
grep -rl "etchepare.dev@gmail.com" --include=*.html . | xargs sed -i "s/etchepare.dev@gmail.com/new@example.com/g"
grep -rn "new@example.com" --include=*.html .
```

## Publishing

GitHub Pages serves this repository from the **`main` branch, root folder** (Settings > Pages >
Build and deployment > Deploy from a branch > `main` / `/ (root)`). Pushing to `main` updates
the site.

When the privacy policy changes, update its effective date and the `lastmod` dates in
`sitemap.xml`.
