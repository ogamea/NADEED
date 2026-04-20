# نضيد | NADEED
## دار الأدب والفكر والمعرفة

**House of Literature, Thought & Knowledge**

A static website for NADEED publishing house. No framework, no build step — deploy any HTML file server.

---

## Structure

```
nadeed/
├── index.html               ← Homepage
├── books.html               ← Books catalogue
├── authors.html             ← Authors directory
├── articles.html            ← Articles archive
├── article-detail.html      ← Article template
├── book-detail.html         ← Book page template
├── about.html               ← About NADEED
├── submit.html              ← Manuscript submission
├── contact.html             ← Contact
├── privacy.html             ← Privacy policy
├── terms.html               ← Terms of use
├── brand-freeze.html        ← Brand identity reference
│
├── nadeed-shared.css        ← Design system (single source)
├── nadeed-shared.js         ← Shared JS (nav, validation, reveal)
├── nadeed-fonts.css         ← Self-hosted @font-face declarations
├── nadeed-logo.svg          ← Canonical logo sprite (3 symbols)
├── nadeed-logo-standalone.svg ← Standalone visible logo (print/download)
│
├── fonts/                   ← ⚠ Place woff2 files here before launch
│   ├── Amiri-Regular.woff2
│   ├── Amiri-Bold.woff2
│   ├── Amiri-Italic.woff2
│   ├── NotoNaskhArabic-Regular.woff2
│   ├── NotoNaskhArabic-Bold.woff2
│   ├── CormorantGaramond-Regular.woff2
│   ├── CormorantGaramond-Italic.woff2
│   ├── EBGaramond-Regular.woff2
│   ├── EBGaramond-Italic.woff2
│   └── IBMPlexSansArabic-Regular.woff2
│
├── sitemap.xml
├── robots.txt
└── README.md
```

---

## Fonts

All fonts are **self-hosted** via `nadeed-fonts.css` with `font-display: swap`.

**Before launching**, download the woff2 files (all SIL OFL licensed):
- Amiri → https://github.com/aliftype/amiri/releases
- Noto Naskh Arabic → https://github.com/notofonts/noto-fonts
- Cormorant Garamond → https://github.com/CatharsisFonts/Cormorant/releases
- EB Garamond → https://github.com/octaviopardo/EBGaramond12
- IBM Plex Sans Arabic → https://github.com/IBM/plex/releases

Until fonts are deployed, system fonts apply automatically. No external calls are made.

---

## Logo System

`nadeed-logo.svg` contains three SVG `<symbol>` definitions:
- `#nadeed-mark-nav` — 40×50 viewBox (nav use, display at 28×35)
- `#nadeed-mark-primary` — 120×150 viewBox
- `#nadeed-mark-ceremonial` — 400×580 viewBox (hero, colophon)

**Rule**: Never draw logo geometry independently. Always reference the canonical symbols via `<use href="nadeed-logo.svg#nadeed-mark-nav"/>`.

---

## Contact

**Active email**: nadeed.pub@outlook.com  
**Domain**: nadeed.pub *(pending)*

---

## Identity

| Field | Value |
|-------|-------|
| Arabic name | نضيد |
| Latin name | NADEED |
| Descriptor | دار الأدب والفكر والمعرفة |
| Tagline | لِلْحَرْفِ قَدَر |
| Prohibited | NADID / دار نشر رقمية / NADEED Publishing |

---

## Deployment Checklist

- [ ] Place `/fonts/*.woff2` files on server
- [ ] Point domain to hosting
- [ ] Test `nadeed-logo.svg` loads (same-origin required for `<use>` cross-file)
- [ ] Verify `nadeed-shared.css` and `nadeed-shared.js` load before page scripts
- [ ] Upload `sitemap.xml` to Google Search Console
- [ ] Confirm `robots.txt` accessible at root
- [ ] Replace placeholder book/article content with real content
- [ ] Set up email routing for nadeed.pub@outlook.com

---

*Brand Freeze Document: `brand-freeze.html`*
