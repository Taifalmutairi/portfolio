# Taif Mohammed — Portfolio

A one-page static site: `index.html` with all images and fonts beside it in the root (no assets folder). No build step. Hosted on GitHub Pages.
The owner talks in Arabic (Saudi dialect); reply in Arabic, keep English terms in English.

## Privacy rules (never break)
- Never show spend, budget, sales, or any number next to ريال / currency. Use placeholders in HTML, never real values hidden by CSS.
- No company names in result headings.
- Blur is baked into images (dates in the Palm deck, the email in the hotel screenshot, "Sensitive Classification – Internal" footers).
- Don't invent facts or details that the owner didn't give.

## Design rules
- Palette: dark plum, gold, rose. Calm, not loud.
- Minimal text, one key info at a time, consistent typography, no empty gaps.
- Responsive on desktop and mobile with no horizontal scroll, in Arabic and English (EN/عربي toggle via `html[lang][dir]` and `data-l` spans).
- English terms stay in English (Geo-targeting, Google Ads, Replit...).
- Numbers are clean, no decimals. Arabic order: %9+, %170+, ×24, %40, 36,000+. English: +9%, +170%, 24×.
- Every small title (not a section heading) is gold, same style (`.ev-sub, .dk-t h3, .tg h3`), with no dash.
- Evidence images in results and tracking: dark overlay + highlight on the key item, NOT clickable.
- Nothing opens in a lightbox. Presentation decks keep the fanned stack look and are swiped in place (touch, mouse drag, trackpad, arrow keys) with dots under them.
- Fonts: Arabic uses Amiri (bundled beside index.html) for the name, h2 and result h3; English uses Cormorant Garamond for the same three (name in italic). IBM Plex Sans Arabic / Readex Pro for body in both.
- Hero name "طيـف محمـــد": no diacritics, kashida between م and د, echo layers that react to mouse, touch, tilt and scroll.
- English name "Taif Mohammed" mirrors the Arabic: same white echo layers, in Cormorant Garamond italic (hero and top bar).
- Role line under the hero name (مسوّقة رقمية / Digital Marketer) starts where the name starts.

## Sections
Hero → 01 الأدوات → 02 الربط التقني (GTM) → 03 نتائج الحملات → 04 محتويات تفاعلية → 05 العروض التقديمية → Contact (icons only: WhatsApp, LinkedIn, Email; no text, no copy buttons).

## Check before pushing
Test at 1440, 1100, 390 and 360 px widths in both languages; `scrollWidth` must equal the window width.
