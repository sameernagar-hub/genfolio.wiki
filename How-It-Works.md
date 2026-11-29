# How it works

## The flow

```mermaid
flowchart LR
  subgraph content["src/content"]
    person & roles & projects & saayam & skills & principles & research & achievements & orgs
  end
  content --> graph["graph.ts<br/>validate ids · backlinks · AI profile"]
  graph --> page["page.tsx<br/>server-rendered, refreshed hourly"]
  graph --> assistant["assistant.ts<br/>rules · guardrails · offline answers"]
  assistant --> chat["/api/chat<br/>Gemini → Groq → offline<br/>streamed, rate-limited, leak-guarded"]
  github["GitHub API"] --> page
```

## The stack

| Layer | Choice | Why |
|---|---|---|
| Framework | Next.js 16 (App Router), React 19 | Server-rendered page and the chat API in one service |
| Styling | Tailwind CSS v4 | Color tokens on `:root`; light and dark themes share them |
| Motion | Motion | Reveals, counters, rings; all off under `prefers-reduced-motion` |
| Command menu | cmdk | ⌘K to jump to any section or project |
| AI | Gemini 2.5 Flash, Groq `gpt-oss-120b` | Two providers, so one outage doesn't take the chat down |
| Hosting | Render, one Node web service | `output: "standalone"`, no database |
| Tests | Node's built-in test runner | Nothing extra to maintain |

## A request, end to end

**Page view.** The page is pre-rendered and refreshed at most hourly, so a visit costs no API calls. Numbers are real in the HTML (for crawlers and link previews) and count up after the page loads.

**A question to the AI.**

1. `/api/chat` checks the per-visitor rate limit.
2. The pre-model filter handles injection, off-topic, salary, comparison, personal and fault-finding questions with fixed answers. No model call.
3. A first question with no history may be served from a 6-hour cache.
4. The server sends the rules plus the generated profile to Gemini, or to Groq if Gemini fails before its first token.
5. The first 240 characters are held back and checked for leaked instructions, then the answer streams to the browser.
6. If no provider answers, the offline answerer replies from the same graph.

## Source map

```
src/
├─ content/      the facts: person · roles · projects · saayam · skills · principles · research · achievements · orgs
│                graph.ts joins and validates them
├─ lib/          assistant (rules, guardrails, offline answers) · llm (providers) · rate-limit · cache · github · site
├─ app/          page · layout · api/chat · api/health · opengraph-image · sitemap · robots
└─ components/   Leadership · Experience · Projects · SkillGraph · Research · Principles · Assistant · Sidebar · CommandPalette
```

Next: [The content graph](The-Content-Graph)
