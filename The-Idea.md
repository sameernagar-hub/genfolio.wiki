# The idea

## The one rule

I build AI that shows its receipts. Agents that can't lie about their work. A model that cites evidence or says it doesn't know.

Genfolio holds a portfolio to the same rule: **every claim points at something real, and anything that talks about the claims can only use what they point at.**

## Three parts

| Part | For | What it does |
|---|---|---|
| **Evidence graph** | the truth | Roles, projects, skills, research and leadership as linked data, each claim pointing at a public receipt |
| **Page** | people who skim | A fast, minimal render of the graph: numbers, case studies, skills you can hover for proof |
| **AI** | people who ask | Answers from the graph only: questions, job-description matches, claim-by-claim verification |

The page and the AI both read the same graph. That single decision is what makes it work: **they cannot disagree, and neither can say what the graph doesn't support.**

## What changes for the reader

| Before | With a Genfolio |
|---|---|
| "Led a team." | "32 PRs reviewed, 14 merged, 28 engineers", each number a link |
| A skills list | Hover a skill, see the role or project that proves it |
| Wait for a call to ask | Ask now, get an answer with sources |
| Trust the candidate | "Verify this": a confidence level and a receipt per claim |
| Resume, site and LinkedIn drift apart | One graph; a broken reference fails the build |

## What it isn't

- **Not an AI that writes about me.** I write every fact. The model only phrases answers from it.
- **Not a chatbot bolted onto a template.** The AI's whole knowledge is generated from the same files the page renders.
- **Not a hype machine.** It declines to guess, labels confidence, and won't speculate about anyone's faults.

## Why "Genfolio"

*Gen* for generative: the page and the AI are both generated from one source. *Folio* for the portfolio it replaces. The name is mine; the pattern works for anyone. See [Build your own Genfolio](Build-Your-Own-Genfolio).

Next: [How it works](How-It-Works)
