---
name: ar-web-studio
description: "Arabic-first website studio: plans, designs and builds a complete, premium marketing website for a client's business (restaurant, café, clinic, salon, law firm, real estate, shop, contractor or any local business), with Arabic done properly (native Arabic copy, Arabic typography, true RTL mirroring, bidi-safe numbers, Gulf/Egypt/Levant/Maghreb market norms) and equally strong English or bilingual sites. Use it whenever the user wants a website or landing page for a client or their own business, even without naming this skill: «موقع لعميل»، «صفحة هبوط لعيادة»، «موقع عربي احترافي»، \"build a site for a café in Dubai\", \"a $10k-looking site\". It interviews for the business facts first, then combines whatever design skills are installed (ui-ux-pro-max, frontend-design, brand, banner-design and similar) without copying them, builds with Astro + Tailwind, and runs SEO, speed and mobile QA before handover. Not for web apps with logins or databases."
license: MIT
metadata:
  author: naja7labs
  homepage: https://naja7labs.com
  version: "0.4.2"
---

# ar-web-studio: an Arabic-first website studio

Build a marketing website that a small business would happily pay a premium for. What makes such a site worth the money is rarely the tooling (everyone has the same component libraries); it is **real content, one clear goal, a distinctive look grounded in the business, and fast, flawless behaviour on a phone**. For Arabic sites add a fifth: **it must read as native Arabic**, not as an English design flipped right-to-left. Every phase below serves one of these.

Talk to the user in their language. The site's language comes from the intake, not from the conversation. Whenever the site is Arabic or bilingual, read `references/arabic-web.md` before designing; it covers copy, typography, mirroring, bidi, numbers, regional norms and bilingual SEO.

## How this skill works with other skills

This skill is the conductor: it decides what to ask, in what order, and what "done" means. Specialist skills supply depth. **Use them by invoking them or reading their instructions at the right phase; never copy their content into this skill or into the client's project.** That respects their authors' licences and means you always benefit from their latest versions.

Check your available-skills list at the start and assign roles:

| Role | Skills (if installed) | Used in |
|---|---|---|
| Design system: palette, fonts, style, landing patterns, stack advice | ui-ux-pro-max | Phase 3, Phase 4 |
| Art direction and critique: distinctiveness, avoiding AI-template tells | frontend-design; also taste/critique skills such as Taste Skill or Impeccable | Phase 3, Phase 5 |
| Identity and voice when the client has none | brand | Phase 3 |
| Imagery: Open Graph image, social banners, hero compositions | banner-design | Phase 3, Phase 6 |
| Anything else relevant (SEO audit, copywriting, accessibility, image generation) | whatever is installed | the matching phase |

**Combine them, don't just stack them.** A typical flow: ui-ux-pro-max proposes a design system → check it against the brief and `arabic-web.md` → let frontend-design challenge anything that looks like a generic AI default → build → run the critique skill on screenshots → fix.

**When skills disagree**, decide in this order, because each level protects something the next can't fix:
1. The client's facts and brief (it's their business)
2. Arabic/RTL correctness (a Latin-only font or a style that encodes left-to-right reading is wrong for an Arabic site however good it looks)
3. Accessibility and performance
4. Aesthetic guidance from the design skills
5. Generic recipes (e.g. "animate every section")

If none of these skills is installed, every phase still works with the fallbacks described below.

## Phase 1: Intake, getting the facts before designing

Designing before you know the business produces a generic site, and generic sites are what this skill exists to avoid.

1. Look for an existing brief first: an `AGENTS.md`, `CLAUDE.md` or `brief.md` in the project folder, files in `assets/`, or details the user already gave. Don't ask for what you already have.
2. Ask for the rest **in one compact message**, grouped and numbered, using `references/intake.md`. Mark the essentials (business name and type, city and country, the one goal and its contact link, site language, and for Arabic the register: simplified MSA or dialect). The user may be relaying questions to their client, so offer the ready-to-forward client questionnaire from that file.
3. If essentials are missing, ask once more. For nice-to-haves, proceed with clearly marked placeholders (`[TODO: real photo of the dining room]`) rather than blocking. Never invent facts about the business: no fake reviews, awards, prices, years in business or statistics. Invented claims can mislead the client's customers and embarrass the client.

## Phase 2: Project setup

1. Work in a dedicated folder per client, e.g. `~/projects/<client-slug>/`. If the session isn't already in one, propose the path and create it.
2. Put the client's files in `assets/` (logo, photos, menu, price list).
3. Write the brief into `AGENTS.md` in the project root using `references/project-memory-template.md`, and add a one-line `CLAUDE.md` containing `@AGENTS.md`, so Codex, Claude Code and other agents all read the same file. This is the project's memory: any future session that opens this folder (edits next month, a new page) will know the business, the goal and the design decisions without re-explaining.
4. Keep everything inside the project: no `sudo`, no global installs. Check `node -v`: current Astro templates require Node 22 or newer (see `engines` in the generated `package.json`). If Node is missing, tell the user how to install it rather than doing it with elevated rights.

