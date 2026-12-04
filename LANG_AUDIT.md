# Language audit — dayinportugal.com

Scanned every HTML file in this repository (English at the site root, plus `/es/`, `/fr/`, `/de/` and `/pt/`), the shared translation JSON, the menu and consent strings, `sitemap.xml`, and `page-langs.js`.

## Languages the site offers

Netmend (or any other site) can copy this set. There are **five** languages. Portuguese is European Portuguese (`pt-PT`), not Brazilian.

| Code | Language | `html lang` | `og:locale` | URL |
| --- | --- | --- | --- | --- |
| `en` | English | `en` | `en_GB` | `https://dayinportugal.com/…` (no prefix). This is also `x-default`. |
| `es` | Spanish | `es` | `es_ES` | `https://dayinportugal.com/es/…` |
| `fr` | French | `fr` | `fr_FR` | `https://dayinportugal.com/fr/…` |
| `de` | German | `de` | `de_DE` | `https://dayinportugal.com/de/…` |
| `pt` | European Portuguese | `pt-PT` | `pt_PT` | `https://dayinportugal.com/pt/…` |

### How the language switcher works

- The control is `lang.js`. The button shows only the **current** language’s flag (English uses the UK flag). The menu lists English, Español, Français, Deutsch and Português, each with `hreflang` and, for Portuguese, `lang="pt-PT"`.
- **URLs**, not a cookie, are the source of truth. English is the root. The other four languages are a path prefix (`/es/`, `/fr/`, `/de/`, `/pt/`). The same path after the prefix is the same page (`/porto-guide` and `/fr/porto-guide`).
- The choice is remembered in **`localStorage`** under `dip-lang` (not a cookie). A click also sets `sessionStorage` `dip-lang-link` so the next load knows the visitor just used the switcher.
- Only the **English homepage** (`/` or `/index.html`) redirects to a saved non-English language. It does not redirect bots, back/forward navigations, or arrivals that just came from the switcher.
- If `page-langs.js` (`window.DIP_PAGES`) says the current page does not exist in the chosen language, the switcher goes to that language’s homepage instead of a missing URL.
- Translated guide pages carry `<link rel="alternate" hreflang="…">` for `en`, `es`, `fr`, `de`, `pt` and `x-default` (the English URL).
- Experience detail pages (`/experiences/…`) exist only in English. Home-page “Details” links say so in the other languages.
- Six business tools are **only in European Portuguese**. Their canonical URL is `/pt/…`. Root, `/es/`, `/fr/` and `/de/` copies 301 to that URL (`_redirects`, forced). They are listed only under `pt` in `DIP_PAGES`.

Pages that exist in English but not in the other four languages (experience details, most 2026 moving guides, the Douro planner) stay in English. Cards and footer links that point at them now use the page’s language for the link text, with `hreflang="en"` and `lang="en"` on the English summary.

## Fixes

Counts are replacements applied in this change. “Every translated page” means each HTML file under that language folder.

