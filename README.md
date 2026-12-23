# Omni Analyst

A small analysis tool: paste text, a URL or an image and get back a structured intelligence
report — a summary, key insights and a sentiment — rendered in the browser and saved to your
account so you can come back to it.

Built on Next.js 15 (App Router) and React 19, with Supabase for sign-in and storage and a
Fireworks-hosted model for the analysis.

## What's inside

| Route | Does |
|-------|------|
| `POST /api/analyze` | Sends text / URL / image to the model and returns `{ summary, key_insights, sentiment }` as JSON. |
| `POST /api/chat` | Follow-up questions about a report. |
| `/`, `/reports`, `/report/[id]` | Run an analysis, list past reports, read one. |
| `/login` | Supabase auth. |

Reports are stored in Supabase (`supabase/migrations/`), charts are drawn with Recharts.

## Run it

```bash
npm install
cp .env.example .env.local      # then fill in the values below
npm run dev                     # http://localhost:3000
```

Environment:

| Variable | For |
|----------|-----|
| `FIREWORKS_API_KEY` | the analysis model (fireworks.ai, OpenAI-compatible API) |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | auth and saved reports |

Without `FIREWORKS_API_KEY` the analyze route returns a clear 500 rather than failing the build.
Apply the SQL in `supabase/migrations/` to your Supabase project first.
