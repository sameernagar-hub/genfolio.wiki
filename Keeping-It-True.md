# Keeping it true

A portfolio built on receipts has one way to fail: the receipts go stale. This is how I keep them current.

## Adding a fact

1. Add it to the right file in `src/content/`, with ids pointing at skills, roles or projects.
2. If someone might check it, give it a receipt: a PR, issue, repo, live demo or paper.
3. Mark its confidence: `verified` with a public link, `resume` without one.
4. Run `npm test`. A dangling id, or a verified claim with no receipt, fails.

## Dating numbers that move

Counts like the Saayam stats carry an `asOf` date. The page shows it and the AI repeats it, so nobody reads an old count as a current one. To refresh them, I recount from GitHub with the `gh` CLI (queries in [Verification and confidence](Verification-and-Confidence)) and update `saayam.ts` and the date.

## Checked on every push

- no dangling references in the content graph
- every role and project backs at least one skill
- every verified claim links to a public receipt
- the AI's profile carries the key facts and no phone number
- the guardrails refuse what they should, and only that
- typecheck and production build pass

## Review log

| Date | What changed |
|---|---|
| Nov 28, 2026 | Leadership section and the Saayam record added, counted from GitHub. All live links checked (200). Outdated test counts replaced (741-test suite). Next.js upgraded to 16.4.6. Gemini thinking turned off so answers finish. Copy rewritten in first person. |
| Oct 23, 2026 | Genfolio v2: rebuilt on Next.js 16 around the content graph, grounded AI with failover, deployed on Render. |
| Jun 3, 2026 | First version of the portfolio. |

Next: [Build your own Genfolio](Build-Your-Own-Genfolio)
