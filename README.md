# Word Search – No Ads! — site

Static marketing and support site for **Word Search – No Ads!**, a calm, illustrated word
search for iPhone, iPad and Mac-class wide windows.

- <https://benjamin-mogensen.github.io/word-search-site/>
- <https://benjamin-mogensen.github.io/word-search-site/support.html>
- <https://benjamin-mogensen.github.io/word-search-site/privacy.html>

The support and privacy URLs are the two links App Store Connect requires. The privacy policy is
published in English and Spanish on one page.

Plain HTML5, no build step and no frameworks. Every page is self-contained: inline CSS, the system
font stack, no JavaScript, no cookies, no analytics, no external fonts, scripts or images. GitHub
Pages serves the repository root of `main`.

## Files

| File | Purpose |
|---|---|
| `index.html` | Landing page: icon, pitch, feature blocks, free/paid section, screenshot strip, footer links |
| `support.html` | App Store "Support URL": restore, reset, word reports, contact and FAQ |
| `privacy.html` | App Store "Privacy Policy URL": policy in English, then Spanish (`<section lang="es">`) |
| `images/icon.png` | 1024×1024 app icon, used as the favicon and on the landing page |
| `images/header.png` | 2400×1000 marketing header |
| `images/social-card.png` | 1200×630 Open Graph / Twitter card |
| `tools/make_images.py` | Generates the three images above with Pillow, procedurally |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## Publishing

GitHub Pages serves `main` at the repository root. Normal changes need only a commit and push:

```bash
git add -A && git commit -m "doc: update support page" && git push
```

First-time setup of the repository and Pages:

```bash
gh repo create benjamin-mogensen/word-search-site --public --source=. --push
gh api -X POST repos/benjamin-mogensen/word-search-site/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
# If Pages already exists, use PATCH instead of POST.
```

Verify the three URLs return 200:

```bash
for p in "" support.html privacy.html; do
  curl -s -o /dev/null -w "%{http_code}  $p\n" \
    "https://benjamin-mogensen.github.io/word-search-site/$p"
done
```

Pages builds take a minute or two after the first push. A 404 immediately after enabling Pages is
usually a build in progress, not a missing file.

## Screenshot placeholders

Until real captures exist, `index.html` uses four `<div class="shot">` blocks with the phone aspect
ratio (1320 / 2868), each labelled with the screenshot it will hold. Replace a block with:

```html
<img src="images/shot-1.png" alt="…" width="1320" height="2868" loading="lazy">
```

and let `.shot` keep the frame, radius and shadow (`img { width: 100%; height: 100%; object-fit:
cover; display: block; }`).

Planned files, required sizes and the alt text currently carried by each placeholder:

| File | Size | Alt text |
|---|---|---|
| `images/shot-1.png` | 1320×2868 (phone) | The home shelf of twelve illustrated category covers, with the Continue and Daily cards above it |
| `images/shot-2.png` | 1320×2868 (phone) | An easy 8×8 board part-way through, with one found word marked in a tomato stroke |
| `images/shot-3.png` | 1320×2868 (phone) | A giant 20×20 board zoomed in, with the word list alongside |
| `images/shot-4.png` | 1320×2868 (phone) | The win card showing three stars, the time and a personal best |
| `images/shot-ipad-1.png` | 2064×2752 (iPad) | A wide board filling an iPad screen in landscape — optional, for a future layout |
| `images/header.png` | 2400×1000 | Marketing header (generated) |
| `images/social-card.png` | 1200×630 | Social card, referenced by the Open Graph tags |
| `images/icon.png` | 1024×1024 | App icon and favicon (generated) |

Screenshots are not referenced by the pages yet, so the site never shows a broken image. When the
iPad capture exists, add it to the strip or a separate wide-screen section rather than stretching
the phone frames.

## Artwork

All three images are drawn from scratch by `tools/make_images.py` — no external assets, no fonts
beyond the macOS system fonts. Palette: paper `#F6EBD9`, ink `#1F3A4D`, tomato `#E4572E`, mustard
`#F2B134`, leaf `#4C9F70`, sky `#4DA8DA`, plum `#7A3E65`.

```bash
python3 tools/make_images.py   # requires Pillow; rewrites the three PNGs and prints their sizes
```

The icon is a 4×4 cream letter-tile grid on deep ink with a single tomato marker stroke over
`CALM`. The header repeats the tile field on the right with the wordmark on warm paper. The social
card is the same identity at 1200×630 with the product name typeset in Avenir Next Demi Bold.

## Editing notes

- Keep the product facts in step with the app: 12 categories, five sizes (8×8 to 20×20), 300
  boards per language (English and Spanish), 10 free boards per language, one-time **All Boards**
  purchase. Never publish a price; say the price is shown in the App Store.
- The reality is stricter than the marketing: no ads, accounts, tracking, analytics, subscriptions,
  third-party SDKs, iCloud sync, Game Center or widgets. Do not add claims the app cannot keep.
- The privacy page must keep both languages, the "Last updated" date and the statements about no
  data, no ads, no tracking, no SDKs and no account.
- Contrast is checked for the palette in both colour schemes; tomato is used for large display
  text and decoration only, never for small body text on paper.
