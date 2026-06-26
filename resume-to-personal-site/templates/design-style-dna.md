# Design Style DNA

Use these styles as abstract design systems, not templates to copy. Select one primary style and at most one secondary style.

## Design Autonomy Rule

Every website must be designed by the agent for the current resume. The style categories below are vocabulary, not presets. Do not start from a saved layout, a repeated black-glass Hero, a repeated left-text/right-visual split, or a fixed component order. Begin with the person's evidence: role, seniority, project type, audience, available images, and credibility constraints.

Before choosing any visual direction, write a run-specific Design Brief with a unique metaphor, composition model, typography direction, palette logic, image treatment, and motion motif. If two resumes would receive the same brief, the brief is too generic. Then use `visual-quality-rubric.md` to create four wireframe strategies and score candidates before user review.

Do not inherit the resume's document style. A resume's colors, margins, section bars, Word/PDF layout, and decorative patterns are not website direction. Infer a new visual direction from the person's role, industry, seniority, project materials, audience, and site goal.

For full websites, also read `../references/visual-benchmarks.md` and inspect relevant images in `../assets/visual-references/` when the site needs a higher visual bar.

## Aesthetic Vocabulary

Do not treat these as defaults. Use them only when the resume-specific Design Brief justifies them, and change the palette/composition/material system each run.

```txt
dark, cinematic, premium, editorial, glassmorphism, large typography,
clear hierarchy, warm cream, deep black, subtle noise, motion,
portfolio, personal brand, full-viewport rhythm
```


## Default Direction: Modern Swedish Minimal Grid

Use this when the user says `default`, `you decide`, gives no visual preference, or asks for a safe premium direction.

Characteristics:

- Scandinavian editorial grid with modular squares and measured whitespace
- Calm white, warm gray, graphite black, one restrained accent color
- Large precise typography, small metadata labels, clear contact/portfolio CTA
- Generated portrait, monogram, or identity symbol placed as a personal anchor
- Resume-specific work objects arranged in a refined grid, not random scenery
- Strong first-viewport personal signal: name, role, evidence, contact path

Avoid: dark SaaS hero, anonymous abstract art, stock office visuals, generic landscapes, unrelated 3D objects, decorative gradients without personal evidence.
## 1. Cinematic Hero

Best for designers, photographers, directors, visual artists, and creative professionals.

Characteristics:

- Full-viewport Hero with one dominant image/scene
- Dark background with image-led composition
- Huge display title and cinematic typography
- Warm cream text, low-saturation palette, subtle noise
- Strong first impression with scroll reveal

Avoid: generic stock backgrounds, cheap neon, excessive gradients, unreadable text overlays.

## 2. Liquid Glass Personal Site

Best for product managers, AI creators, indie builders, consultants, and personal brands.

Characteristics:

- Glassmorphic navigation and semi-transparent CTAs
- Deep background, delicate borders, blur, layered panels
- Clean hierarchy, refined spacing, cursor spotlight
- Structured case cards and strong collaboration/contact entry

Avoid: SaaS landing-page cliches, oversized feature cards, fake product-marketing claims.

## 3. Editorial Creator Site

Best for content creators, writers, bloggers, educators, and consultants.

Characteristics:

- Large editorial typography
- Selective serif italic accents
- Magazine-like sections with strong opinions
- Writing/content module as a primary section
- Generous whitespace and carefully framed visuals

Avoid: blog template sameness, text walls, inflated personal-brand slogans.

## 4. Developer Minimal

Best for front-end, full-stack, AI, open-source, and technical consultants.

Characteristics:

- Dark high-contrast typography
- Skill tags, project cards, timeline
- Subtle code-inspired details
- Refined terminal hints without green-blue neon
- Reads as a premium developer homepage, not a GitHub README

Avoid: matrix effects, fake terminal spam, overused cyan glow, dense resume grids.

## 5. 3D / Motion Creator Portfolio

Best for 3D designers, visual designers, UI/UX designers, motion designers, and creative engineers.

Characteristics:

- Huge titles, visual-first project flow
- Magnetic portrait or image interaction
- Marquee work strip, sticky project cards
- Large-radius project images, tactile motion

Avoid: motion that hides information, distorted faces, random 3D objects unrelated to the person.

## 6. Founder Profile

Best for founders, freelancers, project initiators, and independent consultants.

Characteristics:

