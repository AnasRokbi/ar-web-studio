# Changelog

## 0.4.2 (2026-12-31)

- The plugin moved to `plugins/ar-web-studio/` with its own short README and LICENSE, so the README pictures stay outside it (Anthropic's directory accepts no images in a new plugin other than its icon). The Claude Code install commands are unchanged.
- The skill text no longer names image files; share-image steps use placeholders.

## 0.4.1 (2026-12-31)

- Pinned every package in the setup commands (create-astro, Tailwind, sitemap, motion, Fontsource) for reproducible builds; Tailwind and the sitemap are now wired by hand instead of `astro add`.
- Use the project's own `npm run` scripts instead of `npx`.
- ui-ux-pro-max is located from its own skill instructions instead of searching agent config folders (which also hold login files).
- Added a plugin icon for the directory listing.
- The social preview source HTML moved from the repository to the v0.4.1 release assets.
- Manual install instructions now point to the official Claude Code and Codex skills docs instead of showing download commands.
- The Open Graph screenshot command uses a path placeholder instead of an environment variable.
- Deployment goes through the host's dashboard; the skill no longer runs command-line deploy tools that sign in with the user's saved accounts.

## 0.4.0 (2026-12-31)

- **Works in OpenAI Codex as well as Claude Code.** Same Agent Skills folder; install paths for both documented (`~/.claude/skills`, `~/.agents/skills`, older `~/.codex/skills`).
- Project memory moved to `AGENTS.md` (read by Codex and most agents) with a one-line `CLAUDE.md` that imports it; `references/claude-md-template.md` renamed to `project-memory-template.md`.
- Browser review no longer assumes a built-in browser: falls back to headless Chromium screenshots.
- ui-ux-pro-max lookup searches Claude Code and Codex skill folders.
- Added `agents/openai.yaml` with Codex display metadata.

## 0.3.0 (2026-12-31)

Lessons from two end-to-end test builds (an Arabic restaurant site and a bilingual Arabic/English dental clinic site), written back into the skill.

- **Bilingual sites:** one content file for both languages, one page component, thin page files; Astro i18n config; identical `hreflang` codes in the head and the sitemap; language switcher spec (no flags); per-language title/description length checks; per-language Open Graph images; bilingual `noindex` 404 page; new bilingual section in the QA checklist.
- **Typography:** check the digits of every chosen typeface (slashed zero Ø, Arabic-Indic zero ٠); prefer families designed for both scripts; break headlines by meaning instead of relying on `text-wrap: balance`.
- **Digits:** phone numbers may use Western digits on an Arabic-Indic site, because ٠ reads as a dot.
- **Motion:** start the single motion moment with `inView` (on phones the hero visual is often below the fold); use `motion/mini` (~9 KB instead of ~80 KB); safe hide-then-reveal pattern; `transform-box` for SVG.
- **Setup:** run `npm install` after `create astro` (its install step can fail silently); read Astro's generated `AGENTS.md`; Node 22+ for current templates; `astro preview` runs in the background.
- **Open Graph image:** HTML page plus headless Chromium, following banner-design's approach.
- **ui-ux-pro-max:** `--rtl` cannot be combined with `--design-system`; expect to override Latin-only fonts and generic palettes; search section patterns with pattern words.
- **Identity:** regional architecture and craft (Najdi crenellations and arches, mashrabiya, zellige) as a source of identity when there are no photos.

## 0.2.0

- Repositioned as an Arabic-first website studio.
- Conductor model: combines installed design skills (ui-ux-pro-max, frontend-design, brand, banner-design) without copying them, with a fixed conflict order.
- New `references/arabic-web.md`: copy register, typography, mirroring, bidi, numbers and currency, regional norms, imagery, bilingual SEO, forms.
- Intake asks for country, copy register (MSA or dialect), digit style, Friday and Ramadan hours.

## 0.1.0

- First version: intake → setup → design direction → build → review → QA and handover for client marketing sites with Astro + Tailwind.
