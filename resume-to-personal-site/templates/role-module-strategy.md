# Role Module Strategy

Use this before planning the website structure and component architecture. Do not force every resume into the same Hero / About / Skills / Projects / Timeline shape.

## Module Selection Rule

Choose modules from the resume's actual evidence, target audience, and credibility needs. Remove modules that would be empty or generic. Rename modules to fit the person and the site metaphor.

For every module, define:

```txt
module_id:
module_name:
why_this_module_exists:
resume_evidence_used:
primary_viewport_goal:
content_type:
visual_need:
real_asset_need:
component_pattern:
```

## Role Patterns

Use these as starting points, not templates.

### Early-career operations / marketing / campus organizer

Good modules:

- Hero: concrete work focus, not grand personal slogan
- Operating Pattern: how the person handles research, materials, communication, follow-up
- Selected Workflows: internship, campus recruiting, event planning, student organization work
- Activity Map: audience, channels, venue, material, timeline
- Toolkit: Office, Photoshop, Python, data tables, social platforms
- Contact: direct invitation for internship, assistant, operations, or campus project roles

Avoid: senior consultant positioning, fake metrics, giant project case studies without real artifacts.

### Designer / visual creator

Good modules:

- Hero: visual identity and selected work entry
- Portfolio Index: real work thumbnails or approved concept covers
- Process: references, sketches, systems, iteration
- Capabilities: brand, UI, motion, photography, 3D, editorial
- About: point of view and working habits
- Contact / Availability

Avoid: text-only cards, fake client logos, generic Dribbble-style grids.

### Developer / AI engineer / creative technologist

Good modules:

- Hero: role, stack, and a specific build focus
- Systems / Builds: selected projects with stack and evidence
- Architecture Notes: diagrams, repo links, demos, constraints
- Tools: languages, frameworks, APIs, infra
- Experience: compact timeline
- Contact / GitHub / demos

Avoid: fake terminals, matrix effects, dense skill clouds, invented open-source impact.

### Product / PM / AI creator / consultant

Good modules:

- Hero: problem area and audience
- Product Thinking: how the person frames problems
- Case Threads: research, prototype, execution, feedback
- Collaboration Surface: who they help and how
- Tools / Methods
- Contact

Avoid: SaaS landing page feature cards and inflated strategy language.

### Founder / freelancer / independent builder

Good modules:

- Hero: mission or offer grounded in actual work
- Venture / Offer: what exists now, what is planned, what is missing
- Proof / Work: projects, clients, prototypes, content
- Operating Principles
- Timeline / Roadmap
- Contact / Call-to-action

Avoid: fake scale, fake traction, investor-deck language without evidence.

### Writer / educator / content creator

Good modules:

- Hero: topic, voice, audience
- Writing Index: articles, posts, series, channels
- Themes: recurring subjects and opinions
- Work Process: research, notes, publishing rhythm
- About
- Subscribe / Contact

Avoid: generic creator-brand slogans and oversized empty hero visuals.

## Component Architecture Rule

The React component structure must follow the selected design and module strategy. Baseline component names may exist for clarity, but the implementation must not collapse into the same Navbar + Hero + CardGrid + Timeline every time.

Examples of direction-specific components:

```txt
Operational profile -> WorkflowMap, ActivityRunbook, EvidenceStrip, CoordinationPanel
Designer -> PortfolioIndex, ProcessWall, VisualCaseStudy, StudioNotes
Developer -> SystemDiagram, BuildLog, StackRail, RepoCard
Founder -> VentureCanvas, ProofLedger, OfferPanel, RoadmapScene
Writer -> EssayIndex, ThemeLedger, ReadingPanel, PublishTrail
```

If a component would be generic across all sites, either rename it to the design system or make its layout genuinely specific to the approved Hero screenshot direction.