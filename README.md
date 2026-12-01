# Mohamed Sami – Engineering & Digital Innovation Portfolio

Static, self-contained portfolio site (HTML, CSS, JavaScript; no build step needed to publish, no backend).

- `index.html` – the English site (default)
- `ar/index.html` – the Arabic site (right to left), linked from the English / عربي switch in the menu
- `assets/img` – screenshots and photos (WebP, with `_t` thumbnails)
- `assets/video` – demo videos (MP4) and posters
- `assets/docs` – downloadable CV (PDF)
- `assets/fonts` – self-hosted fonts: Archivo (Latin) and Cairo (Arabic, SIL Open Font License)
- `assets/logos` – company logos

## Features
Light and dark mode (follows the visitor's device; the moon/sun button switches and remembers the choice),
a mobile menu, the career critical path, a numbers strip, an interactive project map
(outlines from Natural Earth, public domain) and the Turnaround before/after switch.

## Public version
Contract values are rounded and exact monetary figures and contract numbers are blurred in screenshots and videos.
The unredacted offline version is kept separately and is not published.

## Visitor statistics (GoatCounter, optional)
Cookie-free counting of visits and of what recruiters open (projects, photos, case studies, CV downloads, videos).
It is switched off until you add your code:
1. Create a free account at https://www.goatcounter.com and choose a code, e.g. `mohamedsami`.
2. In **both** `index.html` and `ar/index.html`, find `const GOATCOUNTER_CODE = '';` and put the code between the quotes.
3. Upload both files. Statistics appear in your GoatCounter dashboard; a one-line notice appears in the footer.

## Updating
Edit or replace files, then upload them to this repository (Add file → Upload files). GitHub Pages republishes in about a minute.
If you change the English text, rebuild the Arabic page with the tools in the `06_Site_Build_Tools` folder on your computer so both stay in sync.
