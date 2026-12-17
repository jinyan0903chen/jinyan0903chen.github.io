# Jinyan (Emily) Chen — personal website

Static single-page site for GitHub Pages.

```
index.html               the whole site
images/profile.jpg       portrait in the top section (add this file)
images/talks/            one photo per "Recent Talks & Visits" card
files/ChenJinyan_CV.pdf  full CV linked from the CV section (add this file)
```

## Talk photos

Each card already points to a file name. Drop a photo with that exact name into
`images/talks/` and it appears automatically; until then the card shows the city name.

| Card | File name |
|---|---|
| Regional Tourism Symposium, Macao (Nov 2026) | `2026-macao-1.jpg`, `2026-macao-2.jpg` (added) |
| One Belt One Road conference, Chiang Rai (2026) | `2026-chiang-rai-1.jpg`, `2026-chiang-rai-2.jpg` (added) |
| MODUL University Vienna (2025) | `2025-modul-vienna.jpg` (added) |
| Tourism Geography conference, Wuhan (2026) | `2026-wuhan.jpg` (added) |
| 15th Asia Tourism Forum, Ulaanbaatar (2026) | `2026-ulaanbaatar.jpg` (added) |
| GenAI & Pedagogical Innovation, Hong Kong (2026) | `2026-hong-kong-genai.jpg` (added) |
| One Belt One Road One Tourism, Tashkent (2025) | `2025-tashkent.jpg` (added) |
| IMPACT Conference, Hong Kong (2024) | `2024-hong-kong-impact.jpg` (added) |

Portrait-orientation photos (about 4:5) fit the cards best. Keep each under ~500 KB
(about 900 px wide is plenty).

A card can hold several photos: add more `<img>` tags inside its `talk-img` box and they
crossfade automatically, with dots to switch.

## Project images

`images/projects/` holds the pictures beside each research project.
`grf-mega-region.jpg` is the Greater Bay Area map for the GRF mega-region project.
`grf-flow-map.svg` is the animated flow-map illustration for the GBA real-time flow map GRF project.

## Social Engagement & Industry Collaboration

Photos live in `images/engagement/`. Each item shows its photos side by side at their
original proportions (nothing is cropped) and opens them full-size on click.

| Item | Files |
|---|---|
| Hebrew University field study, GBA | `huji-gba-1.jpg`, `huji-gba-2.jpg` |
| Enshi destination field study (Jun 2026) | `enshi-1.jpg`, `enshi-2.jpg`, `enshi-3.jpg` |
| PolyU SHTM delegation to Tencent | `tencent-1.jpg`, `tencent-2.jpg`, `tencent-3.jpg` |

To add a photo, copy an existing `<button class="ph" ...>` line in that item, change the file
name and set `flex` / `aspect-ratio` to the photo's width ÷ height, then add the same
number to the total in the gallery's `max-width`.
`genai-itinerary-trust.jpg` is the graphic for the GenAI itinerary trust project.
`../profile.jpg` is the portrait in the top section.