## Phase 3: Design direction, approved before building

**With ui-ux-pro-max:** load that skill first; its instructions name its base directory, and its search script is `scripts/search.py` inside it. Use that exact path rather than searching the home folder (agent config folders also hold login files). Generate a design system from the business type, region and mood words. Don't put private client data (phone numbers, addresses) into queries.
```bash
UUPM="<ui-ux-pro-max base directory>/scripts/search.py"
python3 "$UUPM" "<business type> <region> <3 mood words>" --design-system -p "<Business name>"
python3 "$UUPM" "<business type> <mood>" --domain style --rtl   # RTL check: --rtl does not work with --design-system
python3 "$UUPM" "arabic <mood>" --domain google-fonts        # Arabic typefaces
python3 "$UUPM" "hero social-proof" --domain landing         # section patterns (use pattern words; business words like "restaurant" may return nothing)
python3 "$UUPM" "<concern>" --stack astro                    # implementation advice
```
Treat results as recommendations and check them against this client and `arabic-web.md`. Expect to override parts: the design-system typography is often Latin-only (reject it for Arabic sites and pick from the `google-fonts` search), and its style or palette can be generic for the business type (e.g. a children's-app style for a restaurant, or the cream + terracotta look frontend-design flags as an AI tell). Say what you kept and what you overrode, and why.

**With frontend-design (or another art-direction skill):** read it and apply its point of view: a hero built from the most characteristic thing in the client's world, deliberate typography, restrained motion, and none of the AI-template tells it lists.

**With brand:** when the client has no clear identity, derive a small palette from the logo and real photos, and a voice from how the owner talks about the business.

**Fallback (none installed):** one or two deliberate typefaces (for Arabic, from `arabic-web.md`), a palette of one base, one accent and neutrals taken from the logo and photos, and one signature visual idea tied to the business.

Then present to the user, briefly:
- the section list in order (see "Typical sections" in `references/build-standards.md`),
- the direction in one paragraph: palette (hex), fonts, mood, the hero idea, the single motion moment, and for Arabic the copy register and digit style,
- which skills shaped which decision (so the user learns what each one contributes),
- placeholders still waiting for real content.

**Wait for approval.** Changing direction after the build costs several times more than before it.

## Phase 4: Build

Follow `references/build-standards.md` for the stack, commands and details, and `references/arabic-web.md` for anything Arabic. The essentials:

- **Astro + Tailwind, static output.** Fast, SEO-friendly, free to host, no server to maintain. Add React only if a specific component truly needs it.
- **Component libraries such as 21st.dev are inspiration, not imports.** Most of their components are React + shadcn and LTR-only; re-create the idea in Astro + Tailwind with logical properties so it mirrors correctly.
- **Real content first**: the client's photos (optimized via `astro:assets`), their actual services, menu, prices and reviews, written natively in the site's language.
- **The goal is always one tap away** on mobile: a sticky call, WhatsApp or booking button.
- **Motion with restraint**: one orchestrated moment with the `motion` library, entering from the reading-start side; respect `prefers-reduced-motion`.
- **Local SEO**: unique title and description per page, specific `LocalBusiness` JSON-LD, sitemap, robots.txt, Open Graph tags, `hreflang` for bilingual sites.

## Phase 5: See it, critique it, fix it

Run the dev server and look at the site at **375px** and **1280px** widths, in each language. Use a browser tool if your environment has one; otherwise take screenshots with a headless browser and look at them, e.g. `chromium --headless=new --hide-scrollbars --window-size=375,812 --screenshot=<output file> http://127.0.0.1:4321/`. Check the hero, the sticky goal button, every link and form, the map, RTL mirroring and bidi (phone numbers, prices). If a critique skill is installed (frontend-design or similar), run its critique against your screenshots; otherwise critique against the brief yourself. Fix what you find before reporting; screenshots of your own review beat assurances. Stop the dev server when done so it doesn't keep using the machine.

## Phase 6: QA and handover

1. Run `npm run build` and fix every error and warning.
2. Go through `references/qa-checklist.md` and report each item as passed, failed or not checked (be honest: PageSpeed can only be measured once the site is deployed).
3. Create the Open Graph image (banner-design if available), with Arabic text set correctly if the site is Arabic.
4. Offer deployment options from `references/build-standards.md`. Deploying publishes the client's site, so do it only when the user asks.
5. Write a short `HANDOVER.md` for the client in the site's language: how to change text, photos, prices and seasonal hours (e.g. Ramadan), where the site is hosted, and what to send for future edits.
6. Update `AGENTS.md` with the final decisions (palette, fonts, sections, register, hosting, and which skills were used) so later sessions start informed.
