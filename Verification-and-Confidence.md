# Verification and confidence

The feature that makes a Genfolio a Genfolio: **ask it to check a claim, and it shows you the proof.**

## How to trigger it

Ask the AI to *verify*, *prove*, *fact-check*, or show *receipts*. Or click **Ask my AI to verify this** in the Leadership section.

## What comes back

One line per claim, with a confidence level and links:

| Mark | Meaning | Confidence |
|---|---|---|
| ✅ **Verified · public link** | Backed by a public GitHub record, live demo or paper | High |
| 🟡 **From resume** | Stated on my resume; no public link yet. I'm happy to walk through it. | Medium |
| **Not in the portfolio** | Not listed. The AI says so and doesn't guess. | None |

It ends with an overall line, for example:

> **Overall confidence: High.** 9 of 11 Saayam claims have public receipts; the rest come from his resume.

## A sample

> ✅ **Verified · public GitHub record**: He fixed a P0 safety bug that offered India users US emergency numbers. [Issue #146](https://github.com/saayam-for-all/ai/issues/146), [PR #175](https://github.com/saayam-for-all/ai/pull/175)
>
> ✅ **Verified · public GitHub record**: He reviewed 32 teammate PRs from 22 contributors: 17 approved, 7 sent back with requested changes. [Reviewed PRs](https://github.com/saayam-for-all/ai/pulls?q=is%3Apr+reviewed-by%3Asameernagar-hub+-author%3Asameernagar-hub)
>
> 🟡 **From resume**: He built 5 Spring Boot 3 microservices with Kafka on AWS EKS for the platform.

## Where the numbers come from

Each Saayam number was counted from the public GitHub record of the `saayam-for-all` organization and is dated (`asOf`):

| Number | How it's counted |
|---|---|
| 32 PRs reviewed, 22 contributors | PRs in the org I reviewed, excluding my own |
| 14 PRs merged | Merged PRs in `saayam-for-all/ai` where I merged and someone else authored |
| 16 work items, 8 at P0/P1 or MVP | Issues I opened in the org |
| 33 PRs from 22 volunteers | PRs by others whose title or body references my issues |
| 28 engineers | Everyone whose PR I reviewed, plus everyone who opened a PR against my issues |
| 7.1k lines | Lines added in my 9 merged PRs |

The page shows the date ("Counted from GitHub · Nov 28, 2026"), and the AI repeats it.

## Why confidence levels

A verifier that says "verified" for everything is useless. Separating *public proof* from *my own statement* lets a reader trust the green ticks, and know exactly what to ask me about.

Next: [Guardrails](Guardrails)
