<p align="center">
  <a href="https://naja7labs.com"><img src="docs/images/naja7labs-logo.png" width="88" alt="naja7labs logo"></a>
</p>

# ar-web-studio

**An Arabic-first website studio for Claude Code and OpenAI Codex, by [naja7labs](https://naja7labs.com).** · [اقرأ بالعربية](README.ar.md)

Tell your coding agent *"build a website for a dental clinic in Riyadh"* or «عميل يريد موقعاً لمطعمه في القاهرة», and this skill runs the whole job: it interviews you for the business facts, combines the design skills you already have installed, builds a fast Astro + Tailwind site, reviews it in a browser on mobile and desktop, and hands over with a QA checklist.

Most website skills treat Arabic as an afterthought: an English layout flipped with `dir="rtl"` and machine-translated copy. This one starts from Arabic.

<p align="center">
  <img src="docs/images/demo-restaurant-ar.png" width="49%" alt="Demo: Arabic restaurant site share image">
  <img src="docs/images/demo-clinic-en.png" width="49%" alt="Demo: bilingual dental clinic share image">
</p>
<p align="center"><sub>Share images from two test builds (fictional businesses): an Arabic restaurant site and a bilingual Arabic/English clinic site.</sub></p>

## What it does

| Phase | What happens |
|---|---|
| 1. Intake | Asks for the specific facts in one message, and gives you a ready-to-forward WhatsApp questionnaire for your client. Never invents reviews, prices, qualifications or statistics; missing content becomes clearly marked placeholders. |
| 2. Setup | One folder per client, with an `AGENTS.md` (plus a one-line `CLAUDE.md` importing it) that becomes the project's memory for future edits in either tool. |
| 3. Design direction | Combines your installed design skills, checks their suggestions against Arabic rules and the brief, explains what it kept and overrode, and **waits for your approval**. |
| 4. Build | Astro + Tailwind static site, real content first, one-tap WhatsApp/call/booking on mobile, one restrained motion moment, local SEO. |
| 5. Review | Opens the site in a browser at 375px and 1280px in every language, critiques it and fixes what it finds. |
| 6. Handover | A clean `npm run build`, the QA checklist reported honestly (passed / failed / not checked), an Open Graph image per language, and `HANDOVER.md` for the client. |

## Why "Arabic-first"

- Native Arabic copy (simplified MSA or dialect, chosen at intake), not translation.
- Arabic typography rules: larger body size, generous line height, no letter-spacing, no fake italics, no justified text.
- True RTL: logical CSS properties, correct mirroring (arrows, carousels, motion), and what must *not* mirror (logos, photos, maps).
- Bidi-safe phone numbers, prices and English names inside Arabic sentences.
- Digits and currency per country, including the hard-to-read Arabic-Indic zero (٠) in phone numbers.
- Regional norms: WhatsApp as the main call to action, Friday and Ramadan hours, weekends by country, delivery apps, local trust signals.
- Bilingual sites done properly: separate URLs, matching `hreflang` in head and sitemap, a real language switcher, and per-language titles, descriptions and share images.

## Works with your design skills

ar-web-studio is a conductor. It uses these skills **if you have them installed**, never copies them, and resolves conflicts in a fixed order: client facts → Arabic correctness → accessibility and performance → aesthetics. Without them it still works, using built-in fallbacks.

| Skill | Role |
|---|---|
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Design system, Arabic font search, RTL style check, section patterns |
| frontend-design (Anthropic) | Art direction and critique, avoiding AI-template looks |
| brand (ClaudeKit) | Identity and palette when the client has none |
| banner-design (ClaudeKit) | Open Graph and social images |
| anything else you install | Used at the matching phase (SEO, copywriting, accessibility...) |

## Install

It is one [Agent Skills](https://developers.openai.com/codex/skills) folder (`SKILL.md` + references), so the same files work in both tools.

### Claude Code

**As a plugin**
```
/plugin marketplace add AnasRokbi/ar-web-studio
/plugin install ar-web-studio@ar-web-studio
```

**As a personal skill:** download this repository (the green **Code** button, then **Download ZIP**), unzip it, and copy the `plugins/ar-web-studio/skills/ar-web-studio` folder into your personal skills folder `~/.claude/skills/`. See [Claude Code skills](https://code.claude.com/docs/en/skills) for details.

### OpenAI Codex

Download the repository the same way and copy the `plugins/ar-web-studio/skills/ar-web-studio` folder into `~/.agents/skills/` (older Codex versions use `~/.codex/skills/`). See [Codex skills](https://developers.openai.com/codex/skills) for details.

In Codex, start it explicitly with `$ar-web-studio` (recent Codex versions match skills by name rather than description, so mentioning it is the reliable way):
```
$ar-web-studio أريد موقعاً لعيادة أسنان في الرياض بالعربية والإنجليزية
```

### claude.ai

Download `ar-web-studio.skill` from the [Releases](https://github.com/AnasRokbi/ar-web-studio/releases) page and upload it where you manage your skills.

## Requirements

- Claude Code or OpenAI Codex (the build and review phases need a terminal; a browser tool is used if available, otherwise headless Chromium screenshots)
- Node.js 22+ for current Astro templates
- Python 3 if you use ui-ux-pro-max
- Optional: Chromium or Chrome for rendering share images

## Example prompts

```
عميل يريد موقعاً لمطعمه الشامي في مدينة نصر، والهدف الطلب على واتساب
أريد صفحة هبوط لصالون نسائي في جدة بالعربية والإنجليزية
Build a bilingual Arabic/English site for a law firm in Dubai
```

## Repository layout

```
.claude-plugin/marketplace.json    lets Claude Code install the plugin from this repo
plugins/ar-web-studio/             the plugin itself (what Claude Code and the directory load)
  .claude-plugin/plugin.json       manifest and listing icon
  README.md, LICENSE
  skills/ar-web-studio/
    SKILL.md                       the six-phase workflow and how skills are combined
    references/
      intake.md                    questions + client questionnaire (Arabic & English)
      arabic-web.md                Arabic copy, typography, RTL, bidi, digits, regions, bilingual SEO
      build-standards.md           Astro setup, sections by business type, motion, SEO, share image, hosting
      qa-checklist.md              delivery checklist, including bilingual checks
      project-memory-template.md   AGENTS.md template (shared by Codex and Claude Code)
    agents/openai.yaml             Codex display metadata (ignored by Claude Code)
docs/images/                       pictures for this README (not part of the plugin)
```

## Status

Version 0.4.2. Tested end to end on two fictional builds (an Arabic restaurant site and a bilingual dental clinic site), and every issue those tests found was written back into the skill. Feedback from real client projects is the next step. See [CHANGELOG.md](CHANGELOG.md).

## Contributing

Issues and pull requests are welcome, especially from people who build sites for Gulf, Levantine and Maghrebi markets: regional norms, dialect copy, fonts and local trust signals are where this skill improves most.

## About naja7labs

<a href="https://naja7labs.com"><img src="docs/images/naja7labs-logo.png" width="56" align="left" alt="naja7labs"></a>

ar-web-studio is designed and maintained by **[naja7labs](https://naja7labs.com)**. naja7labs builds fast, secure websites, platforms and AI products with native Arabic and English support: websites, fixes for speed and security, e-commerce, AI and automation, systems and integrations, and mobile apps, with a price and delivery date upfront.

Have an idea? Let's talk: [naja7labs.com](https://naja7labs.com)
<br clear="left">

## License

[MIT](LICENSE) © naja7labs. The naja7labs name and logo are trademarks of naja7labs and are not covered by the MIT license.
