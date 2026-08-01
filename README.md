# Adding a project

You no longer need to touch `app.js` or hand-write JS objects. Add one markdown file per project under `projects/<year>/<midterm|final>/`, then run one command.

## 1. Add media files

Drop images/thumbnails/PDFs under `assets/<year>/...` (e.g. `assets/2025/thumbnails/`, `assets/2025/fig/`, `assets/2025/pdf/`).

## 2. Create the markdown file

Path is `projects/<year>/<midterm|final>/<filename>.md` — **year and project type are read from this folder path**, so you don't need to repeat them in the file. `id` is auto-assigned; you don't set it either.

Example: a 2025 Midterm project for team NCT goes in `projects/2025/midterm/NCT.md`.

A full template with every field explained lives at `projects/2025/midterm/_EXAMPLE.md` — copy it into the right year/type folder, rename it, and fill it in. (Files starting with `_` are ignored by the build, so the example itself never shows up on the site.)

```markdown
---
team: "TEAM_NAME"
members: "Member One, Member Two, Member Three"
title: "Project Title"
desc: "One or two sentence project summary."
keywords: ["Keyword1", "Keyword2"]
thumb: "./assets/2025/thumbnails/TEAM-Thumbnail.gif"

# Optional — pick ONE, or omit all three for a text-only project:
youtubeEmbed: "https://www.youtube.com/embed/XXXXXXXX"
# videoUrl: "./assets/2025/video/TEAM-demo.mp4"
# gallery:
#   - "./assets/2025/fig/TEAM-01.png"

# Optional — report/slide links shown at the bottom of the detail view:
materials:
  - type: "report"
    label: "📄 Publication (PDF)"
    url: "./assets/2025/pdf/TEAM-paper.pdf"
---

### Project Overview
Regular markdown. `###` becomes a section heading, matching the site's styling.

![Alt text](./assets/2025/fig/TEAM-01.png)

Plain `![alt](path)` images are automatically centered and sized — no extra HTML needed.
For side-by-side images or other custom layout, raw HTML also works:

<div style="text-align: center; margin: 20px 0;">
<img src="./assets/2025/fig/TEAM-02.png" width="45%">
<img src="./assets/2025/fig/TEAM-03.png" width="45%">
</div>
```

## 3. Build

```
npm install   # first time only
npm run build
```

This regenerates `projects-data.js` from everything in `projects/`. Open `index.html` locally to preview, then commit and push the new `projects/.../*.md` file(s) and the regenerated `projects-data.js`.

**Do not hand-edit `projects-data.js`** — it's overwritten every time you run `npm run build`.

## Editing the Midterm/Final theme banner

The short "theme" text shown when a year + project type is selected (e.g. "Exoskeleton") is *not* part of the markdown pipeline — it lives in `project-themes.js`, which `npm run build` never touches. Edit that file directly.