| Page | Language | Problem | Fix |
| --- | --- | --- | --- |
| Every page under `/es/`, `/fr/`, `/de/`, `/pt/` | es, fr, de, pt | Header social buttons were labelled in English (“Day in Portugal on Pinterest / Instagram”, “Facebook”). | `aria-label` translated (en Pinterest/Instagram/Facebook, sur, auf, no). Visible footer name stays “Facebook” (the brand). About 3 labels × every translated page. |
| Photo credits (`credits.html` and captions) | es, fr, de, pt | English “from Torres Vedras” and “from Istanbul, TURKEY” left in the credit line. | es/fr/pt “de …”, de “aus …”, with the country name in that language (7 es, 3 fr, 7 de, 7 pt). |
| Hubs, related cards and footers (`moving-to-portugal`, visa hubs, every footer) | es, fr, de, pt | Titles of English-only guides were still English (“Moving to Portugal in 2026”, “Visa income calculator”, “NIF and NISS”, …) even though a badge already said the page is in English. | Short title translated (26 es, 26 fr, 26 de, 22 pt). Footer anchors for those URLs: 205 es, 205 fr, 205 de, 215 pt, each with `hreflang="en"` and `lang="en"`. The English description keeps `lang="en"` (100 cards). Affiliate query strings were not edited. |
| `/`, `/es/`, `/fr/`, `/de/`, `/pt/` home experience grid | es, fr, de, pt | “Details” opened an English-only experience page with no warning. | Link text is now “Detalhes (em inglês)”, “Detalles (en inglés)”, “Détails (en anglais)”, “Details (auf Englisch)”. 17 links on each home page. Map pop-ups use the same string from `experiences.js`. |
| `pt/portugal-d7-visa.html`, `pt/portugal-d8-digital-nomad-visa.html` and the pt JSON | pt-PT | Pre-1990 spelling “exactamente”. | “exatamente” (Acordo Ortográfico; “de facto” and “secção” were already correct European forms and were left as they are). |
| `pt/lisbon-airport-transfer.html` | pt-PT | Article headline in JSON-LD was a lowercase fragment: “do aeroporto de Lisboa à cidade”. | “Do aeroporto de Lisboa à cidade”. |
| `/fr/` pages with the “Tout voir:” hub link | fr | Missing the space French typography uses before a colon. | “Tout voir :” (29). |
| Root `vsme-simples.html`, `avaliacoes-google.html`, `menu-qr.html`, `qr-avaliacoes.html`, `ecra-tv.html`, `cartao-de-grupo.html` | were `lang="en"` with a Portuguese body and English chrome (“Keep planning”, “Related guides”, “Skip to content”, English card titles) | The pages are European Portuguese business offers. | `html lang="pt-PT"`, Portuguese chrome (79 strings), canonical `https://dayinportugal.com/pt/…`, `noindex` on the non-canonical copies. `/pt/…` is indexed, with `hreflang="pt"` and `x-default`. |
| Copies under `/es/`, `/fr/`, `/de/` of those six tools | es, fr, de | `html lang` matched the folder, but the body is Portuguese. | Canonical moved to `/pt/…`, `noindex`, and a forced 301 in `_redirects` so visitors land on the Portuguese page. 18 files. |
| `sitemap.xml` | all | Language URLs were a flat list, without `xhtml:link` alternates, and it omitted some real URLs while the Portuguese-only tools were not grouped on the Portuguese URL. | Rebuilt: 81 page groups, 229 URLs, each with `hreflang` only for languages that actually exist. `x-default` is English, or the Portuguese URL when that page exists only in Portuguese. 404, noindex demos, and `/douro` (which 301s to `/douro-day`) are omitted. |
| Shop and QR images (`loja.html`, `qr-avaliacoes.html`, each language) | all | A few images had no `loading="lazy"`. | `loading="lazy"` and `decoding="async"` on 15 images. Heroes with `fetchpriority="high"` were left eager. |
| Header on viewports under 820px | all | Logo, three social icons, search, menu and the language flag competed for one row. | Social icons hide in the header on small screens (they remain in the footer). Logo, search, menu and language stay on one row. In-page anchors get `scroll-margin-top` so the sticky header does not cover them. |
| Experience pages | en | `experience.css` was linked twice. | Duplicate stylesheet link removed (21 pages). |

### Checked and left as they are

- “toda a gente” on the Portuguese fado and Lello pages is European Portuguese (“everyone”), not Brazilian “a gente” = “we”.
- “de facto”, “secção”, “telemóvel”, “autocarro”, “comboio”, “ecrã”, “pequeno-almoço” were already the European forms.
- English-only guide cards keep an English description plus the existing badge (“em inglês”, “en inglés”, “en anglais”, “auf Englisch”). The title is now in the page language.
- Experience detail pages are English only. They were not copied into four new languages (that would be new guide pages, and several would not add facts beyond the English page).
- Demo assistants inside `/demos/` speak Portuguese, English, French and Spanish. They have no German script, so a German demo URL still starts that widget in English. The surrounding page chrome is German.
- Prices were not rewritten. The i18n checker’s “price mismatch” warnings compare `€12` with `12 €` / `12,50 €` and are a format difference, not a changed amount.

## Page inventory

HTML files actually in the tree. Netlify serves extensionless URLs (`porto-guide.html` → `/porto-guide`). `demo/` client samples are Portuguese (`lang="pt-PT"`) and are not part of the public guide. Files under `demos/` are `noindex`.

