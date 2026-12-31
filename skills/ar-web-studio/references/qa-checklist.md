# QA checklist before handover

Report each item as ✅ passed, ❌ failed (with what's wrong), or ⏳ not checked yet (with why, e.g. "needs the deployed URL").

## Content
- [ ] No placeholder text or images left (search for `TODO`, `Lorem`, `example.com`, `placeholder`)
- [ ] Every fact on the page came from the client: no invented reviews, numbers or awards
- [ ] Phone, WhatsApp, address, hours and prices match the brief (and the Google Business Profile)
- [ ] Spelling checked in every language of the site

## Goal and contact
- [ ] Main action button visible without scrolling, and sticky on mobile
- [ ] `tel:` and WhatsApp links open correctly with the right number
- [ ] Booking/order link or form works end to end
- [ ] Map points to the right location

## Mobile and layout
- [ ] No horizontal scrolling at 375px
- [ ] Text readable without zoom; tap targets at least 44×44px
- [ ] RTL: alignment, icons, carousels and motion mirrored correctly; phone numbers and prices render in the right order (Arabic sites)
- [ ] Arabic copy reads natively (no translation tells), one register throughout, consistent digits
- [ ] Looks right at 1280px and on a large screen

## Speed
- [ ] `npm run build` succeeds with no errors or warnings
- [ ] Images served as AVIF/WebP at appropriate sizes; hero not lazy-loaded
- [ ] PageSpeed Insights (mobile) ≥ 90 on the deployed URL

## SEO
- [ ] Unique title and description on each page; exactly one `<h1>`
- [ ] JSON-LD validates in Google's Rich Results Test
- [ ] Open Graph image shows when the link is shared (check with a link preview)
- [ ] sitemap.xml and robots.txt present; `site` set to the real domain

## Bilingual sites
- [ ] Every page exists in both languages with the same sections and facts
- [ ] Each page has the right `<html lang dir>`, its own title and description, and a canonical to itself
- [ ] `hreflang` (including `x-default`) in the head matches the sitemap's codes exactly
- [ ] Language switcher visible on mobile and links to the equivalent page
- [ ] Share image and `og:locale` per language

## Accessibility
- [ ] Colour contrast meets WCAG AA for text
- [ ] All meaningful images have alt text
- [ ] Everything reachable and visible with keyboard focus
- [ ] Motion respects `prefers-reduced-motion`

## Handover
- [ ] All links work; a 404 page exists
- [ ] Live on the client's domain with HTTPS
- [ ] `HANDOVER.md` written for the client; `AGENTS.md` updated with final decisions
