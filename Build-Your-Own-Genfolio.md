# Build your own Genfolio

Genfolio is MIT-licensed. The pattern matters more than my content, so here's how to make one.

## Steps

1. **Fork** [sameernagar-hub/genfolio](https://github.com/sameernagar-hub/genfolio).
2. **Replace the facts** in `src/content/` with yours: `person.ts` first, then roles, projects, skills.
3. **Find your hidden work.** Reviews you gave, PRs you merged, issues you wrote, hackathon repos under teammates' accounts. Count them with the `gh` CLI and link the searches.
4. **Write claims with receipts.** Copy the shape of `saayam.ts`: every claim gets a `confidence` and, when it's `verified`, public links.
5. **Run the tests.** `npm test` fails on a broken reference or a verified claim without proof.
6. **Add AI keys** (optional). A free Gemini or Groq key enables live answers; without one, the offline answerer still works.
7. **Deploy** with `render.yaml`.

## Keep the rule

> **Every claim points at something real.**

If you can't link it, mark it `resume`. If you can't say it, leave it out. The AI will only be as honest as the graph you give it.

## What to keep, what to change

| Keep | Change |
|---|---|
| The content graph and its validation | The facts, obviously |
| The guardrails and their tests | The voice: write your own About line |
| Verification and confidence levels | Section order, if your story starts somewhere else |
| The leak guard and rate limits | Colors, in `globals.css` tokens |

Next: [FAQ](FAQ)
