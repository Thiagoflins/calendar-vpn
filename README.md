# Calendar VPN

Scheduling and volunteer-roster management for a church. It replaces the spreadsheet-and-WhatsApp routine of deciding who serves on which Sunday: recurring services, people assigned to teams and roles, and a calendar that exports as an image or PDF and goes straight into the group chat.

Live: https://calendar-vpn.vercel.app

## The problem

A volunteer roster looks like a calendar but behaves like a scheduling system. The same person belongs to more than one team. Services repeat weekly, except when they don't. The roster keeps changing until the last minute, and then it has to reach people who will not log into anything to read it.

That last constraint shaped the design: the calendar exports to JPEG and PDF, because the roster has to arrive where the volunteers already are.

## What it does

| Area | What it covers |
| --- | --- |
| `calendario` | Events with custom recurrence, calendar views, export to JPEG/PDF |
| `pessoas` | Member registry and assignment |
| `organizacao` | Teams, team types and roles |
| `louvor` | Worship-team rosters |
| `relatorios` | Reports |
| `conta` | Account and profile |

Authentication covers sign-up, sign-in and password reset.

## Stack

- **Next.js 16** (App Router with route groups), **React 19**, **TypeScript**
- **Tailwind CSS 4**, shadcn/ui and Base UI
- **TanStack Query** for server state, `date-fns` for date handling
- **Supabase** for Postgres, Auth and Row Level Security
- `html2canvas` and `jsPDF` for calendar export
- Deployed on Vercel

## Data layer

The schema lives in versioned SQL migrations under `supabase/migrations/`:

| Migration | What it adds |
| --- | --- |
| `0001_init` | Base schema |
| `0002_fix_trigger_grants` | Trigger permissions |
| `0003_audit_events` | Audit trail for event changes |
| `0004_funcoes` | Roles and team assignment |
| `0005_team_types` | Team typing |

Access rules are Row Level Security policies in the database, not only checks in the UI, so a client that asks for rows it should not see gets nothing back.

## Running locally

```bash
npm install
npm run dev
```

The app expects a Supabase project, with its URL and anon key in the environment as `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`. Apply the migrations in `supabase/migrations/` in order against that project before the first run.

`npm run dev` raises Node's heap to 4 GB. The default allocation is not enough for this project's dev server.

## Status

Built for one congregation and maintained by a single developer. Not multi-tenant: one deployment serves one organisation.
