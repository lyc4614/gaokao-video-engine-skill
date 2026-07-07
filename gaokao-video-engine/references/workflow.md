# Workflow

Use this workflow when a user asks to turn a Gaokao article, DOCX draft, outline, or pasted script into a Remotion video with the Gaokao Video Engine.

## 1. Orient In The Engine Repo

Find the engine root. It should contain:

- `package.json`
- `src/index.ts`
- `src/Root.tsx`
- `src/schema/videoSchema.ts`
- `src/templates/`
- `src/templates/TemplateRenderer.tsx`
- `src/utils/composition.ts`
- `src/data/samples/`
- `scripts/validateVideoData.ts`

Read the current schema and the closest sample data file before editing.

## 2. Parse The Source Article

Extract:

- Main title and audience.
- Section groups.
- Item names, such as cities, schools, majors, or knowledge points.
- Tags.
- Bullets.
- Risk reminders.
- Fit-for audience.
- One strong key point per item.

Do not invent factual content. If the draft lacks a field, either use a cautious summary from the text or ask the user.

## 3. Choose A Template

Use `video-templates.md`.

If a draft fits multiple templates, prefer the one that gives the viewer the clearest repeated structure. For example, "广东高考各个分数段分别能报哪些学校" fits `university-review` better than a generic knowledge template because the repeated unit is a school within a score band.

## 4. Author Data

Create a TypeScript sample data file using existing patterns, usually under:

```text
src/data/samples/
```

Rules:

- Use `templateType` as the discriminant.
- Keep text short enough for the UI.
- Give every item an `id` and `keyPoint`.
- Use `holdSeconds` only when a page needs extra voiceover time after all visible beats have completed.
- Prefer one item per visual page.

## 5. Validate

Run:

```powershell
npm run validate:data
npm run typecheck
```

If the change affects rendering, also run:

```powershell
npm test
npm run build
```

Fix schema errors and long-text warnings before rendering.

## 6. Preview And Render

Use Remotion Studio for visual checks:

```powershell
npm run dev
```

Render the relevant composition only after validation passes. Use the engine's scripts when available:

```powershell
npm run render
```

If rendering directly with Remotion, choose the correct composition id:

- `CityRecommendation`
- `UniversityReview`
- `SchoolSpotlight`
- `ProfessionalRanking`
- `AdmissionKnowledge`
- `NarrationVisual`

## 7. User Review And GitHub

Share the rendered local video path with the user. Wait for acceptance before committing or pushing unless the user explicitly asks for an immediate publish.

Commit only code, data, and docs. Exported videos in `out/` should stay ignored by Git.
