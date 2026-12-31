# Project memory template (AGENTS.md)

Copy into the project root as `AGENTS.md` and fill in from the intake. Codex and many other coding agents read `AGENTS.md` automatically; for Claude Code, also create a `CLAUDE.md` whose only line is `@AGENTS.md` (an import), so every agent reads the same file. Keep it short and factual; it is read at the start of every future session in this folder. Write it in the user's language.

```markdown
# <Business name>: website

## Business
- Type / city: 
- What sets it apart: 
- Proof (real facts only): 

## Goal
- Main action: <call | WhatsApp | book | order | form>
- Link / number: 

## Audience & language
- Customers: 
- Site language(s): <ar | en | ar+en (primary: )>, direction: <rtl | ltr>

## Content
- Files in assets/: <logo, photos, menu...>
- Still missing (placeholders in the site): 
- Hours / address / map link: 
- Social links: 

## Design decisions (fill in after approval)
- Palette: 
- Fonts: 
- Feel: 
- Hero idea: 
- Motion moment: 
- Sections, in order: 

## Tech
- Astro + Tailwind, static output; motion for animation
- Hosting: 
- Domain: 

## Rules for this project
- Never invent facts, reviews, prices or numbers about the business.
- Keep the main action one tap away on mobile.
- Install nothing outside this folder; no sudo.
```
