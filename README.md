<p align="center">
  <img src="resume-to-personal-site/assets/brand/lingju-huijing-logo.svg" width="180" alt="Resume2Site logo" />
</p>

<h1 align="center">Resume2Site</h1>

<p align="center">
  一个把简历转化为高级个人网站的 Codex Skill。它会先理解人，再设计网站。
</p>

<p align="center">
  <a href="README_EN.md">English</a>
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

## 简介

Resume2Site 是一个用于 Codex 的个人网站生成 Skill。它不把简历简单排版成网页，而是把简历内容转译为个人定位、视觉方向、网站结构、页面文案、图像资产计划和可运行的 React/Vite 前端项目。

它适合：

- 求职者、实习生、转岗者
- 设计师、创作者、开发者、产品经理
- 需要个人品牌页、作品集页、顾问主页或创始人主页的人
- 想把一份普通简历变成可展示、可导出 PDF 的高级个人网站的人

## 示例
<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/e55b34d5-e0c6-4325-a498-e8845631e9f6" />
<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/89eabe25-7b06-4af5-9ce1-4644222001c4" />
<img width="3840" height="2029" alt="image" src="https://github.com/user-attachments/assets/12600ca5-1c5d-4912-aeb1-dfd3f5c250da" />
<img width="3840" height="2029" alt="image" src="https://github.com/user-attachments/assets/0d823510-d936-4fc1-8ab1-5eae00cd37fe" />
<img width="3840" height="2029" alt="image" src="https://github.com/user-attachments/assets/6dcff87c-595f-4904-8da4-939e91a77508" />
<img width="3840" height="2029" alt="image" src="https://github.com/user-attachments/assets/9c112c84-59e7-4c35-b46e-08287e0a6547" />





## 核心能力

- 简历解析：提取身份、目标岗位、经历、项目、能力、证据和缺失信息。
- 苏格拉底式澄清：在生成视觉前先问清楚网站目标、受众、气质、必须出现的证据和视觉禁区。
- 默认高级风格：如果用户选择默认，使用现代极简、瑞典感、模块方格、克制配色和高端个人网站气质。
- Hero 视觉候选：在最终构建前生成 4 张由图像模型创建的首屏网页预览图，而不是用 HTML 临时拼图。
- 个人网站识别：Hero 必须包含姓名或 monogram、角色定位、生成头像或身份符号、简历相关物件、联系入口和真实经历线索。
- 图像资产策略：每个图片位置都必须使用生成资产或用户提供的真实证据图，不能使用占位图或直接裁切简历头像。
- 文案降 AI 感：把简历语言改写成人能在面试或作品集中自然说出的表达，避免泛泛而谈。
- 框架化构建：最终网站默认使用 React + TypeScript + Vite + Tailwind CSS + Framer Motion。
- 品牌与导出：网站右下角包含灵矩绘境标识和一键 PDF 导出控制。

## 操作步骤

### 1. 克隆仓库

```bash
git clone https://github.com/ziguishian/Resume2Site.git
cd Resume2Site
```

### 2. 安装 Skill

Windows PowerShell:

```powershell
Copy-Item -Recurse .\resume-to-personal-site "$env:USERPROFILE\.codex\skills\resume-to-personal-site" -Force
```

macOS / Linux:

```bash
mkdir -p ~/.codex/skills
cp -R ./resume-to-personal-site ~/.codex/skills/resume-to-personal-site
```

### 3. 在 Codex 中调用

```txt
Use $resume-to-personal-site to turn my resume into a premium personal website.
```

也可以直接用中文：

```txt
使用 resume-to-personal-site，把我的简历做成一个高级个人网站。
```

### 4. 提供素材

你可以提供：

- 简历文本、PDF、截图或 Markdown
- 头像参考图
- 项目截图、作品链接、海报、活动照片、产品图
- 目标岗位、目标受众或想要的风格

如果项目经历需要真实图片支撑，Skill 会先向你要图；如果没有真实图，它会请求你确认是否允许使用明确标注的概念视觉。

### 5. 回答视觉前提问

Skill 会先问 3 到 5 个问题，例如：

```txt
这个网站最重要的目标是什么？
前 10 秒要说服谁？
你希望别人看到后留下哪三个印象？
哪些简历事实必须被视觉化？
这个网站绝对不要像什么？
```

如果你说“默认”或“你决定”，Skill 会使用 Modern Swedish Minimal Grid 方向。

### 6. 选择 Hero 预览

Skill 会生成 4 张图像模型制作的首屏网页候选图。你需要选择其中一个方向，或要求重新生成。

最终网站不会直接使用候选图里的文字，而是用 React 页面渲染精确文案。

### 7. 确认构建网站

确认后，Skill 会生成完整项目。一般运行方式如下：

```bash
cd <generated-site>
pnpm install
pnpm dev
```

构建生产版本：

```bash
pnpm build
```

## 仓库结构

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

## 设计原则

- 不复用固定模板。
- 不把简历原样搬到网页。
- 不用占位图、空图框或假截图。
- 不伪造项目成果、公司、奖项或指标。
- 不把生成图说成真实项目截图。
- 不让视觉效果牺牲可读性。
- 不在用户确认前构建最终网站。

## 参考图说明

`resume-to-personal-site/assets/visual-references/` 中的图片只作为视觉质量参考，用于抽象学习层级、节奏、密度、材质和版面气质。使用时不要复制原图布局、品牌标识、文案、角色或专有视觉身份。

## 贡献

欢迎提交 Issue 或 Pull Request。适合贡献的方向：

- 更强的简历解析规则
- 更多职业类型的网站结构策略
- 更严格的视觉评分 Rubric
- 更自然的中文/英文网站文案规则
- 更稳健的 React/Vite 生成模板

## Star History

<p align="center">
  <a href="https://star-history.com/#ziguishian/Resume2Site&Date">
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=ziguishian/Resume2Site&type=Date" />
  </a>
</p>

## License

MIT License. See [LICENSE](LICENSE).
