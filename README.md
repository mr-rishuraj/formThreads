# FormThreads

**Live:** [form-threads.vercel.app](https://form-threads.vercel.app)

FormThreads turns static forms and Q&A rounds into Gmail-style conversational threads, with separate views for participants and admins. We used it for ~100 applicants during the PIEDS (BITS Pilani) recruitment test.

## Features

- **Thread-Based Inbox UI**: Answer prompts and follow up in a clean conversation view instead of filling out a wall of textboxes.
- **Team Access & Roles**: Per-team access keys (`TeamLogin`), admin management (`AdminTeamManager`), and PostgreSQL Row-Level Security (RLS).
- **Live Sync**: Supabase-backed `team_questions` (`draft`, `pending`, `completed`) and real-time `messages` threads.
- **CSV Export**: Export team responses and threads straight to CSV for review.

## Tech Stack

- React 18, TypeScript, Tailwind CSS
- Supabase (PostgreSQL, Row-Level Security, Realtime)
- SQL migrations in `migration.sql`, `add_teams.sql`, and `seed.sql`

## Running Locally

```bash
npm install
# set your Supabase URL and anon key in .env
npm start
```

Run `migration.sql` and `add_teams.sql` in your Supabase SQL editor to set up the schema and RLS policies.
