# Filo — personal portfolio site · handover

ملخص بالعربي في آخر الملف.

## What this is

A static site for **Filopater Milad (فيلو)** — network / CCTV / IT technician in Egypt.
Arabic-first (RTL) with a full English version toggled in place. **No build step, no framework, no npm, no dependencies** — plain HTML + CSS + vanilla JS. Hosted on GitHub Pages.

- Live: https://filopater-melad.github.io/Portfolio/
- Repo: https://github.com/Filopater-Melad/Portfolio (branch `main`, served from the repo root)

## Files — exactly 55, all required

| File | What it is |
|---|---|
| `index.html` | Home: hero, offers, products, work carousel, process, reviews, places, about, FAQ, contact |
| `services.html` | Services detail page |
| `devices.html` | Devices page |
| `404.html` | Not-found page |
| `mobile.css` | Mobile stylesheet, linked from the pages |
| `split/*.css` | Per-breakpoint stylesheets linked from the pages: `base`, `desktop`, `large`, `laptop`, `tablet-portrait`, `tablet-landscape`, `mobile-portrait`, `mobile-landscape`, `tv` |
| `fonts/*.woff2` | Self-hosted fonts — see the font map below |
| `outfit-latin.woff2`, `outfit-latin-ext.woff2` | Outfit — the English headings font |
| `filo-cut-dark*.webp`, `filo-cut-light*.webp` | Hero cut-out portrait, 2 themes × 3 widths (`srcset`) |
| `work-1..5.webp`, `work-1..5-600.webp` | Project images (`srcset`) |
| `about.webp`, `profile.webp` | About photo, header avatar (WebP) |
| `preview.jpg` | Social/link preview (`og:image`). Deliberately kept JPEG: WhatsApp, Facebook and LinkedIn do not reliably read WebP for link previews. It is never shown on the page. |

Nothing else is needed. Do not add demo/test files to the deploy folder.

### Font map (all self-hosted, no external requests)

| Family | Used for | Files |
|---|---|---|
| IBM Plex Sans Arabic 400 / 500 / 600 / 700 | Arabic body text | `fonts/ibm-plex-sans-arabic-{weight}-{arabic,latin,latin-ext,cyrillic-ext}.woff2` |
| Zain 900 (declared in CSS as `'Filo Display'`) | Arabic headings | `fonts/zain-900-arabic.woff2` |
| DM Sans | English body text | `fonts/dm-sans-latin.woff2`, `fonts/dm-sans-latin-ext.woff2` |
| Outfit | English headings, nav, buttons | `outfit-latin.woff2`, `outfit-latin-ext.woff2` |

`-latin-ext` files only cover extended Latin glyphs (`Ā Ē €` …) via `unicode-range`; they are tiny and are only downloaded when such a character appears.

## Language system

- Every text node carries `data-ar` and `data-en`. `setLanguage()` swaps `textContent`, `<html lang/dir>`, aria-labels and the page `<title>`.
- Stored in `localStorage` key **`filo-lang`** (`"ar"` | `"en"`). Arabic is the default.
- English is a mirror of the same DOM, not a separate page.
- **Rule:** never change one language alone. Every `data-ar` must keep a matching `data-en`.

## Theme system

- `html[data-theme="dark"|"light"]` + CSS variables in `:root`.
- `localStorage` key **`filo-theme`**.
- The hero loads two `<img>` (`cut-img--dark` / `cut-img--light`); CSS shows the one matching the theme.

## Hero mechanics — the most fragile part

`.hero-cut-stage` contains `.cut-word` (the big outlined "FILO" behind the head), `.cut-img` (the portrait) and `.cut-badge`.

- `fitWord()` sizes and positions `.cut-word` so it sits behind the head, using a silhouette function of the portrait (`silAt()`). It depends on the image's `offsetTop` / `offsetHeight`.
- `placeWord()` runs first inside `fitWord()` and anchors the word's vertical position to the image: `top = imageTop + 23% of image height`. If the image moves in CSS the word follows. **Do not re-introduce a fixed `bottom:%` anchor** — that was a bug: the image moved and the word stayed behind.
- `micro-tilt`: small pointer-driven translate/rotate on the image and copy.
- Entrance animation: `cutRise` on **both** `.cut-img` and `.cut-word` (they must animate together).

## Hard rules — approved by the client, do not change without asking him

1. **Mobile (≤640px) is frozen.** It was approved pixel-for-pixel: hero image 326×447 at `left:10px` (RTL), promise cards stacked (55 / 56 / 55 px tall). Any new rule must be scoped so it cannot reach ≤640px.
2. **Tablet rules live in `@media (min-width:641px) and (max-width:1100px)`** — never in a bare `max-width:1100px` block. A bare block once leaked tablet rules onto phones and blew the hero image up from 326×447 to 442×607.
3. The hero portrait is **hard-cut at its left edge** in the source image. The sliced shoulder is softened with a CSS mask only. Never crop or re-export the image file, and never stick it flush to the edge.
4. English mirrors Arabic: image on the **right** edge + text on the left; Arabic has the image on the **left** + text on the right.
5. The three promise cards stay as **3 cards in one row** on ≥641px; the strip is `width:max-content` so it ends where the text ends (no empty space beside the text).
6. Do not change copy (Arabic or English) without his approval.

## Known open items

- The English header still uses `direction:rtl` (brand on the right, nav reads Contact → Home). Pending the client's decision.
- Some `aria-label`s and page `<title>`s may still be Arabic-only when the site is in English.
- `split/desktop.css`, `split/large.css` and `split/tv.css` are currently identical — harmless, can be consolidated.
- `canonical` / `og:url` point to the `github.io` address; a custom domain would need them updated.

## Deploy

Upload the **contents of this folder** to the repo root on branch `main`. GitHub Pages serves it as-is, no build. After uploading, hard-refresh the browser (the pages are cached).

---

## ملخص بالعربي (لفيلو)

الموقع ثابت: HTML + CSS + JavaScript بس، من غير أي build ولا مكتبات. 55 ملف بس وكلهم مستخدمين.

- العربي هو الأساس والإنجليزي نسخة كاملة بتتبدل في نفس الصفحة، وكل نص عنده `data-ar` و `data-en`.
- الثيم (فاتح/غامق) بيتخزن في المتصفح، وكذلك اللغة.
- صورة الهيرو والاسم FILO ورا الراس: الاسم مربوط بمكان الصورة، فلو الصورة اتحركت الاسم بيتحرك معاها.
- **الموبايل متقفل** — أي تعديل جديد لازم يتحصر في مقاسه ومايلمسش الموبايل.
- الكلام (عربي/إنجليزي) مايتغيرش من غير موافقته.
