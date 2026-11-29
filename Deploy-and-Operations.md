# Deploy and operations

## Pipeline

```
git push main → GitHub Actions: npm ci · test · typecheck · build → Render: build · start · health check
```

Every push to `main` redeploys. The live site is **[genfolio-i7bx.onrender.com](https://genfolio-i7bx.onrender.com)**.

## Render

One Node web service on the free plan, region Oregon, configured by [`render.yaml`](https://github.com/sameernagar-hub/genfolio/blob/main/render.yaml).

| Setting | Value |
|---|---|
| Build | `npm ci && npm run build` |
| Start | `npm start` (runs `scripts/start.mjs`) |
| Health check | `/api/health` → `{"ok":true,"ai":["gemini","groq"]}` |
| Node | 22 |

The free plan sleeps when idle, so the first visit after a quiet spell takes 30 to 60 seconds.

## Environment

All optional. With none set, the site works and the AI answers offline.

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Live answers from Gemini |
| `GROQ_API_KEY` | Second provider, or first with `AI_PROVIDER=groq` |
| `AI_PROVIDER` | `gemini` or `groq` |
| `GEMINI_MODEL` / `GROQ_MODEL` | Defaults `gemini-2.5-flash` / `openai/gpt-oss-120b` |
| `GITHUB_TOKEN` | Higher rate limit for the Shipping feed (read-only) |
| `NEXT_PUBLIC_SITE_URL` | Canonical URL for metadata and social cards |

## Problems I hit, and the fixes

| Problem | Cause | Fix |
|---|---|---|
| Render returned 502 | Render sets `HOSTNAME` to the container name, and the Next.js standalone server listens on it | `scripts/start.mjs` always binds `0.0.0.0` |
| Live answers stopped mid-sentence | Gemini 2.5 Flash spent the output budget on hidden thinking | Thinking off for chat; budget raised to 1,100 tokens |
| `next build` refused to run | Next.js 16.4.2 had three security advisories | Upgraded to 16.4.6; `npm audit` reports 0 vulnerabilities |
| Unstyled page in the standalone build | Static assets weren't copied | `postbuild` copies `public/` and `.next/static` into the bundle |

## Run locally

```bash
npm install
npm run dev            # http://localhost:3000
npm test && npm run typecheck
npm run build && npm start
```

Next: [Keeping it true](Keeping-It-True)
