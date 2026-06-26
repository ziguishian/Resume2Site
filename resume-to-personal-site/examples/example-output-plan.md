# Example Output Plan

## A. 简历解析结果

```txt
姓名：林沐
当前身份：AI 产品设计师 / 独立创作者
关键词：选题整理、内容日历、轻量工具、产品设计、信息架构
技能：Figma, Notion, Zapier, 原型设计, 信息架构, 内容策略
经历：自由职业 / 产品顾问；星禾科技 / 产品设计师
项目：AI 选题工作台；创作者内容日历
教育：待补充
内容作品：小红书链接已提供
社交链接：小红书、作品集
头像：未提供；最终使用生成的抽象身份图，不使用简历裁切图
缺失信息：头像、教育经历、项目真实截图、可公开成果数据
```

## B. 个人网站定位

```txt
一句话定位：林沐做内容工具和产品原型，常处理选题、日历、资料库和编辑流程这些容易散掉的工作。
网站主线：她从内容团队每天怎么找题、排期、改稿讲起，再展示几个工具化尝试。
推荐风格：Liquid Glass Personal Site + Editorial Creator Site
目标受众：内容团队、创作者品牌、AI 工具创业团队、潜在合作方
最应该突出的 3 个亮点：做过内容流程整理；能画出可讨论的原型；熟悉创作者日历和资料库这种日常工具
```


### B.1 Socratic Brief / Default Direction

```txt
site_goal: default
target_audience: internship / early-career hiring reviewers
desired_first_impression: careful, organized, practical
must_show_resume_evidence: market research, event materials, campus recruiting, social media operations
visual_boundaries: no generic office stock, no anonymous abstract hero, no fake product dashboard
default_direction: Modern Swedish Minimal Grid
```

### B.2 Run-Specific Design Brief

```txt
design_hypothesis: Build the site around Lin Mu's habit of turning loose content work into usable planning tools, not around a generic portfolio grid.
site_metaphor: Swedish grid personal profile / organized evidence board
hero_composition: image-model-generated Swedish-grid personal homepage preview with name, role, generated identity portrait, and resume evidence tiles
layout_system: each viewport behaves like one page of an editorial operating manual
typography_direction: quiet editorial body text with one strong display type moment
palette_logic: chosen from planning-paper neutrals plus one workbench accent, not copied from a resume
motion_motif: cards sorting into a stable workflow
anti_template_decisions: avoid unrelated scenery, anonymous abstract visuals, fake dashboard screenshots, dark SaaS hero, and generic creator slogans
```## C. 网站结构

```txt
1. Hero
模块目标：先说明她做内容工具和产品原型，不绕概念。
使用信息：姓名、当前身份、关键词、作品集链接。
文案：把选题、排期和资料整理到一个能继续推进的工具里。
视觉：暗色编辑台、纸张、卡片和轻量界面层。
图片资产：hero-visual.webp, avatar-symbol.webp
动态效果：CursorSpotlight + WordsPullUp

2. Selected Work
模块目标：展示两个真实项目方向。
使用信息：AI 选题工作台、创作者内容日历。
文案：每张卡只讲场景、她做的部分和目前缺的真实截图。
视觉：统一的 case-study concept covers。
图片资产：project-01-cover.webp, project-02-cover.webp
动态效果：Sticky Project Cards
```

## D. 图片资产生成计划

```txt
asset_id: hero-visual
filename: hero-visual.webp
section: Hero
purpose: Main website visual
aspect_ratio: 16:9
source_reference: resume role and projects
image_prompt: dark cinematic creator workflow desk, abstract AI planning interface layers, warm cream highlights, no readable text
alt_text: Abstract AI workflow studio visual for Lin Mu's personal website

avatar_source: not provided
portrait_generation_mode: abstract / silhouette / monogram
```

## E. 动态效果方案

```txt
main_motion_effect: CursorSpotlight over hero visual
canvas_engine: PixiJS only if performance budget allows
pixijs_components: CursorSpotlight
framer_motion_components: WordsPullUp, ScrollReveal, StickyProjectCards
fallback_strategy: static hero image + CSS glass highlight
performance_notes: mobile disables spotlight and uses static visual
```
## F. Hero 首屏网页截图候选确认

```txt
wireframe_01：Swedish identity grid，左侧姓名/角色 + 右侧生成身份图 + 证据方格 + 底部下一屏边界
wireframe_02：activity evidence map，中心活动证据地图 + 侧边个人导航 + 联系 CTA
wireframe_03：portrait-led modular grid，生成头像/符号区域 + 简历任务卡 + 紧凑联系入口
wireframe_04：minimal evidence ledger，大字姓名 + 职位目标 + 证据条目 + 单一生成视觉锚点
生成动作：先做 4 张由图像生成模型生成的 Hero 首屏网页截图式预览图。不要用临时 HTML/CSS、React 或浏览器截图生成候选图。每张候选图都附带准确 Hero 文案说明，等待用户选择后再构建网站。

candidate_01：Modern Swedish Evidence Grid / image-model webpage preview / visual_score 4.5 / personal_site_signal 4.7
预览内容：浅色瑞典方格、清晰姓名与求职方向、生成身份图、市场调研/活动物料/社媒运营证据方格、联系 CTA、底部露出下一屏边界。
适合原因：能把选题表、资料卡和编辑台放进同一个画面。

candidate_02：Editorial System Map / webpage screenshot
截图内容：杂志式大标题、信息地图视觉区、轻量导航、项目入口按钮。
适合原因：适合讲资料如何被归类、移动和复用。

candidate_03：Soft Surreal Studio / webpage screenshot
截图内容：柔和工作室首屏、悬浮卡片式能力标签、头像/符号区域和联系 CTA。
适合原因：更有个人品牌感，适合创作者/顾问。

candidate_04：Gallery Object Scene / webpage screenshot
截图内容：画廊式 Hero 版面、单一视觉锚点、大留白标题和底部灵矩绘境/PDF 控制。
适合原因：适合作为极简高级首屏。

selected_candidate：等待用户选择图像生成的网页预览方向
build_status：未选择 Hero 首屏网页预览方向前不进入 React/Vite 构建
```
## G. 文案去 AI 感自检

```txt
generic_significance_removed: yes
promotional_language_removed: yes
negative_parallelisms_removed: yes
abstract_triples_removed: yes
template_sentences_removed: yes
unsupported_claims_removed: yes
concrete_resume_evidence_present: yes
interview_plausibility: pass
```
## H. 构建前确认

```txt
需要用户确认：请先选择或修改 4 张图像生成的 Hero 首屏网页预览候选中的一个方向，再确认网站结构、图片资产方案和是否允许用 AI concept visual 替代未提供的项目图片。
需要用户补充：可选头像参考图、项目真实图片或截图、公开作品链接；头像参考只用于生成，不直接裁切进网页。
构建状态：等待用户选择 Hero 首屏网页预览方向并确认构建后，再创建 React/Vite 项目。
```