# Build standards

## Contents
1. Project setup commands
2. Typical sections by business type
3. Arabic / RTL
4. Images
5. Motion
6. Contact actions (call, WhatsApp, map)
7. Local SEO
8. Performance budget
9. Open Graph image
10. Deployment

## 1. Project setup commands

Run inside the client folder. Everything installs locally into `node_modules`. Versions are pinned so every build is reproducible; they were current on 2026-12-31. Use newer versions only after checking their release notes, and keep the Tailwind packages on the same version.

```bash
npm create astro@5.3.3 site -- --template minimal --install --no-git --skip-houston --yes
cd site
npm install            # run it anyway: the installer's own install step can fail silently
npm install --save-exact tailwindcss@4.3.5 @tailwindcss/vite@4.3.5 @astrojs/sitemap@3.7.8 motion@15.0.4
# fonts via Fontsource; check the exact package name and version on fontsource.org, e.g.
npm install --save-exact @fontsource/ibm-plex-sans-arabic@6.0.1
```

Then wire Tailwind and the sitemap by hand (this is what `astro add` would write):

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';
import tailwindcss from '@tailwindcss/vite';
import sitemap from '@astrojs/sitemap';

export default defineConfig({
  site: 'https://<final-domain>', // the client's final domain
  vite: { plugins: [tailwindcss()] },
  integrations: [sitemap()],
});
```

Create `src/styles/global.css` starting with `@import "tailwindcss";` and import it in the base layout.

Read the generated `AGENTS.md` (Astro writes one with version-specific instructions). Use the project's own scripts, which run the locally installed Astro: `npm run dev`, `npm run build`, and `npm run preview` to preview the built site (it runs in the background in recent Astro versions; stop it with `npm run astro -- preview stop`).

In `astro.config.mjs` set `site: "https://<final-domain>"` (the sitemap and canonical URLs need it; use a placeholder until the domain is known and note it in AGENTS.md).

Suggested structure:
```
site/src/
  layouts/Base.astro        # <html lang dir>, meta, OG, JSON-LD, fonts
  components/               # Hero, Services, Gallery, Reviews, Hours, Map, StickyCTA, Footer
  pages/index.astro
  assets/                   # optimized images (copied from ../assets)
  data/business.ts          # name, phone, hours, links: one source of truth
```
Keep business facts in `data/business.ts` so a phone number or hours change is a one-line edit.

## 2. Typical sections by business type

Start from these and cut anything without real content behind it.

| Type | Sections (in order) |
|---|---|
| Restaurant / café | Hero (signature dish or space) · Menu highlights + full menu · Atmosphere gallery · Reviews · Hours & location · Reserve/order CTA |
| Clinic / medical | Hero (reassurance + book) · Services · Doctors/team with qualifications · Why us (real facts) · Reviews · Insurance/prices if any · Location & hours · Booking |
| Salon / spa / gym | Hero · Services & prices · Results/gallery · Team · Offers · Reviews · Booking & location |
| Law / consulting / office | Hero (who you help + contact) · Practice areas · Approach · Team · Cases/qualifications (no confidential details) · FAQ · Contact |
| Shop / local store | Hero · Featured products/categories · Why buy here · Reviews · Delivery/visit info · WhatsApp order |
| Contractor / home services | Hero · Services · Before/after projects · Process · Service area · Reviews · Quote request |

## 3. Arabic / RTL

Everything Arabic (copy register, typography, mirroring, bidi, digits, currency, regional norms, bilingual SEO, forms) lives in `arabic-web.md`. Read it for any Arabic or bilingual site. The build-level minimum: `<html lang="ar" dir="rtl">`, logical Tailwind utilities (`ms-`/`me-`, `ps-`/`pe-`, `start-`/`end-`), separate URLs per language with `hreflang`, and phone numbers wrapped in `<span dir="ltr">`.

## 4. Images

- Import images from `src/assets` and render with `<Picture>` from `astro:assets` using `formats={['avif','webp']}` and sensible `widths`/`sizes`. This creates small modern formats at build time.
- The hero image: `loading="eager"` and `fetchpriority="high"`; everything below the fold lazy (the default).
- Always set meaningful `alt` text in the site's language; decorative images get `alt=""`.
- No stock photos of people pretending to be the client's team or customers.

## 5. Motion

One orchestrated moment beats effects everywhere (see frontend-design). Keep the JavaScript small: the full `motion` `animate` adds ~80 KB, while `animate` from `motion/mini` plus `inView` is under 10 KB. Use mini unless you need springs or independent `x`/`y` transforms (animate a `transform` string instead).

Start the moment when it is actually visible: on phones the hero visual often sits below the fold, so an animation that runs on page load is never seen. Example:

```astro
<script>
  import { animate } from "motion/mini";
  import { inView } from "motion";
  if (!matchMedia("(prefers-reduced-motion: reduce)").matches) {
    inView("[data-hero-visual]", () => {
      document.querySelectorAll("[data-hero-item]").forEach((el, i) =>
        animate(el,
          { opacity: [0, 1], transform: ["translateY(24px)", "translateY(0)"] },
          { delay: i * 0.08, duration: 0.6 }));
    }, { amount: 0.5 });
  }
