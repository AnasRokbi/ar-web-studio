# Arabic websites done properly

Read this whenever the site is in Arabic or bilingual. An Arabic site that is just an English design flipped with `dir="rtl"` and machine-translated copy looks cheap to Arabic readers instantly. These are the details that make it feel native.

## Contents
1. Language and copy
2. Typography
3. Layout and mirroring
4. Mixed-direction content (bidi)
5. Numbers, dates, currency, phones
6. Market norms by region
7. Imagery
8. SEO and bilingual structure
9. Forms

## 1. Language and copy

- **Choose the register in the intake:** simplified Modern Standard Arabic (فصحى مبسطة) suits most businesses and every Arab country. Dialect (Egyptian, Gulf, Levantine, Maghrebi) can work for headlines and CTAs of casual brands (cafés, youth brands) if the client wants it. Never mix registers inside one block.
- **Write in Arabic first; don't translate from English.** Translated copy carries tells: «قم بـ...» constructions, literal idioms, long passive sentences, English word order. Short, active, direct sentences read best.
- Headlines: short and concrete about the customer's benefit or the place's character. Avoid empty superlatives («الأفضل»، «الرائد») unless backed by a real fact from the client.
- CTAs as natural verbs: «احجز طاولتك»، «راسلنا على واتساب»، «اطلب الآن»، «اتصل بنا».
- Use the client's own words where possible (how they describe their food, method or story); it's what makes the copy specific.
- Keep foreign brand and product names in Latin script when that's how customers know them.

## 2. Typography

- Arabic glyphs look smaller than Latin at the same size: use a slightly larger body size (around 17–18px) and line height of about 1.7–1.9.
- **Never** add letter-spacing to Arabic (it breaks the joined letters), never use italics (Arabic has no true italic; browsers fake a slant), and avoid synthetic bold: choose a family that ships the weights you need.
- Avoid `text-align: justify` for Arabic body text on the web: browsers stretch spaces, not kashida, which leaves rivers.
- Pick typefaces for the client's character, not by habit. Ideas (all on Google Fonts, self-host via Fontsource):
  - Modern, clean: IBM Plex Sans Arabic, Readex Pro, Noto Sans Arabic
  - Friendly, approachable: Tajawal, Almarai
  - Strong headings: Cairo, Reem Kufi, Lalezar (display only)
  - Heritage, luxury, editorial: Amiri, Noto Naskh Arabic, Aref Ruqaa (display only)
- With ui-ux-pro-max installed, search its font data: `python3 "$UUPM" "arabic" --domain google-fonts` (and add the mood, e.g. `"arabic elegant serif"`).
- Pair with a Latin face of similar personality for English names, numbers and the English version; check both sit well on the same baseline and size. A family designed with both scripts (e.g. IBM Plex Sans Arabic + IBM Plex Sans, Noto Sans Arabic + Noto Sans) is the safest way to make the two language versions feel like one brand.
- **Look at the digits of every typeface you choose** before committing: some show a slashed zero (Ø) that reads as technical on a marketing site, and the Arabic-Indic zero (٠) is a small dot (see section 5). Render "10:00" and the phone number in each font.
- Headlines: break lines by meaning, not just with `text-wrap: balance`. Balancing can leave a short word such as «في» or «من» stranded at the end of a line; put an explicit break after the comma or phrase instead.
- Persian or Urdu content needs fonts that cover their extra letters; check glyph coverage.

## 3. Layout and mirroring

- `<html lang="ar" dir="rtl">`. Use logical Tailwind utilities (`ms-`/`me-`, `ps-`/`pe-`, `start-`/`end-`, `text-start`, `rounded-s-`/`rounded-e-`) so the same components work in both directions; use `rtl:`/`ltr:` variants only for exceptions.
- **Mirror:** navigation order, arrows and chevrons (`rtl:-scale-x-100`), progress direction, carousels and sliders (next = toward the left), entrance motion (from the start side), timeline and step order.
- **Don't mirror:** logos, photos (especially ones containing text), media play/pause icons, clocks, phone/checkmark icons, maps, charts' numeric axes.
- When using ui-ux-pro-max, add `--rtl` to style/product searches and respect the returned `rtl_level` (`full` / `partial` / `caveats`). A style that encodes left-to-right reading is wrong for an Arabic site however good it looks.
- Test with real Arabic text, not Lorem ipsum: Arabic line lengths and word shapes differ, and layouts that fit Latin placeholder text often break.

## 4. Mixed-direction content (bidi)

- Phone numbers, emails, URLs, prices with Latin currency codes and English brand names inside Arabic sentences can render in the wrong order. Wrap them: `<bdi>` for unknown direction, `<span dir="ltr">` for numbers/phones/emails.
- Punctuation at the edge of a mixed run (a trailing «.» or «)») jumps sides when the run isn't isolated: isolate it.
- Use Arabic punctuation in Arabic text: «،» «؛» «؟» and «» quotes.

## 5. Numbers, dates, currency, phones

