# Olive

An AI chat assistant with streaming answers, web search, and saved conversations.

**Live demo: [olive-ai-dusky.vercel.app](https://olive-ai-dusky.vercel.app/)**

## Features

- **Streaming replies** from open models on [Groq](https://groq.com): *Thorough* (`gpt-oss-120b`) or *Swift* (`gpt-oss-20b`)
- **Web search** the model can use for recent facts, with a toggle to turn it off
- **Saved conversations**: rename, delete, and regenerate the last answer
- **Markdown output** with tables and syntax-highlighted code blocks, plus copy buttons
- **Sign in** with Google or a passwordless email link (Supabase Auth)
- **Usage limits** per user: 20 messages per hour and 2M tokens per day
- **Admin page** (`/admin`) for the emails listed in `ADMIN_EMAILS`

## Tech stack

- [Next.js 16](https://nextjs.org) (App Router) + React 19 + Tailwind CSS 4
- [Supabase](https://supabase.com) for Postgres and auth
- [Drizzle ORM](https://orm.drizzle.team) with `postgres`
- [Groq SDK](https://console.groq.com) for the models and web search
- Zod for request validation and Vitest for tests
- Deployed on [Vercel](https://vercel.com)

## Run locally

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create `.env.local`:

   ```bash
   DATABASE_URL=postgres://...            # Supabase Postgres connection string
   NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=  # Supabase > Project Settings > API Keys > publishable
   ADMIN_EMAILS=you@example.com           # comma-separated; who can open /admin
   GROQ_API_KEY=
   GROQ_MODEL=                            # optional default model
   ```

3. Create the tables by running `src/db/init.sql` in the Supabase SQL editor.

4. Start the dev server and open [http://localhost:3000](http://localhost:3000):

   ```bash
   npm run dev
   ```

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |
| `npm test` | Run the Vitest tests |

## Project layout

```
src/
  app/            pages (chat, login, admin) and API routes (/api/chat, /api/conversations)
  components/     sidebar, markdown renderer, composer settings
  db/             Drizzle schema and init.sql
  lib/            chat validation, rate limits, user prefs, Supabase clients
  proxy.ts        keeps signed-out users on /login
```
