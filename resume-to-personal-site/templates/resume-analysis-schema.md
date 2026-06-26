# Resume Analysis Schema

Extract only facts present in the resume or user-provided material. Do not infer achievements, employers, awards, project outcomes, or credentials.

## Structured Profile

```ts
type ResumeProfile = {
  name: string | "待确认";
  nickname: string | "待补充";
  role: string | "待确认";
  location: string | "待补充";
  headline: string | "待补充";
  summary: string | "待补充";
  education: EducationItem[];
  experience: ExperienceItem[];
  projects: ProjectItem[];
  skills: string[];
  tools: string[];
  industries: string[];
  certifications: string[];
  awards: string[];
  publications: string[];
  content_links: LinkItem[];
  social_links: LinkItem[];
  contact: string | "待补充";
  avatar: AvatarInfo;
  portfolio_assets: AssetReference[];
  missing_information: string[];
};
```

## Extraction Rules

- Preserve dates, company names, school names, role names, and links exactly when possible.
- Normalize repeated skills, but do not add new skills.
- Convert bullet lists into concise facts.
- When project names are absent but work examples exist, use descriptive labels such as `内部数据看板项目（名称待确认）`.
- If there are no projects, leave `projects` empty and recommend `Selected Experience` or `Capabilities`.
- Record avatar file/link as `avatar.source`, but treat it as a generation reference only. Do not plan to display a cropped resume headshot directly.
- Record GitHub, Behance, Xiaohongshu, Bilibili, personal site, publications, portfolios, and media links as displayable assets.
- Mark questionable facts as `待确认`.

## Experience Item

```ts
type ExperienceItem = {
  company: string;
  role: string;
  period: string | "待确认";
  location?: string;
  facts: string[];
  measurable_results: string[];
  source_confidence: "high" | "medium" | "low";
};
```

## Project Item

```ts
type ProjectItem = {
  id: string;
  name: string;
  role: string | "待确认";
  period: string | "待确认";
  summary: string;
  facts: string[];
  stack_or_tools: string[];
  links: LinkItem[];
  provided_images: AssetReference[];
  generated_image_mode: "real screenshot provided" | "concept visual required";
};
```

## Link Item

```ts
type LinkItem = {
  label: string;
  url: string;
  type: "portfolio" | "github" | "social" | "article" | "video" | "contact" | "other";
};
```

## Avatar Info

```ts
type AvatarInfo = {
  source: "provided portrait reference" | "resume-embedded reference" | "linked reference" | "not provided";
  path_or_url?: string;
  final_display_mode: "generated portrait required" | "generated abstract identity required";
  direct_crop_allowed: false;
  quality_note?: string;
};
```

## Output Summary

Always summarize extraction as:

```txt
姓名：
当前身份：
关键词：
技能：
经历：
项目：
教育：
内容作品：
社交链接：
头像：
缺失信息：
```

## Project Visual Needs

For each project, event, campaign, product, portfolio item, or case study, add:

```ts
type ProjectVisualNeed = {
  project_id: string;
  visual_need: "real asset required" | "real asset strongly preferred" | "approved concept cover acceptable" | "abstract/system visual acceptable" | "text-only module preferred" | "omit visual";
  requested_assets: string[];
  reason: string;
  user_approved_concept_visual?: boolean;
  text_only_reason?: string;
};
```

Request real images before build when credibility depends on them. If the user does not provide them, do not silently substitute placeholders; ask for approval to use labeled concept covers. Prefer text-only modules when a visual would mislead or cheapen the work.

## Image Slot Inventory

For every planned website image slot, add:

```ts
type ImageSlotNeed = {
  visual_slot_id: string;
  section: string;
  component: string;
  required_in_ui: boolean;
  asset_kind: "generated portrait" | "generated hero visual" | "generated concept cover" | "generated abstract system visual" | "user-provided real evidence" | "omitted text-only";
  source_reference: string;
  generation_prompt_needed: boolean;
  final_asset_required: boolean;
};
```

Every required visual slot must be filled by a generated asset or explicitly supplied real evidence asset before final delivery.