## en (97 HTML files)
- `404.html`
- `airport-transfers.html`
- `avaliacoes-google.html`
- `aveiro-day-trip.html`
- `book-first.html`
- `book.html`
- `braga-guimaraes-day-trip.html`
- `bring.html`
- `cartao-de-grupo.html`
- `cascais-day-trip.html`
- `credits.html`
- `d7-vs-d8-visa-portugal.html`
- `demo/auto-agra-nova/index.html`
- `demo/bastardos/index.html`
- `demo/luisa-silva-cabeleireiros/index.html`
- `demo/oficina-carlos-alberto-abilio-ferreira/index.html`
- `demo/pneus-paulo-c-santos/index.html`
- `demo/vetconde/index.html`
- `demos/31-de-janeiro/index.html`
- `demos/al-exemplo/index.html`
- `demos/autor-guesthouse/index.html`
- `demos/clinica-exemplo/index.html`
- `demos/imobiliaria-exemplo/index.html`
- `demos/index.html`
- `demos/o-poboa/index.html`
- `demos/restaurante-exemplo/index.html`
- `disclosure.html`
- `douro-day.html`
- `douro-planner/index.html`
- `douro.html`
- `ecra-tv.html`
- `evora-day-trip.html`
- `experiences/alfama-self-guided-audio-walk-lisbon.html`
- `experiences/aveiro-costa-nova-day-trip-from-porto.html`
- `experiences/braga-guimaraes-day-trip-from-porto.html`
- `experiences/cascais-day-trip-from-lisbon-by-train.html`
- `experiences/douro-valley-day-trip-from-porto.html`
- `experiences/evora-day-trip-from-lisbon-by-train.html`
- `experiences/index.html`
- `experiences/jeronimos-monastery-tickets.html`
- `experiences/lisbon-food-and-wine-tour.html`
- `experiences/lisbon-sunset-sailing-tagus.html`
- `experiences/lisbon-tuk-tuk-tour.html`
- `experiences/livraria-lello-tickets-porto.html`
- `experiences/paiva-walkways-arouca-516-day-trip-from-porto.html`
- `experiences/pastel-de-nata-class-lisbon.html`
- `experiences/pena-palace-tickets-sintra.html`
- `experiences/porto-fado-dinner.html`
- `experiences/porto-food-and-wine-tour.html`
- `experiences/porto-six-bridges-cruise.html`
- `experiences/porto-sunset-cruise-port-wine.html`
- `experiences/povoa-de-varzim-beach-day-from-porto.html`
- `experiences/taylors-port-cellar-and-wow-porto.html`
- `fado-in-porto.html`
- `gaia-port-cellars.html`
- `index.html`
- `lisbon-3-days.html`
- `lisbon-airport-transfer.html`
- `lisbon-book-first.html`
- `lisbon-cost-of-living-2026.html`
- `lisbon-guide.html`
- `lisbon-where-to-stay.html`
- `livraria-lello-tickets.html`
- `loja.html`
- `menu-qr.html`
- `move-to-portugal-2026.html`
- `moving-to-portugal-from-the-uk.html`
- `moving-to-portugal-from-the-usa.html`
- `moving-to-portugal.html`
- `negocios/index.html`
- `open-a-bank-account-in-portugal.html`
- `porto-3-days.html`
- `porto-airport-transfer.html`
- `porto-cost-of-living-2026.html`
- `porto-day-trips.html`
- `porto-food-tours.html`
- `porto-guide.html`
- `porto-river-cruise.html`
- `portugal-aima-residence-permit.html`
- `portugal-cost-of-living-2026.html`
- `portugal-d7-visa.html`
- `portugal-d8-digital-nomad-visa.html`
- `portugal-family-reunification.html`
- `portugal-healthcare-for-expats.html`
- `portugal-nif-niss.html`
- `portugal-tax-residency-2026.html`
- `portugal-visa-document-checklist.html`
- `portugal-visa-income-calculator.html`
- `povoa-base.html`
- `privacidade-servicos.html`
- `privacy.html`
- `qr-avaliacoes.html`
- `rent-car.html`
- `renting-in-portugal-as-a-foreigner.html`
- `sintra-day-trip.html`
- `stay.html`
- `vsme-simples.html`

