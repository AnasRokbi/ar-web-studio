# ar-web-studio

An Arabic-first website studio for Claude Code and OpenAI Codex, by [naja7labs](https://naja7labs.com).

Ask for a website for a client's business, in Arabic or English, and this skill runs the whole job:

1. **Intake:** asks for the business facts in one message, with a ready-to-forward client questionnaire. It never invents reviews, prices, qualifications or statistics.
2. **Setup:** one folder per client, with an `AGENTS.md` project memory that Claude Code and Codex both read.
3. **Design direction:** combines the design skills you have installed (such as ui-ux-pro-max, frontend-design, brand and banner-design) without copying them, and waits for your approval.
4. **Build:** a fast Astro + Tailwind static site with native Arabic copy, true right-to-left layout, bidi-safe phone numbers and prices, and local SEO.
5. **Review:** checks the site on mobile and desktop widths in every language and fixes what it finds.
6. **Handover:** a clean build, an honest QA checklist, a share image per language, and a handover note for the client.

Bilingual Arabic/English sites get separate URLs, matching `hreflang` tags, a real language switcher, and per-language titles and descriptions.

Start it by asking, for example, «عميل يريد موقعاً لمطعمه الشامي في مدينة نصر، والهدف الطلب على واتساب» or "Build a bilingual Arabic/English site for a law firm in Dubai".

Requirements: a terminal, Node.js 22 or newer, and Python 3 if you use ui-ux-pro-max.

Source, full documentation in Arabic and English, and changelog: [github.com/AnasRokbi/ar-web-studio](https://github.com/AnasRokbi/ar-web-studio)

License: MIT. The naja7labs name and logo are not covered by the license.
