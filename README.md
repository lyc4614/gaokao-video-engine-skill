# Gaokao Video Engine Skill

An open-source Codex skill for operating the companion [Gaokao Video Engine](https://github.com/lyc4614/gaokao-video-engine), a Remotion-based video system for Gaokao admission-planning content.

This skill helps Codex turn Gaokao articles, DOCX drafts, outlines, and scripts into structured video data, choose the right template, validate data, render previews, and publish accepted changes.

## What It Supports

- City recommendation videos.
- University and score-band school review videos.
- School spotlight and focused school-list videos.
- Major ranking videos.
- Admission-knowledge and strategy explainer videos.
- Narration-led visual explainer videos.
- Data-driven Remotion authoring.
- Validation-first rendering.
- GitHub-safe publishing rules.

## Install

Clone this repository, then copy the skill folder into your Codex skills directory:

```powershell
git clone https://github.com/lyc4614/gaokao-video-engine-skill.git
Copy-Item -Recurse .\gaokao-video-engine-skill\gaokao-video-engine "$env:USERPROFILE\.codex\skills\gaokao-video-engine"
```

Restart Codex after installing the skill.

## Companion Engine

This skill is designed to work with the Remotion project:

```text
https://github.com/lyc4614/gaokao-video-engine
```

Clone the engine separately:

```powershell
git clone https://github.com/lyc4614/gaokao-video-engine.git
cd gaokao-video-engine
npm install
npm run dev
```

The companion engine may be private. Make sure the active GitHub account has access before cloning or pushing.

## Example Prompts

```text
Use the Gaokao Video Engine skill to turn this DOCX article into a SchoolSpotlight video.
```

```text
用 gaokao-video-engine skill 判断这篇高考志愿文章适合哪个视频模板，并生成一版可校验的数据文件。
```

```text
Use this skill to render an AdmissionKnowledge explainer, then wait for my review before pushing to GitHub.
```

## Repository Layout

```text
gaokao-video-engine-skill/
└─ gaokao-video-engine/
   ├─ SKILL.md
   ├─ agents/
   │  └─ openai.yaml
   └─ references/
      ├─ workflow.md
      ├─ video-templates.md
      ├─ data-schema.md
      ├─ content-style.md
      └─ github-and-rendering.md
```

## License

MIT.
