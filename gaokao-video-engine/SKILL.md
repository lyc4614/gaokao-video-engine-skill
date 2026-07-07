---
name: gaokao-video-engine
description: Use when Codex needs to turn Gaokao admission-planning articles, DOCX drafts, scripts, or outline notes into structured data and Remotion videos with the Gaokao Video Engine. Use for choosing a video template, extracting city/university/major/admission-knowledge data, validating VideoSchema data, previewing or rendering Remotion compositions, iterating on visual layout, and committing accepted updates to GitHub.
---

# Gaokao Video Engine

Use this skill to operate a Remotion-based video engine for Gaokao admission-planning content. The skill is an operating guide, not the engine source code.

## Start Here

1. Find the engine repository. If the user does not provide a path, ask for it or search likely workspace folders for a `package.json` whose name is `gaokao-video-engine`.
2. Read the engine's `README.md`, `Architecture.md`, `src/schema/videoSchema.ts`, `src/templates/TemplateRenderer.tsx`, `src/utils/composition.ts`, and the relevant sample data file before editing.
3. Identify the article type and choose a template using `references/video-templates.md`.
4. Convert the source article into a data file that satisfies the template schema. See `references/data-schema.md`.
5. Run validation before rendering:
   - `npm run validate:data`
   - `npm run typecheck`
6. Render or preview only after the data validates. See `references/github-and-rendering.md`.
7. Do not push to GitHub until the user has reviewed the rendered video or explicitly asks to publish.

## Workflow

For source articles, DOCX drafts, Markdown, or pasted scripts:

1. Extract the thesis, sections, items, bullets, risks, fit-for audience, and key points.
2. Preserve the author's intended judgment. Do not invent schools, scores, city claims, or policy facts.
3. Prefer concise on-screen text. Keep long explanations for narration or captions.
4. Create or update one data file under the engine's sample/data area, following existing naming patterns.
5. Validate the data and fix length warnings before rendering.
6. Render a local preview video and share the local output path with the user.
7. After acceptance, commit only source/data/code changes. Do not commit exported `.mp4` files unless the user explicitly requests Git LFS.

## Current Engine Capability

The companion engine is source-of-truth. Confirm capability in `src/templates/TemplateRenderer.tsx`, `src/utils/composition.ts`, and `src/data/index.ts` because the engine can move faster than this skill.

Current known renderable, sample-backed template types:

- `city-recommendation`: city choice, city comparison, first-tier/new-first-tier/provincial capital advice.
- `university-review`: school review, score-band school selection, regional university lists, "non-985/211 but employable" topics.
- `school-spotlight`: focused school lists, school groups tied to one employment path, institution spotlight videos.
- `professional-ranking`: major ranking, major tiers, employment-path ranking, major avoidance.
- `admission-knowledge`: admission strategy, ordering city/school/major, reach-match-safety planning, risk avoidance.
- `narration-visual`: narration-led explainers with keyword, comparison, chart, dot, or pill visuals.

## References

Load only the files needed for the task:

- `references/workflow.md`: end-to-end article-to-video workflow.
- `references/video-templates.md`: template selection and article fit.
- `references/data-schema.md`: schema fields and authoring constraints.
- `references/content-style.md`: tone, visual style, and text rules.
- `references/github-and-rendering.md`: validation, rendering, GitHub, and exported video policy.

## Guardrails

- Keep content data out of React components.
- Use the engine's Zod schema and TypeScript types as the source of truth.
- Use the timeline utility instead of hand-timing components.
- Preserve the subtitle/caption safe area when adjusting layouts.
- Treat the engine repository as the source of executable truth; treat this skill repository as public operating guidance.
- Treat Gaokao guidance as high-impact educational content: flag uncertain facts, avoid unsupported claims, and ask the user to verify source-sensitive advice.
- Never include private drafts, credentials, local absolute paths, paid fonts, or exported video files in an open-source skill repository.
