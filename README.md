# Northstar Career OS

**Your personal job-search operating system.**

Northstar brings your career profile, job discovery, matching, application materials,
application tracking, and interview preparation into one place — with AI assistance
you control.

![version](https://img.shields.io/badge/version-1.2.0-blue)
![license](https://img.shields.io/badge/license-AGPL--3.0--only-green)

---

## What it does

- **Discover jobs** across external boards and APIs (JSearch, Adzuna, Jobicy, Remotive)
  and company career pages (Greenhouse, Lever, Ashby — "Career Radar"), plus startup
  hiring signals (YC directory, Hacker News — "Company Radar").
- **Match & save** postings with on-demand AI fit scoring — every score keeps the
  original listing URL and reports freshness honestly.
- **Track applications** through a status pipeline with history, notes, contacts,
  and follow-up reminders.
- **Prepare applications with AI**: posting extraction, tailored resumes, cover
  letters, email drafts, and interview question answers — all produced as drafts you
  review and edit. Nothing is sent without your explicit approval.
- **Manage the process**: inbox synced from Gmail (employer replies matched to your
  applications), schedule synced with Google Calendar, in-app and web-push
  notifications.
- **Interview prep**: question banks, per-company prep plans, and mock interviews
  grounded in your verified profile.
- **Platform console** for staff: customer management, plans & billing, usage metering,
  audit log, AI control center, marketing, and support.

## Live demo

| Surface | URL |
|---|---|
| Customer app | https://northstar-customer-web.vercel.app |
| Backend API (health) | https://northstar-career-os.vercel.app/api/health |
| Superadmin console | https://northstar-internal-console.vercel.app |

## Architecture at a glance

Multi-tenant SaaS on **Next.js 16 + TypeScript + Prisma + PostgreSQL 18** with
row-level security (signed RLS workspace context), durable background jobs in
PostgreSQL, and Vercel Cron triggers. Three deployable surfaces from one monorepo:

- `apps/customer-web` — the job-seeker app
- `apps/internal-console` — the platform staff console
- root app — backend API, auth, cron, and workers

Plans and entitlements (Free / Pro / Custom) control AI access and the Job Search
Assistant run allowance; the superadmin console owns plans, subscriptions, and
workspace grants.

## Tech stack

Next.js 16 · React 19 · TypeScript · Prisma · PostgreSQL 18 (RLS) · Better Auth ·
Tailwind CSS · Vercel (hosting + cron) · Playwright (E2E)

## Source code

The full source lives in a private workspace repo
([`Leincentes/northstar-career-os`](https://github.com/Leincentes/northstar-career-os)).
This landing repo is the public introduction — issues and discussions welcome here.

## License

[AGPL-3.0-only](https://www.gnu.org/licenses/agpl-3.0.html)