</script>
```

If elements start hidden (`opacity: 0`) for the animation, hide them only after a small inline script confirms motion is allowed, and add a timed fallback that reveals them if the animation script never runs. Animated SVG children need `transform-box: fill-box; transform-origin: center` to rotate around themselves.

Keep hovers to colour/shadow/transform transitions in CSS. Avoid scroll-jacking, parallax on mobile, and autoplaying carousels.

## 6. Contact actions

- Call: `<a href="tel:+201234567890">`
- WhatsApp: `https://wa.me/201234567890?text=<url-encoded greeting>` (international format, no `+`, no spaces)
- Sticky mobile CTA: fixed bar at the bottom on small screens with the main action; make sure it doesn't cover the footer content (add bottom padding to the page).
- Map: a lazy-loaded Google Maps embed (`loading="lazy"`), or, lighter, a static image/link to the Maps URL. Below the fold only.
- Forms: a static site has no backend; use the client's chosen service (e.g. Formspree, Netlify Forms, Web3Forms) or prefer WhatsApp/phone. Ask before signing up for anything.

## 7. Local SEO

- Unique `<title>` (business + main service + city) and meta description per page; one `<h1>`.
- JSON-LD in the layout with the most specific schema.org type (`Restaurant`, `Dentist`, `BeautySalon`, `LegalService`, else `LocalBusiness`):

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Restaurant",
  "name": "...",
  "image": "https://<domain>/<share image>",
  "telephone": "+20...",
  "address": {"@type": "PostalAddress", "streetAddress": "...", "addressLocality": "...", "addressCountry": "EG"},
  "geo": {"@type": "GeoCoordinates", "latitude": 0, "longitude": 0},
  "openingHoursSpecification": [{"@type": "OpeningHoursSpecification", "dayOfWeek": ["Saturday","Sunday"], "opens": "12:00", "closes": "23:00"}],
  "url": "https://<domain>/",
  "sameAs": ["https://instagram.com/..."]
}
</script>
```
  Only include fields with real values; don't add `aggregateRating` unless the reviews are on the page and real.
- Open Graph + Twitter card tags with a 1200×630 image.
- `public/robots.txt` pointing to the sitemap; `@astrojs/sitemap` generates the sitemap.
- Advise the user that the client's Google Business Profile matters as much as the site; the site should link to it and match its name/address/phone exactly.

## 8. Performance budget

- Target PageSpeed (mobile) ≥ 90 after deploy; LCP < 2.5 s, CLS < 0.1.
- Ship little JavaScript: Astro islands only where needed; `motion` only on pages that use it.
- Self-host fonts (Fontsource), at most 2 families and the weights actually used; `font-display: swap`.
- Set width/height (or aspect-ratio) on images and embeds to avoid layout shift.

## 9. Open Graph image

Build the 1200×630 image as an HTML page (banner-design's approach), reusing the site's fonts from `node_modules/@fontsource*` via `file://` URLs and the hero visual, then capture it with a headless browser if one is installed:

```bash
chromium --headless=new --hide-scrollbars --allow-file-access-from-files --window-size=1200,630 --virtual-time-budget=3000 --screenshot=<output file> file:///<absolute-path-to>/og.html
```
Replace the placeholders with the output file name and the full path of `og.html` in the project.
Look at the result before using it (orphaned words, cut-off text), then copy it into `public/` and point the `og:image` meta tag at it. Keep the source HTML outside `public/` so it isn't published.

## 10. Deployment

Only deploy when the user asks: it publishes the client's site.

| Host | Free tier and commercial use | How |
|---|---|---|
| Cloudflare Pages | Free tier usable for commercial sites | Connect the Git repo in the Cloudflare dashboard (build `npm run build`, output `dist`) |
| Netlify | Free tier allows commercial sites, with monthly limits | Connect the repo in the Netlify dashboard |
| Vercel | Hobby (free) plan is for personal, non-commercial use; client work needs Pro | Connect the repo |

Deploy by connecting the Git repository in the host's dashboard, which the user signs in to themselves. Don't run a host's command-line deploy tool: it signs in with the account saved on the user's machine. If the user wants command-line deploys, let them set it up and run it.

Check current terms on the host's pricing page before recommending; they change. Then point the client's domain via the host's DNS instructions and confirm HTTPS works.
