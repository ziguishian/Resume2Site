# Visual Quality Rubric

Use this before showing Hero candidates to the user and before final delivery. The goal is to prevent template-looking, low-end, or non-webpage outputs.

## Four-Wireframe Strategy Gate

Before generating the four Hero webpage screenshot-style previews with the image generation model, produce four different wireframe strategies. Do not skip this step.

Each strategy must include:

```txt
wireframe_id:
strategy_name:
spatial_model:
nav_placement:
typography_system:
media_or_scene_zone:
cta_treatment:
section_boundary:
motion_implication:
resume_evidence_used:
why_it_fits_this_person:
anti_template_move:
```

The four wireframes must not share the same skeleton. Use at least four different spatial models, such as:

- full-bleed scene with embedded text
- editorial masthead with side notes
- asymmetrical split with oversized type
- gallery wall / object stage
- layered desktop or workbench surface
- map / system diagram composition
- portrait-led identity frame
- minimal typographic poster with functional nav

Reject a wireframe before image-model preview generation if it could fit most resumes, if it lacks webpage UI, or if it is just a color variation.

## Hero Screenshot Scoring

Score each image-model-generated preview candidate from 1 to 5 before showing it to the user.

```txt
candidate_id:
webpage_preview_realism:
resume_fit:
composition_strength:
typography_hierarchy:
spacing_and_density:
media_integration:
originality_anti_template:
premium_restraint:
implementation_feasibility:
average_score:
blocking_issue:
```

Minimum bar:

- `average_score` must be 4.2 or higher.
- `webpage_preview_realism`, `typography_hierarchy`, `personal_site_signal`, `identity_relevance`, and `originality_anti_template` must each be 4 or higher.
- No criterion may be below 3.5.
- Any output that looks like standalone art, a poster, a slide cover, a generic SaaS template, a fake dashboard, a code-rendered mockup, unrelated abstract scenery, a product landing page, or a repeated previous composition must be rejected.

If fewer than four candidates pass, generate replacements before presenting the set.

## Final Website Scoring

Before final delivery, score the implemented first viewport and the full page:

```txt
first_viewport_score:
role_fit_score:
copy_authenticity_score:
visual_consistency_score:
responsive_polish_score:
anti_template_score:
lowest_scoring_issue:
fix_applied:
```

Do not deliver while `first_viewport_score` or `anti_template_score` is below 4.

## Failure Retry Protocol

When the user rejects candidates or says the result is low-end, too generic, too AI-like, not premium, or not like a webpage screenshot, diagnose first. Do not defend the output.

Use these failure tags:

```txt
template_sameness
weak_wireframe
not_webpage_screenshot
standalone_art
poor_typography
bad_spacing
weak_role_fit
generic_copy
image_asset_mismatch
low_premium_feel
overdecorated
underdesigned
missing_real_project_assets
```

Then produce a retry plan:

```txt
what_to_keep:
what_to_remove:
new_design_hypothesis:
new_wireframe_constraints:
new_visual_constraints:
new_copy_constraints:
next_batch_count: 4
```

A retry batch must use new wireframes, not minor edits of the rejected batch.