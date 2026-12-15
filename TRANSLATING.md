# Translating the site

The site comes in the same eight languages as the app. English is the source and stays at the
root; each other language is a copy of the two English pages in its own folder.

| Language | `lang` / `hreflang` | Folder | `og:locale` |
|---|---|---|---|
| English | `en` | (root) | `en_US` |
| Español | `es` | `es/` | `es_LA` |
| Português (Brasil) | `pt-BR` | `pt/` | `pt_BR` |
| 简体中文 | `zh-Hans` | `zh/` | `zh_CN` |
| Français | `fr` | `fr/` | `fr_FR` |
| Deutsch | `de` | `de/` | `de_DE` |
| Italiano | `it` | `it/` | `it_IT` |
| 日本語 | `ja` | `ja/` | `ja_JP` |

## 1. Copy the files

| Copy this | To this |
|---|---|
| `index.html` | `<folder>/index.html` |
| `privacy/index.html` | `<folder>/privacy/index.html` |

Do not copy `assets/`, `404.html`, `robots.txt` or `sitemap.xml`: all languages share them
(`sitemap.xml` already lists every language).

## 2. Change these attributes

In both pages:

- `<html lang="en" dir="ltr">`: set `lang` to the language code from the table. `dir` stays
  `ltr` for all eight languages.
- `<link rel="canonical">` and `og:url`: the page's own absolute URL, for example
  `https://etcheparedev.github.io/pausita-site/es/` and
  `https://etcheparedev.github.io/pausita-site/es/privacy/`.
- `og:locale`: the value from the table.
- Relative paths get one level deeper:

  | Page | Assets | Example |
  |---|---|---|
  | `<folder>/index.html` | `../assets/...` | `<link rel="stylesheet" href="../assets/site.css">` |
  | `<folder>/privacy/index.html` | `../../assets/...` | `<link rel="stylesheet" href="../../assets/site.css">` |

  Links between the two pages of the same language stay the same as in English
  (`privacy/index.html` from the landing page; `../index.html` and `index.html` from the privacy
  page), so they lead to the pages in your language.

Keep unchanged:

- The `<link rel="alternate" hreflang="...">` block in `<head>`: absolute URLs, identical on
  every language's copy of the page.
- Every `id` (`#privacy`, `#backups`, `#contact`...), so anchors work in every language.
- `og:image`, the icon files, class names and the page structure.

## 3. Replace the language menu

The menu must be the same on every translated copy of a page, except which entry carries
`aria-current="page"` and the two texts inside `<summary>`. Paste the block for your page and
move `aria-current="page"` to your own language.

`<folder>/index.html`:

```html
<ul class="lang-list">
  <li><a href="../index.html" hreflang="en" lang="en">English</a></li>
  <li><a href="../es/index.html" hreflang="es" lang="es">Español</a></li>
  <li><a href="../pt/index.html" hreflang="pt-BR" lang="pt-BR">Português (Brasil)</a></li>
  <li><a href="../zh/index.html" hreflang="zh-Hans" lang="zh-Hans">简体中文</a></li>
  <li><a href="../fr/index.html" hreflang="fr" lang="fr">Français</a></li>
  <li><a href="../de/index.html" hreflang="de" lang="de">Deutsch</a></li>
  <li><a href="../it/index.html" hreflang="it" lang="it">Italiano</a></li>
  <li><a href="../ja/index.html" hreflang="ja" lang="ja">日本語</a></li>
</ul>
```

`<folder>/privacy/index.html`:

```html
<ul class="lang-list">
  <li><a href="../../privacy/index.html" hreflang="en" lang="en">English</a></li>
  <li><a href="../../es/privacy/index.html" hreflang="es" lang="es">Español</a></li>
  <li><a href="../../pt/privacy/index.html" hreflang="pt-BR" lang="pt-BR">Português (Brasil)</a></li>
  <li><a href="../../zh/privacy/index.html" hreflang="zh-Hans" lang="zh-Hans">简体中文</a></li>
  <li><a href="../../fr/privacy/index.html" hreflang="fr" lang="fr">Français</a></li>
  <li><a href="../../de/privacy/index.html" hreflang="de" lang="de">Deutsch</a></li>
  <li><a href="../../it/privacy/index.html" hreflang="it" lang="it">Italiano</a></li>
  <li><a href="../../ja/privacy/index.html" hreflang="ja" lang="ja">日本語</a></li>
</ul>
```

Language names are always written in their own language and are never translated. In
`<summary>`, translate the hidden label `Language:` and replace `English` with your language's
own name from the list.

## 4. Translate the text

Translate every visible text and these attributes: `<title>`, `meta name="description"`,
`og:title`, `og:description`, `og:image:alt`, `twitter:title`, `twitter:description`,
`twitter:image:alt`, the skip link, and the `<figcaption>`. There is no text in `site.css`, so
the HTML holds everything.

- Use the app's own words for the app's features: Leave, Always, Global schedule, Custom,
  Usage access, Display over other apps, Pausita Pro, notification hold, Day / Week / Month /
  Year and so on. Take them from the app's string resources for your language (app repository:
  `shared/src/commonMain/composeResources/values-<lang>/` and
  `androidApp/src/main/res/values-<lang>/`). The quote on the landing page is one of the pause
  screen lines (`block_lines`): use the app's translation of it.
- Keep the brand names as they are: Pausita, Pausita Pro, Netche, Google Play, Android.
- Keep the tone: short, calm sentences, no exclamation marks, no marketing superlatives.
- Never add an email address to the header or footer, and never add screenshots.

## 5. Privacy policy rules

- Keep the meaning exactly. Do not add, drop, soften or summarize anything. File names in
  `<code>` and permission names (`PACKAGE_USAGE_STATS`...) stay in English.
- Keep the contact address and its `mailto:` links where the English policy has them.
- Translate the dates (`Effective date: 14 December 2026. Last updated: ...`) with the same
  values.
- Add one line right after the dates saying that the English version is the reference, linked
  to it. Translate this example:

  ```html
  <p class="meta">This is a translation. If it differs from the <a href="../../privacy/index.html" hreflang="en">English version</a>, the English version applies.</p>
  ```

## 6. Check

- Open both pages from disk: styles load, icons show, and every link in the language menu and
  the footer opens the right page.
- `grep -n "@" <folder>/index.html` finds nothing; in the privacy page, only the `mailto:` links
  of the policy body.
- When the English pages change, update every language in the same change.
