# The AI

## Grounded, not fine-tuned

I didn't fine-tune a model on my career. A fine-tuned model blends facts into its weights, and then nobody can tell where an answer came from, or fix one fact without retraining.

The AI is **grounded** instead. On every question the server sends:

1. **The rules**: what it may say, how to sound, what to decline (see [Guardrails](Guardrails)).
2. **The profile**: plain text generated from the [content graph](The-Content-Graph), with every receipt URL.

The model learns about me at answer time, from text I wrote and can audit. Change a file, deploy, and the AI knows. No retraining, no drift.

## What it can do

| Ask | It does |
|---|---|
| "What has he led?" | The Saayam For All story: numbers, case studies, links |
| "Verify his Saayam claims." | Claim-by-claim ✅ / 🟡 with receipts and an overall confidence line ([how](Verification-and-Confidence)) |
| A pasted job description | Matching skills with the evidence behind each, required skills the portfolio doesn't list, and a one-line verdict |
| "Does he know Kafka?" | The roles and projects that prove it, or "not listed" |
| "What's his work authorization?" | Exactly what the profile says, nothing more |

## Its voice

I wanted it to introduce me the way I'd want to be introduced: warm, thankful for the reader's time, confident about what the evidence shows, and never past it.

- Thanks the visitor once, then gets to the point.
- Leads with impact: the GenAI leadership, with numbers.
- Short: two to five bullets or a short paragraph.
- No superlatives or filler. "Excellent fit" becomes the number behind it.
- Follows my rule for all AI: **show the receipts, and fail honestly instead of guessing.**

## Models and providers

| | Primary | Fallback |
|---|---|---|
| Provider | Google Gemini | Groq |
| Model | `gemini-2.5-flash` | `openai/gpt-oss-120b` |
| Settings | temperature 0.4, 1,100 output tokens, thinking off | same budget, low reasoning effort |

Thinking is off for Gemini because chat answers come from the profile, not from reasoning, and thinking tokens used up the answer budget before the answer started. `AI_PROVIDER` picks which provider goes first.

## Streaming

Answers stream as server-sent events from the provider and are re-streamed to the browser as plain text. The first 240 characters are held back for the leak check, then everything flows through live.

## When there's no model

No key, a rate limit, or an outage: the **offline answerer** takes over. It's plain TypeScript over the same graph. It routes the question (leadership, verification, backend, AI, Salesforce, education, job description…) and answers with the same facts and links. Visitors always get an answer, labelled when it's the offline one.

Next: [Verification and confidence](Verification-and-Confidence)
