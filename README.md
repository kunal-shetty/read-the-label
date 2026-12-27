# ReadTheLabel

Scan a food label and get an AI safety analysis of what is inside. Made for Indian consumers, with FSSAI basics built in.

**Live:** [read-the-label.vercel.app](https://read-the-label.vercel.app)

> The analysis is for education only. Check with a healthcare professional about specific dietary needs.

## Features

- Scan with the camera or upload a photo
- Safety score with an ingredient breakdown and risk flags
- Dashboard with scan history and alerts
- Works without an account, and syncs across devices when signed in
- Guide to reading labels and spotting harmful ingredients

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS, Gemini 2.5 Flash, Supabase

## Getting started

```bash
git clone https://github.com/kunal-shetty/read-the-label.git
cd read-the-label
npm install
```

Create `.env.local` with the variables below. Then start the app:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Environment variables

| Variable | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Google Gemini API key |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |
| `NEXT_PUBLIC_SITE_URL` | Public URL of the site |

Run `supabase-schema.sql` in the Supabase SQL editor to create the tables.

## Project structure

| Path | Contents |
| --- | --- |
| `app/scan` | Label scanner |
| `app/dashboard` | Scan history and insights |
| `app/learn` | Food safety guide |
| `app/api/analyze` | Label analysis route |
| `lib/supabase` | Supabase clients |
