<p align="center">
  <img src="resume-to-personal-site/assets/brand/lingju-huijing-logo.svg" width="180" alt="Resume2Site logo" />
</p>

<h1 align="center">Resume2Site</h1>

<p align="center">
  A Codex Skill that turns resumes into premium personal websites. It understands the person before designing the page.
</p>

<p align="center">
  <a href="README.md">中文</a>
  ·
  <a href="resume-to-personal-site/SKILL.md">Skill</a>
  ·
  <a href="resume-to-personal-site/examples/example-output-plan.md">Example Plan</a>
</p>

<p align="center">
  <img alt="GitHub stars" src="https://img.shields.io/github/stars/ziguishian/Resume2Site?style=social" />
  <img alt="GitHub forks" src="https://img.shields.io/github/forks/ziguishian/Resume2Site?style=social" />
  <img alt="License" src="https://img.shields.io/github/license/ziguishian/Resume2Site" />
  <img alt="Codex Skill" src="https://img.shields.io/badge/Codex-Skill-111111" />
  <img alt="React Vite" src="https://img.shields.io/badge/Build-React%20%2B%20Vite-646CFF" />
  <img alt="GPT Image 2" src="https://img.shields.io/badge/Visuals-GPT%20Image%202-00A67E" />
</p>

---

## Overview

Resume2Site is a Codex Skill for generating high-end personal websites from resumes. It does not simply typeset a resume as a web page. It translates resume material into positioning, visual direction, site structure, human-edited copy, image asset planning, and a runnable React/Vite front-end project.

It is useful for:

- Job seekers, interns, and career switchers
- Designers, creators, developers, and product managers
- Personal brand pages, portfolio sites, consultant pages, and founder profiles
- Anyone who wants a resume-backed website with a polished first screen and PDF export

## Star History

<p align="center">
  <a href="https://star-history.com/#ziguishian/Resume2Site&Date">
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=ziguishian/Resume2Site&type=Date" />
  </a>
</p>

## Features

- Resume analysis: extracts identity, target role, experience, projects, capabilities, evidence, and missing facts.
- Socratic brief: asks about the site goal, audience, desired impression, required evidence, and visual boundaries before generating visuals.
- Premium default direction: if the user chooses default, it uses a modern Swedish minimal grid direction with restrained color, modular squares, and a personal-site feel.
- Hero preview gate: generates four first-viewport website preview images using an image model before final implementation.
- Personal-site recognition: the Hero must include a name or monogram, role positioning, generated portrait or identity symbol, resume-specific objects, contact path, and experience evidence.
- Image asset policy: every image slot must use generated assets or user-supplied real evidence. No placeholders and no cropped resume headshots.
- Low-AI copy: rewrites resume language into concrete, interview-plausible website copy.
- Framework build: final sites default to React + TypeScript + Vite + Tailwind CSS + Framer Motion.
- Brand and export control: generated sites include the Lingju Huijing mark and one-click PDF export in the bottom-right corner.

## Usage

### 1. Clone the repository

```bash
git clone https://github.com/ziguishian/Resume2Site.git
cd Resume2Site
```

### 2. Install the Skill

Windows PowerShell:

```powershell
Copy-Item -Recurse .\resume-to-personal-site "$env:USERPROFILE\.codex\skills\resume-to-personal-site" -Force
```

macOS / Linux:

```bash
mkdir -p ~/.codex/skills
cp -R ./resume-to-personal-site ~/.codex/skills/resume-to-personal-site
```

### 3. Invoke it in Codex

```txt
Use $resume-to-personal-site to turn my resume into a premium personal website.
```

### 4. Provide materials

You can provide:

- Resume text, PDF, screenshot, or Markdown
- Portrait reference
- Project screenshots, portfolio links, posters, event photos, or product images
- Target role, target audience, or style preference

If a project section needs real visuals, the Skill will ask for them first. If real assets are unavailable, it asks whether clearly labeled concept visuals may be used.

### 5. Answer the pre-visual brief

The Skill asks 3 to 5 questions such as:

```txt
What should this site help you get?
Who needs to be convinced in the first 10 seconds?
What three impressions should the site leave?
Which resume facts must become visual evidence?
What should the site avoid looking like?
```

If you answer "default" or "you decide", the Skill uses the Modern Swedish Minimal Grid direction.

### 6. Select a Hero preview

The Skill generates four image-model first-screen website previews. Select one direction or ask for a new batch.

The final website does not rely on the generated image text. Exact copy is rendered in React.

### 7. Confirm the build

After confirmation, the Skill generates a complete project. The usual run flow is:

```bash
cd <generated-site>
pnpm install
pnpm dev
```

Production build:

```bash
pnpm build
```

## Repository Structure

```txt
Resume2Site/
├─ resume-to-personal-site/
│  ├─ SKILL.md
│  ├─ agents/
│  ├─ assets/
│  │  ├─ brand/
│  │  └─ visual-references/
│  ├─ examples/
│  ├─ references/
│  └─ templates/
├─ README.md
├─ README_EN.md
├─ LICENSE
└─ .gitignore
```

## Design Principles

- Do not reuse one fixed template.
- Do not paste the resume into the page unchanged.
- Do not use placeholders, empty image frames, or fake screenshots.
- Do not invent project outcomes, companies, awards, or metrics.
- Do not describe generated concept visuals as real project screenshots.
- Do not sacrifice readability for visual effects.
- Do not build the final site before user approval.

## Reference Image Notice

Images in `resume-to-personal-site/assets/visual-references/` are visual quality references only. Use them to abstract hierarchy, pacing, density, material treatment, and visual atmosphere. Do not copy original layouts, brand marks, text, characters, or proprietary visual identities.

## Contributing

Issues and pull requests are welcome. Useful contribution areas include:

- Stronger resume analysis rules
- More role-specific site structure strategies
- Better visual scoring rubrics
- More natural Chinese and English website copy rules
- More robust React/Vite generation templates

## License

MIT License. See [LICENSE](LICENSE).
