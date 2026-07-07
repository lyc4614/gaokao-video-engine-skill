# Data Schema

The engine uses TypeScript types and Zod validation. Treat `src/schema/videoSchema.ts` in the engine repository as the source of truth.

## Shared Video Fields

Every video has:

- `metadata`
- `canvas`
- `theme`
- `timelineConfig`
- `templateType`
- `sections`

Common metadata:

- `id`: unique stable id.
- `title`: max 36 characters.
- `subtitle`: optional, max 36 characters.
- `author`: account or creator.
- `version`: data version.
- `source`: optional source note.

Canvas presets:

- `horizontal`: 1920x1080, current supported preset for templates.
- `vertical`: 1080x1920, present in schema but currently rejected by template validation.
- `square`: 1080x1080, present in schema but currently rejected by template validation.
- `classic`: 1440x1080, present in schema but currently rejected by template validation.

The current engine refines canvas validation to horizontal only. Do not author vertical, square, or classic videos unless the engine schema has changed.

Optional conversion fields:

- `keyword`: reply or call-to-action keyword.
- `privateAction`: private-message action.
- `softwareEntry`: software or workflow entry.
- `replyText`: optional reply text.
- `sourceNeeded`: whether source verification is required.

## Shared Item Fields

Most items support:

- `id`
- `name` or `title`
- `subtitle`
- `tags`
- `bullets`
- `keyPoint`
- `durationSeconds`
- `holdSeconds`
- `voiceover`

Use `holdSeconds` when the visual page should pause after all visible animations settle. This is useful for matching voiceover without making background motion loop forever.

## Length Guidelines

Keep data short:

- `tag`: max 8 characters.
- `bullet`: max 36 characters.
- `subtitle`: max 32 characters.
- `keyPoint`: max 60 characters.
- `fitFor`: max 60 characters.

If an article sentence is too long, turn it into a shorter on-screen phrase and keep the nuance for narration.

## City Recommendation Item

Required fields:

```ts
{
  id: string;
  name: string;
  subtitle: string;
  score: string;
  tags: string[];
  bullets: string[];
  risk: string;
  fitFor: string;
  keyPoint: string;
}
```

## University Review Item

Required fields:

```ts
{
  id: string;
  name: string;
  city: string;
  tags: string[];
  bullets: string[];
  aceMajors: string[];
  employment: string[];
  fitFor: string;
  keyPoint: string;
  scoreBand?: string;
}
```

## School Spotlight Item

`school-spotlight` currently uses the same section and item shape as `university-review`.

Required fields:

```ts
{
  id: string;
  name: string;
  city: string;
  tags: string[];
  bullets: string[];
  aceMajors: string[];
  employment: string[];
  fitFor: string;
  keyPoint: string;
  scoreBand?: string;
}
```

## Professional Ranking Item

Required fields:

```ts
{
  id: string;
  name: string;
  subtitle?: string;
  tags: string[];
  bullets: string[];
  keyPoint: string;
  careerPaths?: string[];
  riskLevel?: string;
  recommendation?: string;
}
```

## Admission Knowledge Item

Required fields:

```ts
{
  id: string;
  title: string;
  tags: string[];
  bullets: string[];
  criteria: string[];
  keyPoint: string;
  examples?: string[];
  pitfalls?: string[];
}
```

## Narration Visual Item

Required fields:

```ts
{
  id: string;
  title?: string;
  narration: string;
  keywords: string[];
  visualType?: "dot" | "bar-chart" | "pill" | "keyword" | "comparison";
  emphasis?: "neutral" | "warning" | "positive" | "critical";
  tags: string[];
  bullets: string[];
  keyPoint: string;
}
```

## Authoring Rules

- Use stable ids such as `guangzhou`, `score-560-610`, or `law-s-tier`.
- Do not place article prose directly into the visual fields.
- Put one clear judgment in `keyPoint`.
- Keep factual claims traceable to the user's source material or known public facts.
- Run validation after every data edit.
