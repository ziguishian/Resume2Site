# GPT Image 2 Asset Rules

Use generated images to make the site feel like a real premium personal website. Images must support the person's role, projects, and narrative. Every visible image-bearing UI slot must be filled with a generated image asset, except explicitly supplied real evidence assets such as project screenshots. Do not ship placeholder media.

## Asset Acquisition Gate

Before final website construction, classify every image need:

```txt
real asset required - cannot be credible without user image/screenshot/work sample
real asset strongly preferred - can plan layout, but ask before build
approved concept cover acceptable - only after user approval and clearly labeled
abstract/system visual acceptable - no claim of real project evidence
text-only module preferred - visualizing it would mislead or cheapen the experience
omit visual - no credible visual need
```

Ask the user for real images when a project, portfolio, event, product, campaign, or case study would be misleading without them. Examples:

- Real UI/product screenshots
- Event photos
- Campaign posters
- Portfolio work images
- Project diagrams
- Before/after visuals
- Certificates only when the user wants them displayed

Do not silently use placeholders for these modules. If the user does not provide images, ask for explicit approval to use AI-generated concept covers or redesign the module as text-only. Label generated visuals as `concept visual`, `case-study cover`, or `illustrative visual` in data, alt text, and internal notes.


## Visual Slot Inventory Gate

Before final build, list every visible image-bearing slot in the website. Include Hero media, portrait/avatar, project covers, case-study covers, section backgrounds, decorative objects, visual dividers, and image cards.

For every slot, output:

```txt
visual_slot_id:
section:
component:
required_in_ui: yes/no
asset_kind: generated portrait / generated hero visual / generated concept cover / generated abstract system visual / user-provided real evidence / omitted text-only
source_reference:
generation_prompt_id:
manifest_key:
final_src:
status: pending/generated/user-provided-real/omitted-text-only
```

Rules:

- Every `required_in_ui: yes` slot must have `status: generated` or `status: user-provided-real` before final delivery.
- Do not render a placeholder, gradient box, empty frame, loading skeleton, lorem media, or broken image in a final site.
- If generation fails, retry or redesign the slot as text-only. Do not mark a visible image slot as a fallback placeholder.
- CSS textures, gradients, and glass panels may support layout, but they do not count as filling an image slot.

## Socratic Brief Before Hero Images

Before writing image prompts, read `socratic-brief-rules.md` and use either the user's answers or the default `Modern Swedish Minimal Grid` direction. Do not generate Hero previews from resume facts alone when the user's intended audience, first impression, and boundaries are unknown.

If default is used, prompt for a Scandinavian / Swedish editorial grid personal website: clean modular squares, neutral palette, black typography, one restrained accent, generated portrait or monogram, resume-specific evidence objects, and clear contact/portfolio CTA.
## Mandatory Hero Webpage Screenshot Gate

Before final website code generation, produce exactly 4 image-model-generated first-viewport Hero webpage screenshot-style candidates. They must look like screenshots of actual website Hero sections, not standalone art images.

Required sequence:

1. Finish resume positioning, Style DNA selection, anti-AI copy draft, and Visual Direction Board.
2. Create four distinct wireframe strategies from `visual-quality-rubric.md`, then generate exactly 4 distinct Hero webpage screenshot-style preview images before any final React/Vite implementation.
3. Use GPT Image 2 or the available image generation model to generate the full preview image for each candidate.
4. Prompt each candidate as a high-fidelity screenshot-style image of a personal website first viewport with navigation, hero typography, CTA, integrated media area, layout grid, next-section boundary, and unmistakable personal-site identity signals tied to the resume.
5. Do not use HTML/CSS/React files, browser screenshots, canvas mockups, or code-rendered previews for the four approval candidates.
6. Score all four generated preview candidates with `visual-quality-rubric.md`; only present candidates that pass. Present each generated preview image with: `candidate_id`, direction name, exact intended Hero copy, rationale, layout notes, visual score, strengths, and risks.
7. Ask the user to select one option, request revisions, or reject all.
8. Do not build the final website until the user explicitly approves one Hero webpage generated preview direction.
9. If the user rejects all options, generate a new batch of 4 webpage screenshots with the critique applied.


