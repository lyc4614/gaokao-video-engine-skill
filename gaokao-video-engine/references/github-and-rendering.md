# GitHub And Rendering

Use this guide when validating, rendering, committing, or publishing Gaokao Video Engine work.

## Validation Commands

Run from the engine repository:

```powershell
npm run validate:data
npm run typecheck
```

For code or template changes, run:

```powershell
npm test
npm run build
```

Do not claim the work is complete until these commands pass or the failure is clearly reported.

## Preview

Start Remotion Studio:

```powershell
npm run dev
```

Use the relevant composition:

- `CityRecommendation`
- `UniversityReview`
- `SchoolSpotlight`
- `ProfessionalRanking`
- `AdmissionKnowledge`
- `NarrationVisual`

## Render

Prefer the engine's script:

```powershell
npm run render
```

If `npm run render` still defaults to one composition, use direct Remotion rendering for other compositions.

If rendering directly:

```powershell
npx remotion render src/index.ts <CompositionId> out/<file-name>.mp4
```

Exported videos should go under `out/`.

## Git Policy

Before committing:

1. Inspect `git status --short`.
2. Make sure changes belong to the current user request.
3. Run validation.
4. Stage only relevant source, data, test, and docs files.
5. Commit with a concise message.

Do not commit:

- `node_modules/`
- `out/`
- `.env`
- `.env.local`
- `.mp4`
- `.mov`
- Remotion cache files.

Use Git LFS only if the user explicitly wants rendered video files preserved in GitHub.

## Publish Policy

If the user asks to preview first, render locally and wait for acceptance before pushing.

If the user explicitly asks to publish:

```powershell
git push origin main
```

If normal Git transport fails but GitHub CLI works, use GitHub API only after confirming that the remote branch has not moved unexpectedly.