## es (51 HTML files)
- `es/404.html`
- `es/airport-transfers.html`
- `es/avaliacoes-google.html`
- `es/aveiro-day-trip.html`
- `es/book-first.html`
- `es/book.html`
- `es/braga-guimaraes-day-trip.html`
- `es/bring.html`
- `es/cascais-day-trip.html`
- `es/credits.html`
- `es/demos/31-de-janeiro/index.html`
- `es/demos/al-exemplo/index.html`
- `es/demos/autor-guesthouse/index.html`
- `es/demos/clinica-exemplo/index.html`
- `es/demos/imobiliaria-exemplo/index.html`
- `es/demos/index.html`
- `es/demos/o-poboa/index.html`
- `es/demos/restaurante-exemplo/index.html`
- `es/disclosure.html`
- `es/douro-day.html`
- `es/douro.html`
- `es/evora-day-trip.html`
- `es/fado-in-porto.html`
- `es/gaia-port-cellars.html`
- `es/index.html`
- `es/lisbon-3-days.html`
- `es/lisbon-airport-transfer.html`
- `es/lisbon-book-first.html`
- `es/lisbon-guide.html`
- `es/lisbon-where-to-stay.html`
- `es/livraria-lello-tickets.html`
- `es/loja.html`
- `es/menu-qr.html`
- `es/moving-to-portugal.html`
- `es/negocios/index.html`
- `es/porto-3-days.html`
- `es/porto-airport-transfer.html`
- `es/porto-day-trips.html`
- `es/porto-food-tours.html`
- `es/porto-guide.html`
- `es/porto-river-cruise.html`
- `es/portugal-d7-visa.html`
- `es/portugal-d8-digital-nomad-visa.html`
- `es/povoa-base.html`
- `es/privacidade-servicos.html`
- `es/privacy.html`
- `es/qr-avaliacoes.html`
- `es/rent-car.html`
- `es/sintra-day-trip.html`
- `es/stay.html`
- `es/vsme-simples.html`

## fr (51 HTML files)
- `fr/404.html`
- `fr/airport-transfers.html`
- `fr/avaliacoes-google.html`
- `fr/aveiro-day-trip.html`
- `fr/book-first.html`
- `fr/book.html`
- `fr/braga-guimaraes-day-trip.html`
- `fr/bring.html`
- `fr/cascais-day-trip.html`
- `fr/credits.html`
- `fr/demos/31-de-janeiro/index.html`
- `fr/demos/al-exemplo/index.html`
- `fr/demos/autor-guesthouse/index.html`
- `fr/demos/clinica-exemplo/index.html`
- `fr/demos/imobiliaria-exemplo/index.html`
- `fr/demos/index.html`
- `fr/demos/o-poboa/index.html`
- `fr/demos/restaurante-exemplo/index.html`
- `fr/disclosure.html`
- `fr/douro-day.html`
- `fr/douro.html`
- `fr/evora-day-trip.html`
- `fr/fado-in-porto.html`
- `fr/gaia-port-cellars.html`
- `fr/index.html`
- `fr/lisbon-3-days.html`
- `fr/lisbon-airport-transfer.html`
- `fr/lisbon-book-first.html`
- `fr/lisbon-guide.html`
- `fr/lisbon-where-to-stay.html`
- `fr/livraria-lello-tickets.html`
- `fr/loja.html`
- `fr/menu-qr.html`
- `fr/moving-to-portugal.html`
- `fr/negocios/index.html`
- `fr/porto-3-days.html`
- `fr/porto-airport-transfer.html`
- `fr/porto-day-trips.html`
- `fr/porto-food-tours.html`
- `fr/porto-guide.html`
- `fr/porto-river-cruise.html`
- `fr/portugal-d7-visa.html`
- `fr/portugal-d8-digital-nomad-visa.html`
- `fr/povoa-base.html`
- `fr/privacidade-servicos.html`
- `fr/privacy.html`
- `fr/qr-avaliacoes.html`
- `fr/rent-car.html`
- `fr/sintra-day-trip.html`
- `fr/stay.html`
- `fr/vsme-simples.html`