- **Digits:** choose Western (0123) or Arabic-Indic (٠١٢٣) once per site and stay consistent. Western digits are the safe default and universal in the Maghreb; Arabic-Indic are common in Egypt and parts of the Gulf. Set the numbering system explicitly when formatting: `new Intl.NumberFormat('ar-EG-u-nu-latn')` or `'ar-EG-u-nu-arab'`.
- **Phone numbers are the exception:** the Arabic-Indic zero (٠) is a small dot, so numbers like 0100 000… become hard to read. Showing phone numbers in Western digits on an otherwise Arabic-Indic site is normal in Egypt and the Gulf; record that choice in AGENTS.md.
- **Currency:** show the local currency consistently (ج.م / EGP, ر.س / SAR, د.إ / AED, د.ك / KWD, ر.ق / QAR, د.أ / JOD, د.م. / MAD...), placed the way locals read it, e.g. «١٥٠ ج.م» or «150 ر.س».
- **Dates:** Gregorian by default; add Hijri only if the client wants it: `Intl.DateTimeFormat('ar-SA-u-ca-islamic', {dateStyle:'long'})`.
- **Phones:** display in the familiar local format, link in international format: `tel:+966...`, `https://wa.me/966...`. Common codes: Egypt +20, Saudi Arabia +966, UAE +971, Kuwait +965, Qatar +974, Bahrain +973, Oman +968, Jordan +962, Lebanon +961, Iraq +964, Morocco +212, Algeria +213, Tunisia +216.

## 6. Market norms by region

- **WhatsApp is often the main CTA** in Egypt and the Gulf; customers expect a WhatsApp button more than a contact form. Pre-fill a polite greeting in the `?text=` parameter.
- **Opening hours:** weekends differ by country and sector (e.g. Friday–Saturday in Saudi Arabia and Egypt; many UAE businesses follow Saturday–Sunday). Many businesses close for Friday prayer or open later on Friday. Use the client's real hours; never assume.
- **Ramadan:** hours change and offers (iftar/suhoor menus, evening hours) matter. Build a simple, editable seasonal banner or hours block the client can switch on.
- **Trust signals** that matter locally: real photos of the place and team, Google Maps reviews, years in the neighbourhood, licences (e.g. medical or legal registration numbers if the client provides them), delivery-app links (Talabat, HungerStation, Jahez, Careem, Noon...) where relevant.
- Prices: show them when the client is willing; it builds trust and reduces "how much?" messages.

## 7. Imagery

- Prefer the client's real photos. When illustrations or stock are unavoidable, choose local settings and people who look like the actual customers, respecting the client's standards of modesty.
- Don't mirror photos to "fit" RTL if they contain text, logos or recognisable landmarks.
- Regional architecture and craft are a strong, non-generic source of identity when there are no photos yet: Najdi stepped crenellations and arches (Riyadh), mashrabiya lattice (Hejaz, Cairo), Levantine arched windows, zellige patterns (Maghreb). Use one motif sparingly, in its real orientation (crenellations rise from the roofline).
- Icons from a consistent set; check any icon with a direction (arrows, send, reply) mirrors correctly.

## 8. SEO and bilingual structure

- Separate URLs per language (`/` Arabic, `/en/` English, or the reverse), each with its own `<html lang dir>`, `<title>` and description, plus `hreflang` links (`ar`, `en`, `x-default`; region-specific like `ar-EG` only if targeting that market). Don't build a JS-only language toggle: search engines see only one language.
- **Implementation pattern that keeps the two languages in step:** one content file holding every string for both languages (`src/i18n/content.ts` with `ar` and `en` objects), one page component that takes `lang` and reads from it, and thin page files (`src/pages/index.astro`, `src/pages/en/index.astro`) that only render it. Astro config: `i18n: { defaultLocale: 'ar', locales: ['ar','en'], routing: { prefixDefaultLocale: false } }`.
- **Use identical language codes everywhere:** the `hreflang` links in `<head>`, the sitemap (`sitemap({ i18n: { defaultLocale: 'ar', locales: { ar: 'ar', en: 'en' } } })`) and `og:locale`. Mixing `ar` in the head with `ar-SA` in the sitemap sends search engines conflicting signals.
- **Language switcher:** a visible link (also on mobile) to the *equivalent* page, labelled in the target language and marked up as `<a href="/en/" hreflang="en" lang="en">English</a>` / `<a href="/" hreflang="ar" lang="ar">العربية</a>`. Never a flag: flags are countries, not languages.
- Titles around 60 characters and descriptions around 150 in **each** language; English versions tend to run long, so check both.
- One Open Graph image per language, with the layout mirrored for Arabic; set `og:locale` and `og:locale:alternate`.
- A bilingual 404 page (both languages on one page, `noindex`), since the visitor's language is unknown.
- Prefer short Latin or transliterated slugs (`/menu`, `/khadamat`) over Arabic slugs, which become long percent-encoded strings when shared, unless the client prefers Arabic URLs.
- Write the Arabic title and description natively, with the words people actually search (e.g. «مطعم مشويات في المعادي» rather than a slogan).
- The business name, address and phone must match the Google Business Profile exactly, in Arabic as it appears there.

## 9. Forms

- Name and message fields: `dir="auto"` so both Arabic and Latin input align correctly.
- Phone and email fields: `dir="ltr"` with `inputmode="tel"` / `type="email"`, placeholder in local format.
- Error messages and labels in the site's language, written naturally.
