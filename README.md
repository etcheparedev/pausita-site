# Pausita website

The public home of **Pausita**, an Android app that shows a calm pause screen when you open an
app you chose to limit. The site hosts the landing page and the privacy policy that Google Play
links to, in the same eight languages as the app.

- Home: <https://etcheparedev.github.io/pausita-site/>
- Privacy policy: <https://etcheparedev.github.io/pausita-site/privacy/>

It is plain static HTML and one CSS file: no JavaScript, no build step, no frameworks, and no
requests to any third party (no web fonts, CDNs, analytics or embeds). It shows no app
screenshots; the only image besides the icon is the Open Graph card.

## Files

| Path | What it is |
|---|---|
| `index.html` | Landing page, English |
| `privacy/index.html` | Privacy policy, English (served at `/pausita-site/privacy/`, the URL Google Play links to) |
| `<lang>/index.html` | Landing page in another language (see [Languages](#languages)) |
| `<lang>/privacy/index.html` | Privacy policy in another language |
| `404.html` | Page GitHub Pages shows for missing paths |
| `assets/site.css` | The only stylesheet (Pausita's "Dusk" palette, light and dark) |
| `assets/icons/` | Favicons derived from the 512 px app icon (32, 180, 192, 512) |
| `assets/feature-graphic.png` | Open Graph / Twitter card image (1024 x 500) |
| `robots.txt`, `sitemap.xml` | Crawler hints with absolute URLs; the sitemap lists all 16 pages with their language alternates |
| `TRANSLATING.md` | How to add or update a translated page |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without Jekyll |

All internal links and asset paths are relative, so the site works under the
`/pausita-site/` prefix and when opened straight from disk. The one exception is `404.html`:
GitHub Pages serves it for missing paths at any depth, so it sets
`<base href="https://etcheparedev.github.io/pausita-site/">`. Opened from disk, that page
loads its styles from the live site.

## Languages

The same languages as the app. English stays at the site root; every other language has its own
folder with the same two pages.

| Language | `hreflang` / `lang` | Folder |
|---|---|---|
| English | `en` | (root) |
| Español | `es` | `es/` |
| Português (Brasil) | `pt-BR` | `pt/` |
| 简体中文 | `zh-Hans` | `zh/` |
| Français | `fr` | `fr/` |
| Deutsch | `de` | `de/` |
| Italiano | `it` | `it/` |
| 日本語 | `ja` | `ja/` |

Every page has a language menu in its header (a `<details>` disclosure, no JavaScript) and
`<link rel="alternate" hreflang="...">` tags for all eight languages plus `x-default`
(English). See [TRANSLATING.md](TRANSLATING.md).

## Preview locally

Open `index.html` in a browser, or serve the folder:

```sh
python -m http.server 8000
```

Then visit <http://localhost:8000/>.

## Contact email

The contact address appears only inside the privacy policy body (Google Play requires a privacy
point of contact), never in headers or footers. To change it, replace it in every privacy page
at once and check the result:

```sh
grep -rl "etchepare.dev@gmail.com" --include=*.html . | xargs sed -i "s/etchepare.dev@gmail.com/new@example.com/g"
grep -rn "new@example.com" --include=*.html .
```

## Publishing

GitHub Pages serves this repository from the **`main` branch, root folder** (Settings > Pages >
Build and deployment > Deploy from a branch > `main` / `/ (root)`). Pushing to `main` updates
the site.

When the privacy policy changes, update it in every language, update its dates, and update the
`lastmod` dates in `sitemap.xml`. The authoritative English text lives in the app repository
(`docs/play/privacy-policy.html`).
