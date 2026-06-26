# Motion And Canvas Rules

Motion must add rhythm and atmosphere without replacing information.

## Technology Roles

- Framer Motion: page entrance, scroll reveal, stagger, sticky cards, text rhythm
- PixiJS / Canvas: atmospheric visual layers such as particles, light, displacement, orbit, fluid backgrounds
- CSS: hover, glass buttons, noise, masks, blur, simple gradient motion

Do not use Canvas for main text, navigation, CTAs, links, or SEO content.

## Selection Budget

Use at most:

```txt
1 main motion visual for Hero
1 supporting scroll effect for Projects or Experience
1 microinteraction system for buttons/cards/avatar hover
```

Do not pile every effect into one website.

## Motion Modules

### ParticleField

Best for AI engineers, developers, data analysts, tech creators, and indie builders.

Visual: subtle particle network, warm cream/graphite/amber/muted violet, slight mouse aggregation.

Use for Hero, Skills background, or Contact CTA.

### CursorSpotlight

Best for creative people, designers, AI creators, and founders.

Visual: soft cursor light revealing secondary image or depth. Avoid glare.

Use for Hero visual, portrait, or project cover reveal.

### ImageDisplacement

Best for designers, photographers, 3D creators, visual artists.

Visual: subtle wave/refraction/noise on images. Do not distort faces or make projects unreadable.

Use for Hero image, ProjectCard image, or About portrait.

### ProjectOrbit

Best for users with several projects, founders, creators, and product managers.

Visual: project tags/thumbnails moving slowly around a center identity. Pause or expand on hover.

Use for Hero side visual or Projects intro.

### MarqueeCanvas

Best for visual creators, UI/UX, 3D, or users with many works.

Visual: horizontal work strip, consistent crops, color, radius, and shadow.

Use for Work showcase or Selected Projects.

### FluidGradientCanvas

Best for consultants, product managers, founders, and personal-brand users.

Visual: low-contrast dark fluid gradient as atmosphere. Avoid cheap large gradient blobs.

Use for Hero background, Contact CTA, or transitions.

## Selection Rules

```txt
AI / Developer -> ParticleField + Project Cards + subtle hover
Designer / 3D Creator -> ImageDisplacement + MarqueeCanvas + Sticky Project Cards
Creator / Writer -> Editorial text reveal + content cards + subtle cursor glow
Founder -> FluidGradientCanvas + Mission cards + Contact CTA motion
Product / Consultant -> Liquid glass interactions + CursorSpotlight + structured case cards
```

## PixiJS Requirements

When PixiJS is used, create only needed files:

```txt
src/components/canvas/PixiStage.tsx
src/components/canvas/ParticleField.tsx
src/components/canvas/CursorSpotlight.tsx
src/components/canvas/ImageDisplacement.tsx
src/components/canvas/ProjectOrbit.tsx
src/components/canvas/FluidGradientCanvas.tsx
src/hooks/useReducedMotion.ts
src/hooks/useContainerSize.ts
```

Code requirements:

- Destroy Pixi application on React unmount.
- Clean ticker, resize listeners, pointer listeners, and textures where applicable.
- Cap `devicePixelRatio` at 2.
- Support resize.
- Use `pointer-events-none` unless Canvas is the main interactive layer.
- Degrade on mobile.
- Respect `prefers-reduced-motion`.
- Provide a static fallback.
- Lazy-initialize non-Hero Canvas only when it enters viewport.
- Do not run more than two Canvas instances simultaneously.

Example pattern:

```ts
const prefersReducedMotion = useReducedMotion();

if (prefersReducedMotion) {
  return <StaticVisualFallback />;
}
```

## Performance Budget

- Hero content must render before heavy visuals.
- Image assets should lazy-load except critical Hero media.
- Canvas initialization must not cause a blank first viewport.
- Mobile should reduce particle counts and disable expensive displacement by default.