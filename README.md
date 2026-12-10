# ApplyWise AI

**An AI job application agent: upload your CV, paste a job post, and get an honest match score, tailored application material and a tracker for every application.**

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Auth-3FCF8E?logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/tested%20with-Vitest-6E9F18?logo=vitest&logoColor=white)

**Live demo:** https://job-applicaiton-ai-agent.vercel.app (use the one-click demo login)

---

## Overview

ApplyWise AI compares your real CV against a specific job description using Google Gemini and returns structured, validated results: a 0–100 match score with a breakdown, matched and missing skills, keywords to add, a tailored summary and bullet points, a short cover note and a LinkedIn message for the recruiter.

The AI is instructed never to invent experience. Anything the job asks for that your CV does not show is listed as a gap ("honesty notes") instead of being written into your material. Every saved analysis can be turned into an application and moved through a drag-and-drop Kanban pipeline.

## Key Features

- **CV upload and parsing** – upload a PDF (up to 5 MB); text is extracted on the server with `unpdf` and can be edited afterwards.
- **AI match analysis** – match score (0–100) with sub-scores for skills, experience and keywords.
- **Tailored output** – rewritten CV summary, 3–5 tailored bullet points, a cover note (max 150 words) and a LinkedIn message (max 280 characters), all based only on content in your CV.
- **Honesty guard** – missing skills and "do not fake this" notes are returned alongside the tailored text.
- **Validated AI responses** – Gemini runs in JSON mode; every response is checked against a Zod schema, with one automatic retry that feeds the validation error back to the model.
- **Application tracker** – Kanban board (dnd-kit, optimistic updates) and table view across five stages: Saved, Applied, Interview, Offer, Rejected.
- **Dashboard** – total applications, interviews, offers and average match score.
- **Authentication** – email and password, magic link, and a one-click demo account for recruiters.
- **Per-user data isolation** – Postgres Row Level Security on every table.
- **Rate limiting** – 20 analyses per user per day, stored in the database so the limit survives redeploys.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router, Cache Components, Turbopack) |
| UI | React 19, Tailwind CSS 4, Framer Motion, lucide-react |
| Language | TypeScript 5 |
| Database and auth | Supabase (Postgres, Auth, Row Level Security) via `@supabase/ssr` |
| AI | Google Gemini REST API (no SDK), behind a provider interface |
| Validation | Zod 4 (shared by client, API routes and AI output) |
| PDF parsing | unpdf |
| Drag and drop | @dnd-kit/core, @dnd-kit/sortable |
| Testing | Vitest, jsdom, Testing Library matchers |
| Hosting | Vercel |

## How It Works

```
Browser ──► Next.js middleware (refreshes Supabase session, guards routes)
   │
   ├─► /api/cv            PDF → unpdf → text → cvs table
   ├─► /api/analyze       validate input (Zod) → rate-limit check
   │                      → GeminiProvider.analyze(cv, job)
   │                      → validate JSON (Zod, 1 retry) → jobs + analyses tables
   └─► /api/applications  CRUD for the Kanban / table tracker
```

The AI layer uses the Strategy pattern. The API route only depends on this interface, so another model provider can be added by writing one new class:

```ts
interface AIProvider {
  analyze(cvText: string, jobDescription: string): Promise<AnalysisResponse>;
}
```

## Project Structure

```
src/
  app/
    (app)/                 Authenticated area (shared layout + navbar)
      dashboard/           Stats dashboard (server component)
      cv/                  CV upload and editor
      analyze/             Job form; analyze/[id] shows a saved result
      applications/        Kanban board + table tracker
    api/
      analyze/             POST – run an AI analysis
      cv/                  GET / POST (PDF upload) / PUT (edit text)
      applications/        GET / POST, plus [id] for PATCH / DELETE
      auth/signup/         POST – server-side signup with auto-confirmed email
      seed/                POST – seed the demo account (disabled in production)
    auth/                  Login page and magic-link callback
  components/              analysis, applications, auth, cv, dashboard, layout, ui
  lib/
    ai/                    Provider interface, Gemini implementation, prompts
    supabase/              Browser, server and middleware clients
    validators/            Zod schemas (job input, CV, AI response)
    rate-limit.ts          Daily analysis limit
    pdf.ts                 PDF text extraction
  types/database.ts        Database types
  __tests__/               Vitest suites
supabase/migrations/       SQL schema, RLS policies and triggers
middleware.ts              Session refresh and route protection
LEARNING.md                Engineering notes and design decisions
```

## Database

Defined in `supabase/migrations/001_initial_schema.sql`. Every table has Row Level Security policies based on `auth.uid() = user_id`.

| Table | Purpose |
|-------|---------|
| `profiles` | Created automatically on signup by a database trigger |
| `cvs` | Extracted (and edited) CV text |
| `jobs` | Saved job postings |
| `analyses` | AI analysis results linked to a job |
| `applications` | Tracker entries with status |
| `analysis_counts` | Per-user, per-day counter for rate limiting |

`updated_at` columns are maintained by triggers.

## Getting Started

### Prerequisites

- Node.js 20 or later
- A [Supabase](https://supabase.com) project (the free tier is enough)
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)

### 1. Install

```bash
git clone https://github.com/sulthanularief148/JobApplicaitonAI-Agent.git
cd JobApplicaitonAI-Agent
npm install
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

| Variable | Required | Where to get it |
|----------|----------|-----------------|
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Supabase dashboard → Settings → API |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | Supabase dashboard → Settings → API (anon / publishable key) |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Supabase dashboard → Settings → API. Server only; never prefix with `NEXT_PUBLIC_` |
| `GEMINI_API_KEY` | Yes | Google AI Studio |
| `GEMINI_MODEL` | No | Gemini model name; defaults to `gemini-3.8-flash` |
| `NEXT_PUBLIC_DEMO_EMAIL` | No | Email for the demo account, e.g. `demo@applywise.example` |
| `NEXT_PUBLIC_DEMO_PASSWORD` | No | Password for the demo account (use a throwaway value) |
| `NEXT_PUBLIC_APP_URL` | No | Base URL of the app, e.g. `http://localhost:3000` |

The demo credentials are exposed to the browser by design (the demo button needs them), so use them only for a sandbox account.

### 3. Create the database schema

Open the SQL editor in your Supabase project and run the contents of `supabase/migrations/001_initial_schema.sql`.

### 4. Run

```bash
npm run dev
```

Open http://localhost:3000.

### 5. (Optional) Seed the demo account

With the dev server running:

```bash
curl -X POST http://localhost:3000/api/seed
```

This creates the demo user if needed and loads a sample CV and three sample jobs. The route refuses to run when `NODE_ENV=production`.

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run test` | Run the Vitest suite once |
| `npm run test:watch` | Run Vitest in watch mode |

## Testing

Unit tests live in `src/__tests__/` and run in a jsdom environment:

- `validators.test.ts` – AI response parsing (valid JSON, code-fence stripping, invalid JSON, score range, empty bullets, LinkedIn length) and job input validation
- `application-types.test.ts` – application status order, labels and colour classes

```bash
npm run test
```

## Deployment

The app is built for Vercel:

1. Import the repository in Vercel (Next.js is detected automatically).
2. Add every variable from the table above in **Project Settings → Environment Variables**.
3. Deploy.

Supabase RLS policies behave the same in production, and `/api/seed` is disabled there.

## Engineering Notes

[`LEARNING.md`](LEARNING.md) documents the decisions behind the project: RLS-first security, the AI provider pattern, structured output validation, Next.js 16 changes, the Supabase client split, database-backed rate limiting and deployment considerations.

## License

[MIT](LICENSE)

---

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