Personal relevance requirements for every Hero preview prompt:

```txt
name_or_monogram:
role_or_positioning:
generated_portrait_or_identity_symbol:
resume_specific_objects:
project_or_experience_evidence:
contact_or_portfolio_cta:
why_this_visual_cannot_belong_to_someone_else:
```

Reject prompts centered on unrelated scenery, anonymous abstract materials, generic objects, fake product scenes, or images that do not visually identify the person.
Candidate Diversity Rule:

The four screenshots must feel designed by an agent for this specific person, not assembled from one saved template. Do not repeat the same Hero composition with different colors. Across the four candidates, vary the main spatial model, typography scale, media strategy, navigation rhythm, CTA placement, material/texture system, and section boundary. If a candidate could be swapped into another resume without rewriting its rationale, redesign it.

Each screenshot must include:

- Top navigation or personal brand bar with name/monogram.
- Hero title, subtitle, and CTA treatment using proposed real copy or clearly coded text overlays.
- Visual/media area integrated into the webpage layout and visibly connected to the person, role, or resume evidence.
- Color, typography, spacing, grid, and material treatment.
- A visible first-viewport composition, preferably 16:9 or 1440x900.
- A hint of the next section or viewport edge when useful.
- Bottom-right Lingju Huijing / PDF export control when it does not distract.

Do not accept as candidate screenshots:

- Standalone art images.
- Isolated backgrounds.
- Abstract wallpapers.
- Character/object renders without webpage UI.
- PPT cover-style graphics.
- Fake app dashboards unrelated to the resume.
- Random unreadable text, fake logos, fake awards, fake UI labels, or fake company marks.

Use the selected screenshot as the source of truth for:

- layout structure
- palette
- materials
- lighting
- typography mood
- spatial composition
- visual/media prompt style
- motion tone

If image generation is unavailable, stop before final build and ask whether the user wants prompt-only approval or to wait. Do not silently replace this gate with HTML/code mockups, browser screenshots, standalone art, background images, or moodboards.

## Pipeline

When direct image generation is available in Codex, use it to generate the mandatory Hero webpage screenshot-style preview candidates before final build, then use it for final assets after the user approves the selected webpage preview direction and visual plan. If direct image generation is not available, stop at prompt-only candidate planning and ask the user whether to proceed. Do not create code-rendered preview pages as a substitute. After approval, create `scripts/generate-assets.ts` in the generated website project when needed for final asset generation.

Script requirements:

1. Read `src/data/imagePrompts.ts`.
2. Call OpenAI Images API with `gpt-image-2`.
3. Save images to `public/generated/`.
4. Generate `src/data/generatedAssets.ts` or `public/generated/manifest.json`.
5. Log each generated asset and each unresolved slot.
6. Retry failed visible assets with simpler prompts; if still unresolved, remove or redesign the image slot before final delivery.
7. Mark AI concept visuals as `type: "concept visual"` so UI copy cannot imply real screenshots.
8. Do not write final manifest entries that point to placeholders, missing files, CSS gradients, or cropped resume images.

Require:

```txt
OPENAI_API_KEY=
```

Never hard-code API keys. Check the current OpenAI SDK syntax before finalizing the script.

## Visual Direction Board

Create this before individual prompts:

```txt
palette:
materials:
lighting:
camera feel:
composition rules:
negative space rules:
image style keywords:
benchmark references:
forbidden visual elements:
```

All image prompts must follow the board so the site is visually coherent. The first generated outputs from the board must support exactly 4 image-model-generated Hero webpage screenshot-style preview candidates for user selection.

## Required Asset Types

### Final Hero Visual Assets

Purpose: first-viewport visual, background, right-side media, or visual anchor.

Suggested sizes:

```txt
1536x1024
16:9 or 3:2
```

Rules:

