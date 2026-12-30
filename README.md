<p align="center">
  <img src="docs/images/banner.webp" alt="Scholar. Classes, daily check-ins and attendance for a college term, in one calm page. Sample data shows 5 of 8 tasks done and four subjects against the 75 percent line." width="100%">
</p>

# Scholar

A personal dashboard for a college term. It shows today's classes, a short checklist and how close each subject is to the 75% attendance line. You sign in once and it follows you across devices.

## What's in it

| Page | What it does |
|---|---|
| Today | The date, what's next, your checklist and the day's plan |
| Week | The timetable and study plan for any day |
| Check-in | Tick off the day's tasks and watch the ring fill |
| Attendance | Count classes for each subject. It turns amber under 85% and red under 75% |
| Editor | Add your own blocks to any day |

There's a dark and a light theme, saved to your account. Each person who signs in sees only their own data.

## Run it

You need [Node.js](https://nodejs.org) 20 or newer and a free [Supabase](https://supabase.com) project.

1. Get the code:

   ```bash
   git clone https://github.com/francisreubenr-rvu/scholar-dashboard.git
   cd scholar-dashboard
   npm install
   cp .env.local.example .env.local
   ```

2. Put your Supabase address and public key in `.env.local`.
3. In Supabase's SQL editor, run [`001_schema.sql`](supabase/migrations/001_schema.sql).
4. Start it:

   ```bash
   npm run dev           # http://localhost:3000
   ```

The [setup guide](docs/setup.md) covers Google sign-in, putting it online with Vercel, and what to do when something goes wrong.

## Make it yours

The timetable, checklist, subjects and quotes are all in [`lib/data.ts`](lib/data.ts). They're set for one semester at RV University, so change them to match your own.

The countdown on the Today page is a fixed date in [`app/dashboard/page.tsx`](app/dashboard/page.tsx).

## How it fits together

```mermaid
flowchart LR
  A["You sign in"] --> B["The app reads<br/>your rows"]
  B --> C["Today, Week,<br/>Attendance"]
  C --> D["You tick or edit"]
  D --> E["Saved to<br/>your account"]
  E --> B
```

```text
app/           pages and API routes
components/    the schedule card
lib/           timetable, checklist and database access
supabase/      the tables and access rules
docs/          the full setup guide
```

Built with Next.js, TypeScript and Supabase.
