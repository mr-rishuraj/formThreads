# FormThreads

> *What if filling out a form felt like a Gmail thread instead of a 2004 tax audit?*

**Live:** [form-threads.vercel.app](https://form-threads.vercel.app)

FormThreads reimagines static forms and Q&A evaluations as **real-time conversational threads** with role-based access control for participants and admins. Battle-tested in the wild on **~100 applicants** during the PIEDS (BITS Pilani) recruitment test.

---

## Features

- **Conversational Thread UI** — Clean Gmail-inspired inbox & thread view for answering prompts and following up cleanly.
- **Team & Role-Based Access** — Per-team access keys (`TeamLogin`), dedicated participant vs. admin views (`AdminTeamManager`), and PostgreSQL Row-Level Security (RLS).
- **Live Question & Message Sync** — Supabase-backed `team_questions` (tracking `draft`, `pending`, and `completed` states) and real-time `messages` threads.
- **One-Click Admin Exports** — Export team submissions and message logs straight to CSV for grading and review.

## Tech Stack

- **Frontend:** React 18, TypeScript, Tailwind CSS
- **Backend & Database:** Supabase (PostgreSQL, Row-Level Security, Realtime subscriptions)
- **Schema & Seeds:** SQL migrations included (`migration.sql`, `add_teams.sql`, `seed.sql`)

## Getting Started

```bash
npm install
# Configure your Supabase URL & anon key in .env
npm start
```

Apply `migration.sql` and `add_teams.sql` to your Supabase project to spin up the tables and RLS policies.