- Strong personal narrative and mission
- Project/venture explanation
- Experience timeline and collaboration entry
- Pitch-deck clarity without looking like a corporate deck
- Premium but credible tone

Avoid: fake scale, invented metrics, startup buzzword overload.

## 7. Operational Editorial Portfolio

Best for marketing interns, operations candidates, campus activity organizers, HR/project assistants, student leaders, and early-career profiles where the resume is execution-heavy rather than visually portfolio-heavy.

Characteristics:

- High-end editorial story rather than student resume layout
- Full-viewport sections with strong title + one visual scene
- Warm cinematic or soft surreal image direction
- Clear capability panels for coordination, research, communication, execution
- Project modules use real event photos when available; otherwise approved concept visuals clearly labeled

Reference images: `prisma-director-portfolio.png`, `digital-archive-clouds.png`, `mainframe-soft-surreal.png`, `velorah-dream-editorial.png`.

Avoid: pink resume bars, Word-like headings, student-card templates, generic office placeholders.


## Personal-Site Recognition Rule

Every Hero preview must be identifiable as a personal website within 3 seconds. It needs a visible name or monogram, role/positioning, generated portrait or identity symbol, contact/portfolio action, and at least one visual object tied to the resume. If the visual could be used for a product, studio, venue, or generic brand without changing much, reject it.
## Hero Webpage Screenshot Candidate Rules

Before final build, translate the selected Style DNA into exactly 4 image-model-generated first-viewport Hero webpage screenshot-style candidates. These must be high-fidelity webpage preview images for user approval, not HTML/code mockups and not standalone art references.

Each generated preview candidate should explore a genuinely different webpage direction, for example:

- cinematic editorial scene
- surreal symbolic object / environment
- tactile material composition
- dark premium workspace / project surface
- clean gallery-like portrait or identity scene

A candidate is not good enough if it only changes colors, adds a generic gradient, uses stock-office composition, looks like a slide cover, lacks navigation/typography/CTA/layout, or cannot support a strong first viewport.
Anti-Repetition Candidate Check:

- Candidate 1-4 must not share the same wireframe skeleton.
- Do not make all candidates dark, all glass, all centered, or all left-text/right-image.
- Vary at least three design variables per candidate: spatial model, type system, media treatment, nav placement, CTA treatment, color/material system, section boundary, and motion implication.
- If a candidate looks like a previous site produced by this skill, discard it and make a new one.

Use benchmark references for quality level and composition ambition, but do not copy their logos, layouts, characters, or text. For the default direction, prioritize Swedish minimal grid references and personal identity clarity over cinematic abstraction. Do not reuse benchmark layouts as a hidden template; translate only the design principle.
## Style Selection Rules

```txt
Design / creative / visual / photography / 3D -> Cinematic Hero or 3D / Motion Creator Portfolio
Developer / AI engineer / frontend / full-stack -> Developer Minimal
Product manager / AI creator / indie builder -> Liquid Glass Personal Site
Creator / writer / blogger -> Editorial Creator Site
Founder / freelancer / consultant -> Founder Profile
Market / operations / campus activity / HR support / early career -> Operational Editorial Portfolio
```

Hybrid examples:

```txt
AI creator + frontend developer -> Liquid Glass Personal Site + Developer Minimal
UI designer + creative engineer -> 3D / Motion Creator Portfolio + Developer Minimal
Founder + AI builder -> Founder Profile + Liquid Glass Personal Site
Writer + consultant -> Editorial Creator Site + Founder Profile
Marketing intern + campus organizer -> Operational Editorial Portfolio + Editorial Creator Site
```

## Full-Viewport Rhythm

Every primary section should be planned as a viewport-height panel:

```txt
Hero -> 100svh
About / Positioning -> 100svh
Capabilities -> 100svh
Projects -> one 100svh panel per major project group, or split into multiple panels
Experience -> 100svh timeline panel or multiple 100svh timeline chapters
Contact -> 100svh closing panel
```

If content cannot fit, split it. Do not shrink text into tiny dense blocks.

## Visual System Decisions

For every site, define:

- Palette: 3-5 colors, including background, text, muted surface, accent
- Type system: display, body, accent style
- Layout rhythm: full-viewport panels, grid, whitespace level
- Image treatment: crop, corner radius, shadow, texture, overlays
- Motion tone: calm, editorial, cinematic, technical, tactile
- Reference benchmark: 2-3 images from `assets/visual-references/` and the reason each applies