## de (51 HTML files)
- `de/404.html`
- `de/airport-transfers.html`
- `de/avaliacoes-google.html`
- `de/aveiro-day-trip.html`
- `de/book-first.html`
- `de/book.html`
- `de/braga-guimaraes-day-trip.html`
- `de/bring.html`
- `de/cascais-day-trip.html`
- `de/credits.html`
- `de/demos/31-de-janeiro/index.html`
- `de/demos/al-exemplo/index.html`
- `de/demos/autor-guesthouse/index.html`
- `de/demos/clinica-exemplo/index.html`
- `de/demos/imobiliaria-exemplo/index.html`
- `de/demos/index.html`
- `de/demos/o-poboa/index.html`
- `de/demos/restaurante-exemplo/index.html`
- `de/disclosure.html`
- `de/douro-day.html`
- `de/douro.html`
- `de/evora-day-trip.html`
- `de/fado-in-porto.html`
- `de/gaia-port-cellars.html`
- `de/index.html`
- `de/lisbon-3-days.html`
- `de/lisbon-airport-transfer.html`
- `de/lisbon-book-first.html`
- `de/lisbon-guide.html`
- `de/lisbon-where-to-stay.html`
- `de/livraria-lello-tickets.html`
- `de/loja.html`
- `de/menu-qr.html`
- `de/moving-to-portugal.html`
- `de/negocios/index.html`
- `de/porto-3-days.html`
- `de/porto-airport-transfer.html`
- `de/porto-day-trips.html`
- `de/porto-food-tours.html`
- `de/porto-guide.html`
- `de/porto-river-cruise.html`
- `de/portugal-d7-visa.html`
- `de/portugal-d8-digital-nomad-visa.html`
- `de/povoa-base.html`
- `de/privacidade-servicos.html`
- `de/privacy.html`
- `de/qr-avaliacoes.html`
- `de/rent-car.html`
- `de/sintra-day-trip.html`
- `de/stay.html`
- `de/vsme-simples.html`

## pt (53 HTML files)
- `pt/404.html`
- `pt/airport-transfers.html`
- `pt/avaliacoes-google.html`
- `pt/aveiro-day-trip.html`
- `pt/book-first.html`
- `pt/book.html`
- `pt/braga-guimaraes-day-trip.html`
- `pt/bring.html`
- `pt/cartao-de-grupo.html`
- `pt/cascais-day-trip.html`
- `pt/credits.html`
- `pt/demos/31-de-janeiro/index.html`
- `pt/demos/al-exemplo/index.html`
- `pt/demos/autor-guesthouse/index.html`
- `pt/demos/clinica-exemplo/index.html`
- `pt/demos/imobiliaria-exemplo/index.html`
- `pt/demos/index.html`
- `pt/demos/o-poboa/index.html`
- `pt/demos/restaurante-exemplo/index.html`
- `pt/disclosure.html`
- `pt/douro-day.html`
- `pt/douro.html`
- `pt/ecra-tv.html`
- `pt/evora-day-trip.html`
- `pt/fado-in-porto.html`
- `pt/gaia-port-cellars.html`
- `pt/index.html`
- `pt/lisbon-3-days.html`
- `pt/lisbon-airport-transfer.html`
- `pt/lisbon-book-first.html`
- `pt/lisbon-guide.html`
- `pt/lisbon-where-to-stay.html`
- `pt/livraria-lello-tickets.html`
- `pt/loja.html`
- `pt/menu-qr.html`
- `pt/moving-to-portugal.html`
- `pt/negocios/index.html`
- `pt/porto-3-days.html`
- `pt/porto-airport-transfer.html`
- `pt/porto-day-trips.html`
- `pt/porto-food-tours.html`
- `pt/porto-guide.html`
- `pt/porto-river-cruise.html`
- `pt/portugal-d7-visa.html`
- `pt/portugal-d8-digital-nomad-visa.html`
- `pt/povoa-base.html`
- `pt/privacidade-servicos.html`
- `pt/privacy.html`
- `pt/qr-avaliacoes.html`
- `pt/rent-car.html`
- `pt/sintra-day-trip.html`
- `pt/stay.html`
- `pt/vsme-simples.html`