- Base subject on the user's identity and work.
- Leave negative space for HTML text when needed.
- Do not include readable fake text, random people, fake logos, watermarks, or cheap neon.
- Do not create unrelated AI-cliche backgrounds.

Direction examples:

```txt
AI creator -> dark cinematic workspace, abstract interface layers, warm cream highlights
Designer -> gallery-like portfolio visual, abstract 3D objects, soft shadows
Developer -> minimal dark creative coding environment, abstract code surfaces
Founder -> premium founder workspace, strategic desk, cinematic depth
Marketing / campus operations -> editorial planning scene, campaign materials, event maps, warm cinematic light, no fake text
```

### Avatar / Portrait

The displayed personal image must be generated by an image model. Do not directly use or crop the portrait from a resume screenshot/PDF in the final website.

If the user provides a dedicated avatar or portrait:

- Use it only as an image-generation reference.
- Preserve gender presentation, age range, facial structure, hairstyle, and core identity traits.
- Generate a premium portrait or personal-site visual into `public/generated/avatar-portrait.webp`.
- Do not over-beautify, change identity, add fake uniforms, awards, badges, or certificates.
- Do not turn it into a fake official ID photo.

If the only portrait is embedded inside a resume screenshot/PDF:

- Do not crop it and display it directly.
- Treat it only as a low-quality reference when the image tool supports reference input.
- If identity-preserving generation is not reliable, ask for a dedicated portrait reference or use a non-identifiable generated identity visual.

If no avatar reference is provided:

- Do not generate a specific realistic face.
- Generate an abstract profile, silhouette, initials monogram, symbolic portrait, or role-based identity object.
- Still save it as a generated asset and fill the personal-image slot.

Suggested output:

```txt
public/generated/avatar-portrait.webp
1024x1024 or 4:5 portrait
```
### Project Images

For each real project, first decide whether a user-supplied real evidence image is required. If the site includes a project cover slot, fill that cover with a generated concept cover after approval or with an explicitly supplied real evidence asset; never leave a placeholder.

If required, ask for the image before build. If unavailable, get user approval for one of:

```txt
concept visual
case study cover
abstract project image
interface-inspired composition
```

Do not imply generated images are real product screenshots, event photos, posters, or work samples.

Suggested outputs:

```txt
public/generated/project-01-cover.webp
public/generated/project-01-detail-a.webp
public/generated/project-01-detail-b.webp
```

### Section Backgrounds

Use for About, Skills, Contact, or transitions:

- abstract texture
- subtle noise
- material surface
- glass reflection
- paper grain
- dark cinematic background

Keep them low-contrast and readable.

### Decorative Objects

Use sparingly:

- 3D object
- abstract symbol
- monogram
- material icon
- field-specific object

Avoid random decorative clutter.

## Structured Prompt Format

Use this exact structure for every asset:

```txt
Asset name:
Purpose:
Target section:
Aspect ratio:
Asset source mode: generated / generated with portrait reference / approved concept cover / abstract generated / user-provided real evidence / omitted text-only
Style:
Subject:
Composition:
Color palette:
Lighting:
Do not include:
Prompt:
```

## Manifest Shape

Use generated assets in site code. Manifest entries must resolve to actual files before final delivery:

```ts
export const generatedAssets = {
  heroVisual: {
    src: "/generated/hero-visual.webp",
    alt: "Abstract cinematic workspace visual for the hero section",
    status: "generated",
    type: "generated hero visual",
  },
  avatarPortrait: {
    src: "/generated/avatar-portrait.webp",
    alt: "Editorial portrait visual for the personal website",
    status: "generated",
    source: "generated from avatar reference",
  },
  projects: {
    "project-01": {
      cover: "/generated/project-01-cover.webp",
      alt: "Concept cover visual for project 01",
      status: "generated",
      type: "concept visual",
      userApprovedConceptVisual: true,
    },
  },
};
```

All images need meaningful `alt` and should be lazy-loaded unless they are critical Hero images. Final UI must not render unresolved, fallback, placeholder, or cropped-resume image sources.