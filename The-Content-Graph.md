# The content graph

There's no CMS and no database. Everything the page shows and the AI knows lives in typed TypeScript files under `src/content/`.

## The files

| File | Holds |
|---|---|
| `person.ts` | Name, headline, About line, hero stats, starter questions, recruiter facts |
| `roles.ts` | Jobs. Each highlight is tagged with skill ids. |
| `projects.ts` | Projects, pointing at skills and optionally a role, an award, an event |
| `saayam.ts` | The GenAI leadership record: stats, impact rings, case studies, programs, and **claims with confidence and receipts** |
| `skills.ts` | The skill list, grouped |
| `principles.ts` | How I build; each principle points at the project or role that proves it |
| `research.ts` | Degrees, thesis, papers |
| `achievements.ts` | Events, awards, certifications |
| `orgs.ts` | Organizations |
| `types.ts` | The shape of every node |

## Edges, not copies

Nodes point at each other by `id`, never by copying text:

```ts
// roles.ts
{ text: "Fixed a P0 safety bug where Emergency Contacts offered India users US numbers…",
  skills: ["python", "lambda", "reliability"] }
```

That one tag makes the highlight show up as evidence for Python, Lambda and reliability in the skill graph, and in the AI's profile. Nothing is typed twice.

## What `graph.ts` does

1. **Validates.** Every id reference is resolved when the module loads. A typo, like a project pointing at a missing skill, throws, and the build fails.
2. **Computes backlinks.** For each skill, it collects every role, project, certification, paper and thesis that proves it. Skills are ranked by how many independent sources back them.
3. **Serializes the AI's profile.** `graphAsContext()` writes the whole graph as plain text: roles, projects, the Saayam record with each receipt URL, education, papers, and a confidence key.

## Claims with receipts

The Saayam record goes one step further. Each claim is data:

```ts
{ id: "p0",
  text: "He fixed a P0 safety bug that offered India users US emergency numbers.",
  receipts: [issue(146), pr(175)],
  confidence: "verified" }
```

`verified` claims must have public receipts, and a test enforces it. `resume` claims are stated on my resume without a public link yet, and the AI labels them that way.

## First person on the page, third person in the AI

The page says "I lead the GenAI team". The AI says "Sameer leads the GenAI team". A small `third()` helper rewrites first-person copy ("I", "my", "me") before it reaches the AI, so one string serves both.

Next: [The AI](The-AI)
