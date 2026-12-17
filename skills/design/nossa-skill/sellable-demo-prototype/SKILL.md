# Sellable Demo Prototype

## Match the reference the user wants to sell

- Study the reference the user supplied, such as a reel or a site, and name the visual level and the concrete elements that create it before building.

- Build something demonstrative the user can open and show, with the business type, products, prices and actions working in the page, rather than describing the idea in the abstract.

- Use product imagery that looks real, such as photography or photo textured scans, when the user asks for real looking products, and never substitute cartoon style models and call them realistic.

## Prove it opens where it will be shown

- Test the prototype in the environment where the user will open it, and remember that camera and AR views can fail inside an in app browser while working in the phone browser.

- Ask before creating a public link when the demo needs one to open outside the app, explain who can open it, and update that same link when the prototype changes.

- Render and look at every product and screen before delivery, checking color, texture, lighting and framing in the rendered result rather than only confirming the asset files exist.

- Check the phone layout end to end, including tap targets, loading states and the main action for each product or section.

## Deliver ready to test

- Deliver the link or page with short instructions for opening it in the right browser and what to tap first.

- Say plainly what you verified yourself and what only the user's phone can confirm, such as camera permission and AR placement on a real table.

- When the user sends screenshots showing a defect, work from what the screenshots show and fix the cause, such as lost texture or missing lighting, before claiming the new version is corrected.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build one polished example business first to prove the visual level, then reuse its structure for other shop types once the user approves the level.

- Keep a parked idea, such as an AR catalog, as a named feature inside the current focus when the user parks it, instead of dropping it or letting it displace the focus.

## Anti-AI-look design standard (added 2026-12-16, user request)

Downloaded reference skills live in `~/workspace/design-skills/` (anthropics/skills frontend-design, Apache-2.0; Leonxlnx/taste-skill, MIT; pbakaus/impeccable, Apache-2.0; emilkowalski/skills, MIT). Read the relevant SKILL.md before building a client site; do not install or run their scripts blindly.

- Ground every choice in the client's real world: their colors, photos, trade vocabulary, prices and way of serving. A barbershop that works by arrival order gets a queue flow, not fake appointment slots.
- Refuse generated defaults: cream+serif+terracotta, near-black+acid accent, identical rounded SaaS cards with the same shadow, tracked-out ALL-CAPS eyebrow over every heading, middle-dot meta strings, arrow appended to every button, purple gradients, generic stock hero. If a trait appears, it must be a deliberate choice for this client.
- Spend boldness in one memorable element and keep the rest disciplined. For photo-led local businesses the memorable element is motion with real photos: a scroll-driven 3D photo roll/globe the finger turns (drag sideways too), price revealed after the roll, then a second roll. Motion answers the user's action; avoid scattered fade-up on every section.
- Typography carries personality: deliberate display face, clear scale, no single italic accent word cliché, no unnecessary labels.
- Copy in the client's plain language, active voice, button says exactly what happens. No filler, no invented testimonials, no fake data presented as real; example data is marked as example.
- Critique with screenshots (mobile 390px and desktop) before delivery; remove one decorative element that does not serve the brief.

## Hosting client sites (checked 2026-12-16)

- Default free host: Cloudflare Pages. Free plan, commercial use allowed, unlimited static bandwidth/requests, 500 builds/month, 100 projects, custom domains with SSL. The user already uses Cloudflare ("Codefire" in voice transcription).
- Avoid Vercel Hobby and GitHub Pages for client/commercial sites: their free tiers restrict commercial use.
- Static site on Cloudflare Pages; owner panel (edit photos/prices) needs a backend: Cloudflare Workers/D1/R2 free tiers or the user's PHP hosting. Domain is the client's annual cost, stated in the plan.

## Downloaded design skill library (2026-12-16, user asked to research, download and learn)

In `~/workspace/design-skills/`, all open source, read the relevant SKILL.md before a client build:
- `anthropics-skills/skills/frontend-design` (Apache-2.0): distinctive identity, refuse generated defaults, plan tokens, critique with screenshots.
- `Leonxlnx-taste-skill/skills/taste-skill` (MIT): art direction for landing pages, anti-slop dials.
- `pbakaus-impeccable` (Apache-2.0): audit/polish/critique commands and AI-design detectors, finish gate before delivery.
- `emilkowalski-skills/skills/emil-design-eng` + animation skills (MIT): motion polish, easing, gestures, performance.
- `greensock-gsap-skills/skills/gsap-scrolltrigger` (MIT): official GSAP ScrollTrigger, pin + scrub + snap for scroll-driven animation.
- `nextlevelbuilder-ui-ux-pro-max-skill` (MIT): design system, palettes, typography by product type.
- `Nutlope-hallmark/skills/hallmark` (MIT): themes and slop-test gates.
- `vercel-labs-agent-skills/skills/web-design-guidelines`: web quality review checklist.
- `VoltAgent-awesome-design-md` (MIT): DESIGN.md brand-rule files as reference.

## Slot-machine photo drum (user's signature idea, 2026-12-16)

The user rejected a vertical-axis photo globe. His roll is a slot machine lying down: drum on a HORIZONTAL axis, photos pass bottom-to-top following the finger scrolling the page up. Section pins while scrolling; each scroll segment rotates the drum one photo (previous curls out over the top, next enters curled from below, real 3D perspective/shadow); after the LAST photo the section unpins and the page continues. Scrolling back reverses. Implement with GSAP ScrollTrigger pin + scrub + snap, transform only, reduced-motion fallback to a plain gallery. Use the client's real photos with their authorization, served as local files, never expiring hotlinks. Test prices the client has not given stay R$ 0,00, never invented.
